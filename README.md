# Beyond kube-proxy: Live-Debugging the eBPF Datapath with Cilium

Lab setup and demo runbook for the talk presented at **CNCG Ahmedabad — 30 May 2026**.

By the end of this guide you'll have a 4-node k3s cluster on AWS EC2 running **Cilium with full kube-proxy replacement**, Hubble observability, and the Star Wars demo app — and you'll be able to run all four demos from the talk: the vanishing ClusterIP, L3/L4 + L7 policy enforcement, WireGuard encryption enabled live, and a descent into the kernel with `bpftool` and `pwru`.

## What you're building

| Component | Version (tested) |
|---|---|
| EC2 | 4 × t3.medium, Ubuntu Server 24.04+ (kernel 6.x) |
| k3s | v1.35.5+k3s1 |
| Cilium | 1.19.1 (VXLAN tunnel mode, `kubeProxyReplacement=true`) |
| Hubble | Relay + UI enabled |
| Demo app | Cilium Star Wars demo (`deathstar`, `tiefighter`, `xwing`) |

Node layout used in the talk:

| Node | Role | Runs |
|---|---|---|
| `controlplane` | k3s server | control plane (all `kubectl` commands run here) |
| `earth` | agent | `tiefighter` |
| `mars` | agent | `deathstar` (2 replicas) |
| `jupiter` | agent | `xwing` |

> **Note:** there is no kube-proxy and no flannel anywhere in this cluster. Cilium owns the entire datapath — that's the point of the talk.

---

## 1. EC2 instances

Launch **4 × t3.medium** (2 vCPU / 4 GB) with Ubuntu Server 24.04 LTS or newer, all in the same VPC/subnet, all in **one security group**. Attach Elastic IPs if you want stable SSH sessions during a live demo.

Security group rules:

| Rule | Port / Proto | Source | Why |
|---|---|---|---|
| SSH | 22/tcp | your IP | node access |
| k3s API | 6443/tcp | your IP | `kubectl` from your laptop |
| All traffic | all | the security group itself | VXLAN (8472/udp), WireGuard (51871/udp), Cilium health (4240/tcp), ICMP |

The self-referencing rule keeps things simple; tighten to the individual ports above if you prefer.

On **every node**, install the debugging toolkit (`bpftool` ships in `linux-tools`):

```bash
sudo apt-get update
sudo apt-get install -y tcpdump wireguard-tools conntrack \
  linux-tools-common linux-tools-generic linux-tools-$(uname -r)
```

On **mars** (or whichever node you'll trace packets on), also install [pwru](https://github.com/cilium/pwru), Cilium's eBPF-based packet tracer used in Demo 4:

```bash
curl -LO https://github.com/cilium/pwru/releases/latest/download/pwru-linux-amd64.tar.gz
sudo tar xzf pwru-linux-amd64.tar.gz -C /usr/local/bin
pwru --version
```

---

## 2. Install k3s and connect

Docs: https://docs.k3s.io/quick-start

### Server (controlplane)

We disable flannel, the bundled network policy controller, **and kube-proxy** — Cilium replaces all three:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="v1.35.5+k3s1" sh -s - server \
  --flannel-backend=none \
  --disable-network-policy \
  --disable-kube-proxy \
  --disable=traefik \
  --node-name controlplane \
  --tls-san <CONTROLPLANE_PUBLIC_IP>
```

Grab the join token:

```bash
sudo cat /var/lib/rancher/k3s/server/node-token
```

### Agents (earth, mars, jupiter)

Run on each agent, changing `--node-name` accordingly:

```bash
curl -sfL https://get.k3s.io | INSTALL_K3S_VERSION="v1.35.5+k3s1" \
  K3S_URL=https://<CONTROLPLANE_PRIVATE_IP>:6443 \
  K3S_TOKEN=<TOKEN> \
  sh -s - agent --node-name earth
```

### Connect from your laptop (optional)

The talk ran everything from an SSH session on `controlplane`, where k3s configures `kubectl` automatically. To drive the cluster from your laptop instead:

```bash
# on controlplane
sudo cat /etc/rancher/k3s/k3s.yaml
```

Copy it to `~/.kube/config-cilium-lab`, replace `127.0.0.1` with the controlplane **public IP**, then:

```bash
export KUBECONFIG=~/.kube/config-cilium-lab
kubectl get nodes
```

> Nodes will show **NotReady** — expected. There's no CNI yet. Cilium fixes that next.

---

## 3. Install Cilium and Hubble

Docs: https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/

### Cilium CLI

From https://github.com/cilium/cilium-cli:

```bash
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
CLI_ARCH=amd64
curl -L --fail --remote-name-all \
  https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-${CLI_ARCH}.tar.gz.sha256sum
sudo tar xzvfC cilium-linux-${CLI_ARCH}.tar.gz /usr/local/bin
rm cilium-linux-${CLI_ARCH}.tar.gz{,.sha256sum}
```

### Install Cilium

Because kube-proxy is gone, Cilium needs the API server address explicitly:

```bash
cilium install --version 1.19.1 \
  --set kubeProxyReplacement=true \
  --set k8sServiceHost=<CONTROLPLANE_PRIVATE_IP> \
  --set k8sServicePort=6443 \
  --set routingMode=tunnel \
  --set tunnelProtocol=vxlan \
  --set hubble.relay.enabled=true \
  --set hubble.ui.enabled=true

cilium status --wait
```

All nodes flip to **Ready**. Optionally validate the datapath end-to-end:

```bash
cilium connectivity test
```

> WireGuard is **deliberately not enabled at install** — Demo 3 turns it on live so the audience sees the wire change from plaintext to ciphertext.

### Hubble CLI

From https://github.com/cilium/hubble:

```bash
HUBBLE_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/hubble/master/stable.txt)
HUBBLE_ARCH=amd64
curl -L --fail --remote-name-all \
  https://github.com/cilium/hubble/releases/download/$HUBBLE_VERSION/hubble-linux-${HUBBLE_ARCH}.tar.gz{,.sha256sum}
sha256sum --check hubble-linux-${HUBBLE_ARCH}.tar.gz.sha256sum
sudo tar xzvfC hubble-linux-${HUBBLE_ARCH}.tar.gz /usr/local/bin
rm hubble-linux-${HUBBLE_ARCH}.tar.gz{,.sha256sum}
```

Open the flow stream and the UI:

```bash
cilium hubble port-forward &
hubble status
hubble observe --follow

cilium hubble ui        # service map in your browser — keep the default namespace open during Demo 2
```

---

## 4. Deploy the demo services

The talk uses Cilium's official **Star Wars demo app** (docs: https://docs.cilium.io/en/stable/gettingstarted/demo/). One apply, pinned to the Cilium version used in the talk:

```bash
kubectl apply -f https://raw.githubusercontent.com/cilium/cilium/v1.19.1/examples/minikube/http-sw-app.yaml
```

What lands:

| Workload | Identity | What it is |
|---|---|---|
| `deathstar` (Deployment, 2 replicas + ClusterIP Service on :80) | `org=empire` | Landing-request HTTP API (`quay.io/cilium/starwars`) |
| `tiefighter` (Pod, container name **`spaceship`**) | `org=empire` | Authorized client |
| `xwing` (Pod, container name **`spaceship`**) | `org=alliance` | Unauthorized client |

> To reproduce the talk exactly, spread the pods across nodes (`tiefighter` → earth, `deathstar` → mars, `xwing` → jupiter) using `nodeName`/`nodeSelector` — cross-node traffic is what makes the WireGuard demo visible on the wire.

---

## 5. The policy YAMLs

Two CiliumNetworkPolicies drive Demo 2 — the official Star Wars policies, saved locally as `cilium-demo/policies/`. **Both are named `rule1` on purpose:** applying `02` after `01` updates the same policy object in place, so the L7 rules layer onto the L3/L4 demo without a delete in between.

### `cilium-demo/policies/01-l3-l4.yaml`

Only `org=empire` endpoints may reach `deathstar` on TCP/80. `xwing` (alliance) gets identity-dropped before a single HTTP byte is parsed:

```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "rule1"
spec:
  description: "L3-L4 policy to restrict deathstar access to empire ships only"
  endpointSelector:
    matchLabels:
      org: empire
      class: deathstar
  ingress:
  - fromEndpoints:
    - matchLabels:
        org: empire
    toPorts:
    - ports:
      - port: "80"
        protocol: TCP
```

### `cilium-demo/policies/02-l3-l4-l7.yaml`

Same L3/L4 rule, plus an HTTP rule: empire ships may **only** `POST /v1/request-landing`. Everything else — including `PUT /v1/exhaust-port` — is denied at L7 by the per-node Envoy proxy:

```yaml
apiVersion: "cilium.io/v2"
kind: CiliumNetworkPolicy
metadata:
  name: "rule1"
spec:
  description: "L7 policy to restrict access to specific HTTP call"
  endpointSelector:
    matchLabels:
      org: empire
      class: deathstar
  ingress:
  - fromEndpoints:
    - matchLabels:
        org: empire
    toPorts:
    - ports:
      - port: "80"
        protocol: TCP
      rules:
        http:
        - method: "POST"
          path: "/v1/request-landing"
```

---

## 6. The demos

All `kubectl` commands run on `controlplane`; `tcpdump`/`bpftool`/`pwru` commands run on the named node over SSH. Values that are unique to each cluster appear as placeholders:

| Placeholder | Find yours with |
|---|---|
| `<DEATHSTAR_CLUSTER_IP>` | `kubectl get svc deathstar` |
| `<DEATHSTAR_POD_IP>` | `kubectl get pods -o wide \| grep deathstar` |
| `<MARS_PRIVATE_IP>` | private IP of the node running `deathstar` |
| `<MARS_NODE_NAME>` | `kubectl get nodes` |
| `<DEATHSTAR_ENDPOINT_ID>` | `cilium-dbg endpoint list` inside the Cilium pod on mars |
| `<CIL_FROM_CONTAINER_ID>` | `sudo bpftool prog list \| grep cil_from_container` on mars |

### Demo 1 — The vanishing Service IP

`tiefighter` curls the deathstar **ClusterIP**, while tcpdump runs inside tiefighter's own network namespace. The ClusterIP never appears on the wire.

```bash
kubectl get svc deathstar        # note the ClusterIP
```

Pane 1 — capture inside the pod's netns:

```bash
kubectl debug -it tiefighter --image=nicolaka/netshoot -- tcpdump -n -i eth0 'tcp port 80'
```

Pane 2 — curl the ClusterIP:

```bash
kubectl exec tiefighter -c spaceship -- curl -s -XPOST <DEATHSTAR_CLUSTER_IP>/v1/request-landing; echo
```

The capture shows packets going **straight to backend pod IPs** — the Service IP was translated at the `connect()` syscall by the `cil_sock4_connect` eBPF program, before a packet ever existed. And the punchline — there is nothing else that could have done it:

```bash
kubectl get pods -A | grep -i kube-proxy
# (no results — kube-proxy does not exist in this cluster)

kubectl exec -n kube-system ds/cilium -- cilium-dbg status | grep -i kubeproxy
# KubeProxyReplacement: True
```

> Tip: pass `-c spaceship` on every `kubectl exec` — once ephemeral debug containers exist, exec without it prints "Defaulted container" noise before each command.

### Demo 2 — L3/L4, then L7 (Hubble UI open)

Baseline — no policies, both ships land:

```bash
kubectl delete cnp --all
kubectl exec xwing -c spaceship -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing; echo
kubectl exec tiefighter -c spaceship -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing; echo
```

Apply L3/L4 — xwing is now dropped on identity, before HTTP:

```bash
kubectl apply -f ./cilium-demo/policies/01-l3-l4.yaml
kubectl exec tiefighter -c spaceship -- curl -s --max-time 5 -XPOST deathstar.default.svc.cluster.local/v1/request-landing; echo
# Ship landed
kubectl exec xwing -c spaceship -- curl -s --max-time 5 -XPOST deathstar.default.svc.cluster.local/v1/request-landing; echo
# times out — dropped at L3/L4; the Hubble flow shows a drop with no HTTP fields
```

Apply L7 — same identity, now filtered per HTTP method + path:

```bash
kubectl apply -f ./cilium-demo/policies/02-l3-l4-l7.yaml
kubectl exec tiefighter -c spaceship -- curl -s --max-time 5 -XPOST deathstar.default.svc.cluster.local/v1/request-landing; echo
# Ship landed
kubectl exec tiefighter -c spaceship -- curl -s --max-time 5 -XPUT deathstar.default.svc.cluster.local/v1/exhaust-port; echo
# Access denied — and Hubble now shows the HTTP method and path on the dropped flow
```

Reset:

```bash
kubectl delete cnp --all
```

### Demo 3 — WireGuard, enabled live

Docs: https://docs.cilium.io/en/stable/security/network/encryption-wireguard/

On `earth`, capture VXLAN traffic to mars — pod HTTP is readable in plaintext:

```bash
sudo tcpdump -i ens5 -n -A 'udp port 8472 and host <MARS_PRIVATE_IP>'
```

On `controlplane`, generate traffic:

```bash
kubectl exec tiefighter -c spaceship -- curl -s -XPOST deathstar.default.svc.cluster.local/v1/request-landing; echo
```

Flip on encryption and wait for the agents to roll:

```bash
cilium config set enable-wireguard true
kubectl -n kube-system rollout status ds/cilium
```

Back on `earth` — peers are up, and the same traffic is now ciphertext on the WireGuard port:

```bash
sudo wg show
sudo tcpdump -i ens5 -n 'udp port 51871 and host <MARS_PRIVATE_IP>' -A
```

Re-run the curl from `controlplane` and watch: nothing readable on 8472, encrypted frames on 51871.

### Demo 4 — Descending into the kernel

**A — the programs and maps are real (on mars):**

```bash
sudo bpftool prog list | grep -i cil
sudo bpftool map list | grep -i cilium
```

`cil_from_container`, `cil_sock4_connect`, `cil_from_netdev`, `cil_from_wireguard` — the architecture diagram, live in the kernel.

**B — read the bytecode (on mars):**

```bash
sudo bpftool prog dump xlated id <CIL_FROM_CONTAINER_ID> | head -30
```

Look for the verifier-forced bounds check (`if data + tot_len > data_end`) and the security-identity load.

**C — watch the policy map change (on controlplane):**

```bash
CILIUM_POD=$(kubectl get pods -n kube-system -l k8s-app=cilium \
  --field-selector spec.nodeName=<MARS_NODE_NAME> -o jsonpath='{.items[0].metadata.name}')

kubectl exec -n kube-system $CILIUM_POD -- cilium-dbg bpf policy get <DEATHSTAR_ENDPOINT_ID>
kubectl apply -f ./cilium-demo/policies/01-l3-l4.yaml
kubectl exec -n kube-system $CILIUM_POD -- cilium-dbg bpf policy get <DEATHSTAR_ENDPOINT_ID>
```

The allow-all entry disappears; per-identity entries appear. A `kubectl apply` just rewrote an eBPF map.

**D — trace a packet through the kernel (pwru on mars, trigger from controlplane):**

```bash
# mars
sudo pwru 'host <DEATHSTAR_POD_IP> and tcp port 80' 2>/dev/null | \
  grep -E 'bpf_redirect|tcp_v4_rcv|tcp_data_queue|iptunnel_xmit|__netif_receive_skb_core'
```

```bash
# controlplane — curl the pod IP directly
kubectl exec tiefighter -c spaceship -- curl -s -XPOST <DEATHSTAR_POD_IP>/v1/request-landing; echo
```

The kernel function trace shows the packet arriving through the VXLAN tunnel, hitting the eBPF redirect, and landing in the TCP stack — the full journey, function by function.

> Notes from the field: eBPF program IDs change on every agent restart, so always `prog list` before `prog dump`. On Cilium 1.19 there is no `cil_to_container` — ingress policy runs in `cil_lxc_policy` programs. `bpftool prog dump jited` may be unsupported on the distro-packaged bpftool; `xlated` works everywhere.

### Full reset (on controlplane)

```bash
kubectl delete cnp --all
cilium config set enable-wireguard false
```

---

## 7. Teardown and cost

Terminate the four instances (and release Elastic IPs) when done. Four t3.medium instances in ap-south-1 cost roughly **$0.20/hour combined** — an evening of rehearsal costs less than a plate of pav bhaji at the venue.

---

## Reference links

- k3s docs — https://docs.k3s.io/quick-start
- Cilium kube-proxy replacement — https://docs.cilium.io/en/stable/network/kubernetes/kubeproxy-free/
- Star Wars demo (official) — https://docs.cilium.io/en/stable/gettingstarted/demo/
- Demo app manifest (pinned) — https://raw.githubusercontent.com/cilium/cilium/v1.19.1/examples/minikube/http-sw-app.yaml
- Cilium CLI — https://github.com/cilium/cilium-cli
- Hubble CLI — https://github.com/cilium/hubble
- WireGuard encryption in Cilium — https://docs.cilium.io/en/stable/security/network/encryption-wireguard/
- pwru (packet, where are you?) — https://github.com/cilium/pwru
- netshoot debug image — https://github.com/nicolaka/netshoot
