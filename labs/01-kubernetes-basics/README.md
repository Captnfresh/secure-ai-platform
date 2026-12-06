# Lab 01: Kubernetes in Plain English (and Why AI Runs on It)

**What you'll build:** a real Kubernetes cluster on a locked-down cloud VM, running a small AI model, and then you'll watch Kubernetes repair it by itself when you break it.

**Who this is for:** anyone new to Kubernetes or cloud security. Every term is explained the first time it appears. If something confused me while building this, I explain it here so it doesn't confuse you.

**Time:** about 3 hours, including reading.
**Cost:** roughly $0.15 an hour while the VM runs, and close to nothing when it's stopped (only the disk is charged). These are estimates, so check current GCP prices.

---

## Contents

1. [The big picture](#1-the-big-picture)
2. [Key ideas before we start](#2-key-ideas-before-we-start)
3. [Part A: build a secure place for the lab (GCP)](#3-part-a-build-a-secure-place-for-the-lab-gcp)
4. [Part B: install Kubernetes](#4-part-b-install-kubernetes)
5. [Part C: run an AI model on Kubernetes](#5-part-c-run-an-ai-model-on-kubernetes)
6. [Part D: break it and watch it heal](#6-part-d-break-it-and-watch-it-heal)
7. [Problems I hit and how I fixed them](#7-problems-i-hit-and-how-i-fixed-them)
8. [Shortcuts I took (and will fix later)](#8-shortcuts-i-took-and-will-fix-later)
9. [What I learned](#9-what-i-learned)
10. [Clean up and costs](#10-clean-up-and-costs)

---

## 1. The big picture

```
Your laptop (WSL)
     │  gcloud + your Google login
     ▼
Google IAP  ◄── "the bouncer": checks who you are before letting you in
     │  only from 35.235.240.0/20
     ▼
┌──────────────── lab-net (private network, 10.200.0.0/24) ────────────────┐
│                                                                           │
│   lab-1 VM (no public IP)                                                 │
│   ┌─────────────────────────────────────────────────────────────────┐     │
│   │ Kubernetes v1.37 (kubeadm) + Cilium network                     │     │
│   │                                                                 │     │
│   │   namespace "ai"                                                │     │
│   │     Deployment "ollama" ──► Pod ──► Ollama + Qwen 2.5 0.5B      │     │
│   │     Service "ollama" (stable address, port 11434)               │     │
│   └─────────────────────────────────────────────────────────────────┘     │
│                                                                           │
└──────────────────────────┬────────────────────────────────────────────────┘
                           │ outbound only
                           ▼
                      Cloud NAT  ──► internet (downloads)
```

**In one sentence:** the VM can reach out to download things, nothing on the internet can reach in, and the only way in for a person is through Google's identity check.

---

## 2. Key ideas before we start

### What is Kubernetes?

Kubernetes is a system that **keeps your apps running the way you asked**.

You don't tell it "start this, then restart it if it crashes". You write down **what you want to exist** ("always keep 1 copy of this AI server running"), and Kubernetes keeps checking reality against that. If they don't match, it fixes reality.

That's why most AI inference runs on Kubernetes: models need to stay up, and something has to notice and fix things at 3am.

### What is a container?

A container is an app packaged with everything it needs to run, so it runs the same anywhere. Containers on the same machine **share** that machine's operating system (unlike virtual machines, which each have their own), which makes them small and fast to start.

### What is an AI model?

**Think of your phone keyboard.** When you type "I'm on my…", it suggests "way". It has seen that phrase many times and keeps a score for which words usually come next. Those scores are just numbers stored in a file.

**An AI model is the same idea, made enormous.** It's a file of learned numbers, called **parameters**. The model in this lab, Qwen 2.5 0.5B, has 0.5 billion of them. To answer a question, it predicts the next word, then the next, then the next, until it has written a reply.

Two things follow from that:
- It **doesn't look anything up**. It has no internet and no news. It only knows what it saw while it was learning.
- It can sound confident and still be **wrong**, because it predicts likely-sounding words, not checked facts. (You'll see it do exactly this in Part C.)

### Ollama vs the model

| | Model (Qwen) | Ollama |
|---|---|---|
| What it is | a file of learned numbers | a program |
| Music picture | the song | Spotify, the player |
| Kitchen picture | the recipe | the chef |
| Works alone? | No | No, it needs a model to load |

**Ollama runs the prediction, using the model.**

### Training vs inference

The music picture makes this easy:

| | Training | Inference |
|---|---|---|
| Music | **recording the album** in a studio | **pressing play** on Spotify |
| Plain English | practising until skilled | working something out from what you already know |
| AI meaning | building the model's numbers | using the numbers to answer |
| Cost | huge: thousands of GPUs, weeks | small per question |
| How often | once, or rarely | millions of times |
| This lab | ❌ not doing this | ✅ **this is what Ollama does** |

Also, **asking a model questions doesn't teach it anything.** Pressing play doesn't change the album.

---

## 3. Part A: build a secure place for the lab (GCP)

**Why build the surroundings first?** If you create the VM first, it sits unprotected while you add the security. Build the fence, the gate and the door first, and the VM is protected from the moment it switches on.

| # | What | House picture |
|---|---|---|
| A1 | Private network + subnet | the plot of land |
| A2 | Firewall rule (IAP only) | the fence, with one gate only the bouncer opens |
| A3 | Your identity on IAP's guest list | your name on the bouncer's list |
| A4 | Cloud Router + Cloud NAT | a one-way door: you can go out, nobody comes in |
| A5 | A service account with no roles | the house's ID card, with no powers |
| A6 | The VM | the house itself |

Replace `<project-id>` with your own GCP project ID and `you@example.com` with your own account.

### A0. Give yourself only the roles you need

If you're not the project owner, you'll hit errors like this:

```
Required 'compute.networks.create' permission for 'projects/<project-id>/...'
```

**How to read it:** GCP names the **exact permission** that's missing. Search that permission on Google's "IAM roles and permissions index" page to find the smallest role that includes it. That's least privilege in practice: don't grab Owner, grab what the error asks for.

The roles this lab needs:

| Role | Lets you |
|---|---|
| `roles/compute.networkAdmin` | create networks, subnets, routers and NAT |
| `roles/compute.securityAdmin` | create firewall rules |
| `roles/compute.instanceAdmin.v1` | create, start, stop and delete VMs |
| `roles/iam.serviceAccountAdmin` | create the VM's identity |
| `roles/iam.serviceAccountUser` | attach that identity to a VM |
| `roles/iap.tunnelResourceAccessor` | SSH in through IAP |

```bash
for ROLE in compute.networkAdmin compute.securityAdmin compute.instanceAdmin.v1 \
            iam.serviceAccountAdmin iam.serviceAccountUser iap.tunnelResourceAccessor; do
  gcloud projects add-iam-policy-binding <project-id> \
    --member="user:you@example.com" \
    --role="roles/$ROLE" \
    --condition=None \
    --format=none
done
```

> **Why could I grant roles to myself?** My account held a role that includes `resourcemanager.projects.setIamPolicy`, which means "can change who has access to this project". That permission lets you grant **any** role, even ones you don't hold.
>
> **Think of a keycard system.** An access admin can program any card, including their own, but their own card doesn't open the server room until they program it. GCP separates *managing access* from *using resources* on purpose. It's called **separation of duties**, and every self-grant lands in the audit logs. If you're in a company, log self-grants in a ticket.

### A1. A private network

A **VPC** (Virtual Private Cloud) is your own private network inside GCP. A **subnet** is a range of IP addresses inside it, in one region.

```bash
gcloud compute networks create lab-net \
  --subnet-mode=custom \
  --project=<project-id>

gcloud compute networks subnets create lab-subnet \
  --network=lab-net \
  --region=europe-west2 \
  --range=10.200.0.0/24 \
  --project=<project-id>
```

- `--subnet-mode=custom`: you decide exactly which subnets exist, so GCP doesn't create any automatically.
- `--range=10.200.0.0/24`: 256 addresses. Pick a range that **doesn't overlap** any other network you use, or traffic gets confused about where to go.

**A new VPC blocks all incoming traffic by default.** Nothing can reach your VM until you write a rule that allows it.

### A2. The firewall: only Google's bouncer may knock

When you create the network, GCP prints example firewall rules. **Don't copy them.** One of them is:

```
gcloud compute firewall-rules create <NAME> --network lab-net --allow tcp:22,tcp:3389,icmp
```

It has no `--source-ranges`, so GCP uses `0.0.0.0/0`, which means **the entire internet**. That would open SSH and RDP to every scanner on earth.

**Lesson:** examples in docs are written to get you working, not to keep you safe. Always check for a missing source range.

Instead, we only allow SSH from **IAP**, Google's Identity-Aware Proxy. IAP's servers connect from one fixed range, `35.235.240.0/20`:

```bash
gcloud compute firewall-rules create lab-allow-ssh-iap \
  --network=lab-net \
  --direction=INGRESS \
  --allow=tcp:22 \
  --source-ranges=35.235.240.0/20 \
  --project=<project-id>
```

**How IAP checks you, like a VIP room:**

1. **Who are you?** gcloud proves your Google identity, including 2FA.
2. **Are you on the guest list?** IAP checks you hold `roles/iap.tunnelResourceAccessor`.
3. **Inside the room:** SSH still checks your key.

An attacker would need your Google login, your 2FA, the IAM role **and** your SSH key. That's **defence in depth**.

### A3. Outbound internet without a public IP: Cloud NAT

The VM won't have a public IP, but it still needs to download Kubernetes, containers and the model. **Cloud NAT** is a one-way door: the VM can go out, replies come back, and nothing from the internet can start a connection in.

NAT sits on a **Cloud Router**, the door frame:

```bash
gcloud compute routers create lab-router \
  --network=lab-net \
  --region=europe-west2 \
  --project=<project-id>

gcloud compute routers nats create lab-nat \
  --router=lab-router \
  --region=europe-west2 \
  --nat-all-subnet-ip-ranges \
  --auto-allocate-nat-external-ips \
  --project=<project-id>
```

**Cost check:** for one VM, NAT costs about $5 a month, and IAP SSH tunnelling is free. A public IP on the VM would cost about the same as NAT's IP, so the safer design costs only around $1.50 a month extra.

### A4. Give the VM its own identity, with no powers

Every VM runs **as** someone: a **service account**, an identity for machines. If you don't choose one, GCP uses the project's **default compute service account**, which is shared by other VMs and often holds real permissions. If your VM gets hacked, the attacker inherits whatever that identity can do.

So we create one just for this VM, with **zero roles**:

```bash
gcloud iam service-accounts create lab-vm-sa \
  --display-name="Lab VM - no roles" \
  --project=<project-id>
```

> **Network controls who can reach it. Identity controls what it can reach.** You need both.

### A5. Create the VM

```bash
gcloud compute instances create lab-1 \
  --project=<project-id> \
  --zone=europe-west2-a \
  --machine-type=e2-standard-4 \
  --subnet=lab-subnet \
  --no-address \
  --image-family=ubuntu-2404-lts-amd64 \
  --image-project=ubuntu-os-cloud \
  --boot-disk-size=50GB \
  --boot-disk-type=pd-balanced \
  --service-account=lab-vm-sa@<project-id>.iam.gserviceaccount.com \
  --scopes=cloud-platform \
  --shielded-secure-boot \
  --shielded-vtpm \
  --shielded-integrity-monitoring \
  --metadata=enable-oslogin=TRUE \
  --labels=purpose=lab,owner=<your-name> \
  --deletion-protection
```

| Flag | Why |
|---|---|
| `e2-standard-4` | 4 CPUs, 16 GB RAM: enough for Kubernetes plus a small model. No GPU needed |
| `--no-address` | **no public IP**, so the internet can't see the VM |
| `ubuntu-2404-lts` | long-term support, well supported by Kubernetes |
| `--service-account` | the zero-role identity from A4 |
| `--scopes=cloud-platform` | an old-style limit. We leave it open and let IAM decide, and IAM gives this identity nothing |
| `--shielded-*` | the VM only boots trusted software, which blocks rootkits |
| `enable-oslogin=TRUE` | SSH access tied to your Google identity, instead of keys copied around |
| `--labels` | shows who owns it and what it's for |
| `--deletion-protection` | blocks accidental deletion |

You may see a warning that the 50 GB disk is bigger than the 10 GB image. Ubuntu grows its partition automatically on first boot. Don't trust it, though: check it (next step).

### A6. Walk in through the bouncer

From your laptop:

```bash
gcloud compute ssh lab-1 \
  --zone=europe-west2-a \
  --tunnel-through-iap \
  --project=<project-id>
```

**How to read the welcome screen:**

| You see | It proves |
|---|---|
| `Reauthentication required... successful` | Google checked it's you |
| `Usage of /: ... of 47.39GB` | the disk resized itself |
| `IPv4 address for ens4: 10.200.0.2` | the VM is in your lab subnet |
| `Last login ... from 35.235.x.x` | you came through IAP's range |

Two last checks, on the VM:

```bash
sudo whoami                              # should print: root
curl -sI https://pkgs.k8s.io | head -1   # should print a line starting with HTTP
```

An `HTTP/2 302` is a redirect, but it's still a reply, so NAT works.

---

## 4. Part B: install Kubernetes

Everything in this part runs **on the VM**.

### B1. Prepare Linux

Kubernetes needs three things from Linux:

1. **No swap.** Swap is disk space used as fake memory. Kubernetes wants to know exactly how much real memory each container gets, and swap blurs that.
2. **Two kernel modules** (plug-ins for the Linux core):
   - `overlay` lets containers be built in layers, stacked like transparent sheets.
   - `br_netfilter` lets the firewall see traffic passing between containers.
3. **IP forwarding** lets the machine pass traffic between containers and the outside, like a router.

```bash
free -h   # the Swap row should show 0B

cat <<EOF | sudo tee /etc/modules-load.d/k8s.conf
overlay
br_netfilter
EOF
sudo modprobe overlay
sudo modprobe br_netfilter

cat <<EOF | sudo tee /etc/sysctl.d/k8s.conf
net.bridge.bridge-nf-call-iptables  = 1
net.bridge.bridge-nf-call-ip6tables = 1
net.ipv4.ip_forward                 = 1
EOF
sudo sysctl --system
```

**The pattern:** `modprobe` and `sysctl --system` apply the settings **now**. The files in `/etc/` make them **survive a reboot**. You need both if you stop the VM at night.

Check:

```bash
lsmod | grep -E 'overlay|br_netfilter'
sysctl net.ipv4.ip_forward   # should print: net.ipv4.ip_forward = 1
```

### B2. Install containerd, the container engine

Kubernetes doesn't run containers itself. It tells a **container runtime** what to run, and containerd is that runtime.

**The one setting to get right: cgroups.** cgroups are how Linux fences off CPU and memory for each container. containerd and the kubelet (the Kubernetes agent, installed next) must use the **same** cgroup manager, `systemd`, or they fight and the node becomes unstable.

```bash
sudo apt-get update
sudo apt-get install -y containerd

sudo mkdir -p /etc/containerd
containerd config default | sudo tee /etc/containerd/config.toml > /dev/null
sudo sed -i 's/SystemdCgroup = false/SystemdCgroup = true/' /etc/containerd/config.toml

sudo systemctl restart containerd
sudo systemctl enable containerd
```

Check:

```bash
grep SystemdCgroup /etc/containerd/config.toml   # SystemdCgroup = true
systemctl is-active containerd                   # active
containerd --version                             # this lab used 2.2.1
```

### B3. Install kubeadm, kubelet and kubectl

| Tool | Job |
|---|---|
| **kubeadm** | the builder: sets the cluster up |
| **kubelet** | the agent on each node: starts and watches containers through containerd |
| **kubectl** | your remote control: the command line you use to talk to the cluster |

**A supply-chain point:** we install from Kubernetes' official repo, and apt checks every package against Kubernetes' **signing key**. If a package is tampered with, the signature fails and apt refuses it.

```bash
# Find the current stable version, e.g. v1.37
K8S=$(curl -sL https://dl.k8s.io/release/stable.txt | cut -d. -f1,2)
echo "Installing Kubernetes $K8S"

sudo apt-get install -y apt-transport-https ca-certificates curl gpg
sudo mkdir -p -m 755 /etc/apt/keyrings
curl -fsSL https://pkgs.k8s.io/core:/stable:/$K8S/deb/Release.key \
  | sudo gpg --dearmor -o /etc/apt/keyrings/kubernetes-apt-keyring.gpg

echo "deb [signed-by=/etc/apt/keyrings/kubernetes-apt-keyring.gpg] https://pkgs.k8s.io/core:/stable:/$K8S/deb/ /" \
  | sudo tee /etc/apt/sources.list.d/kubernetes.list

sudo apt-get update
sudo apt-get install -y kubelet kubeadm kubectl
sudo apt-mark hold kubelet kubeadm kubectl
sudo systemctl enable --now kubelet
```

`apt-mark hold` stops Ubuntu upgrading these on its own. A surprise upgrade can break a cluster, so you upgrade Kubernetes deliberately, with kubeadm.

Check:

```bash
kubeadm version -o short     # this lab used v1.37.3
kubectl version --client
systemctl is-active kubelet  # "activating" is EXPECTED here
```

`activating` means kubelet keeps restarting because there's no cluster to join yet. The next step fixes that.

### B4. Create the cluster

`kubeadm init` turns the VM into a **control plane**, the brain of the cluster:

| Part | Job |
|---|---|
| **API server** | the front desk: every command goes through it |
| **etcd** | the cluster's database: stores what *should* be running |
| **scheduler** | decides which node each pod runs on |
| **controller manager** | keeps reality matching what you asked for. **This is what heals your app in Part D** |

```bash
sudo kubeadm init --pod-network-cidr=192.168.0.0/16
```

`--pod-network-cidr` is the range pod IPs come from. It must **not overlap** the VM's network (`10.200.0.0/24`).

Look for `Your Kubernetes control-plane has initialized successfully!`. **Don't** run the `kubeadm join` command it prints, because that's for adding more machines.

Give your user access:

```bash
mkdir -p $HOME/.kube
sudo cp -i /etc/kubernetes/admin.conf $HOME/.kube/config
sudo chown $(id -u):$(id -g) $HOME/.kube/config
kubectl get nodes   # STATUS: NotReady, which is expected for now
```

> ⚠️ `~/.kube/config` is the cluster's **master key**, with full admin rights. Never commit it to Git or paste it anywhere.

### B5. Install the pod network (CNI): Cilium

A **CNI** (Container Network Interface) is the plug-in that gives every pod an IP and connects pods together. Without one, the node stays `NotReady`.

**Why Cilium:** it runs on **eBPF** (small, safe programs inside the Linux kernel), it enforces **network policies**, and it comes from the same project family as **Tetragon**, which a later lab uses for runtime security.

Install the Cilium CLI, **verifying the download**:

```bash
CILIUM_CLI_VERSION=$(curl -s https://raw.githubusercontent.com/cilium/cilium-cli/main/stable.txt)
curl -L --fail --remote-name-all \
  https://github.com/cilium/cilium-cli/releases/download/${CILIUM_CLI_VERSION}/cilium-linux-amd64.tar.gz{,.sha256sum}
sha256sum --check cilium-linux-amd64.tar.gz.sha256sum   # must print: OK
sudo tar xzvfC cilium-linux-amd64.tar.gz /usr/local/bin
rm cilium-linux-amd64.tar.gz{,.sha256sum}
```

`sha256sum --check` proves the file matches exactly what Cilium published. If it doesn't print `OK`, stop.

Install Cilium into the cluster:

```bash
cilium install --set ipam.mode=kubernetes --set operator.replicas=1
cilium status --wait
kubectl get nodes   # STATUS: Ready
```

- `ipam.mode=kubernetes` uses the `192.168.0.0/16` range you gave kubeadm. **Cilium's own default (`10.0.0.0/8`) would overlap the VM network.** That's a trap worth knowing about.
- `operator.replicas=1`: Cilium's manager normally runs 2 copies on separate machines, but there's only one machine here.

This lab used Cilium 1.20.3. Notice the images in `cilium status` are pinned by `@sha256:` **digest**, a fingerprint of their exact contents.

### B6. Let apps run on the control plane

The control plane has a **taint**, a "keep out" sign that stops normal apps running on the cluster's brain. With only one node, your app would have nowhere to go, so remove it:

```bash
kubectl describe node | grep Taints
# node-role.kubernetes.io/control-plane:NoSchedule

kubectl taint nodes --all node-role.kubernetes.io/control-plane-   # the trailing "-" means remove

kubectl describe node | grep Taints
# Taints: <none>
```

**Honest note:** in production you'd keep this taint and add worker nodes. On a one-node lab, removing it is the normal trade-off.

---

## 5. Part C: run an AI model on Kubernetes

### The idea: write down what you want

You don't tell Kubernetes "do this, then that". You hand it a written order, a **YAML file**, describing what should exist. Kubernetes makes it happen and keeps it that way.

[`ollama.yaml`](./ollama.yaml) asks for 3 things:

| Object | Plain English | Why it matters |
|---|---|---|
| **Namespace** `ai` | "Make a folder for my AI workloads." | tidy, and later you'll put security rules on it |
| **Deployment** `ollama` | "**Always** keep 1 Ollama running, with this model, within these limits." | **this is the self-healing** |
| **Service** `ollama` | "Give it a fixed address." | pods get new IPs when they're replaced; the Service address never changes |

Three lines in the file worth understanding:

```yaml
args:
- ollama serve & sleep 5 && ollama pull qwen2.5:0.5b && wait
```
Start the Ollama server, then download the model. A **replacement** pod does this by itself, so no human is needed to recover.

```yaml
readinessProbe:
  exec:
    command: ["ollama", "show", "qwen2.5:0.5b"]
```
Kubernetes only marks the pod **Ready** (able to take traffic) once the model is actually loaded, not just when the container has started.

```yaml
resources:
  requests: { cpu: "1", memory: 2Gi }
  limits:   { memory: 4Gi }
```
Caps memory at 4 GB, so the model can't starve the cluster's brain running on the same machine.

### Apply it

```bash
kubectl apply -f ollama.yaml
kubectl get pods -n ai -w   # -w = watch live. Ctrl+C to stop.
```

**What Kubernetes does after `apply`:**

1. The **API server** receives your order and saves it in **etcd**.
2. The **scheduler** sees a pod with no home and assigns it to the node.
3. The **kubelet** tells **containerd** to run it.
4. containerd downloads the Ollama image (through NAT).
5. The container starts the server and downloads the model.
6. The **readiness probe** checks every 5 seconds: "is the model loaded?" Once it is, you'll see `1/1 Running`.

In this lab, the first start took about 2 minutes.

### Ask it a question

```bash
kubectl exec -n ai deploy/ollama -- ollama run qwen2.5:0.5b "Explain Kubernetes in one sentence."
```

`kubectl exec` runs a command **inside** a running container. `deploy/ollama` lets Kubernetes find whichever pod currently belongs to that Deployment.

**What it said:**

> Kubernetes (K8s) is an open-source platform that allows for the orchestration and management of multiple virtualized machines, commonly known as containers, that run on a cluster of physical or virtual servers.

**It's wrong.** Containers are not virtual machines. The model predicts likely-sounding words, not checked facts.

**It also can't do current events.** When I asked about a news event happening that day, it declined. It's frozen at the point its training stopped, and small models are also trained to avoid politics. Chatbots that seem to know today's news have **search tools** added on top of the model.

---

## 6. Part D: break it and watch it heal

This is the point of the whole lab.

```bash
kubectl get pods -n ai
# ollama-f8fc94bd5-2p4g4   1/1   Running   0   22m
```

**Reading the pod name:**

| Part | Meaning | Changes? |
|---|---|---|
| `ollama` | the Deployment | no |
| `f8fc94bd5` | the ReplicaSet (a version of your recipe) | no |
| `2p4g4` | this exact pod | **yes** |

Now kill it:

```bash
kubectl delete pod -n ai -l app=ollama; kubectl get pods -n ai -w
```

- `-l app=ollama` deletes by **label** (a name tag). The YAML gave the pods `app: ollama`, and that's how the Deployment tracks *its* pods.
- `;` means "then run the next command".

**Result:**

```
pod "ollama-f8fc94bd5-2p4g4" deleted from ai namespace
NAME                     READY   STATUS    RESTARTS   AGE
ollama-f8fc94bd5-kzvg8   1/1     Running   0          32s
```

`2p4g4` is gone, and **`kzvg8` replaced it. I never asked for it.**

### Kubernetes' own diary: events

```bash
kubectl get events -n ai --sort-by=.lastTimestamp
```

The full output is in [`events.txt`](./events.txt). The important lines:

```
4m47s  SuccessfulCreate  replicaset/ollama-f8fc94bd5  Created pod: ollama-f8fc94bd5-kzvg8
4m47s  Killing           pod/ollama-f8fc94bd5-2p4g4   Stopping container ollama
4m46s  Pulled            pod/ollama-f8fc94bd5-kzvg8   ...in 559ms...
4m35s  Unhealthy         pod/ollama-f8fc94bd5-kzvg8   Readiness probe failed: model 'qwen2.5:0.5b' not found
```

**What it shows:**

1. **The new pod was created in the same second the old one was killed.** Kubernetes saw **0 running instead of 1** and fixed it straight away.
2. **The ReplicaSet made the pod, not the Deployment directly.** The chain is **Deployment** (your order) → **ReplicaSet** (keeps the count) → **Pod**.
3. **Caching:** the first image pull took **1m58s**, the second took **559ms**, because the image was already on the node. It's also **3.5 GB**, which is huge, and a big image means a big attack surface. A later lab scans it.
4. **The `Warning` is the safety net working.** For about 11 seconds the container ran but the model was still downloading, so the probe said "not ready" and Kubernetes sent it no traffic.
5. **Why it was already `1/1` at 32 seconds:** `kubectl delete` waits while the old pod shuts down gracefully, which takes up to 30 seconds. Kubernetes started the replacement while I was still deleting.

**This is why AI runs on Kubernetes.** Models need to stay up, and Kubernetes does the 3am fixing for you.

---

## 7. Problems I hit and how I fixed them

| Problem | What it really meant | Fix |
|---|---|---|
| `Required 'compute.networks.create' permission` | I could view compute but not create | grant the smallest role holding that permission (Part A0) |
| An "admin" role still couldn't create anything | access-admin roles **grant** access; they don't **use** resources | grant yourself the specific role, and log it |
| Couldn't create a separate project's VM: `Billing must be enabled` (`FAILED_PRECONDITION`) | not a permission problem: no payment method linked | a project needs billing before it can run VMs |
| IAP SSH: `4003: failed to connect to backend` | IAP let me in, but the VM wasn't answering yet | wait for boot and retry. (`4033` would mean an *identity* problem) |
| `gcloud compute instances stop` → `403 ... authenticated as lab-vm-sa` | I typed it **inside the VM**, where gcloud acts as the zero-role identity | `exit` first. This error **proves** the VM identity can't do anything |
| WSL: `Input/output error` on `/usr/bin/sed` and other basic files | WSL's virtual disk broke after Windows slept | run `wsl --shutdown` in **PowerShell** (not inside WSL), then reopen |
| Ran `wsl --shutdown` inside WSL | it's a Windows command | check your prompt: `user@machine` = Linux, `PS C:\>` = Windows |

**The prompt rule:** before any command, read your prompt.
- `you@your-laptop` means you're on your laptop.
- `user@lab-1` means you're on the VM.
- `PS C:\...>` means you're in Windows PowerShell.

Same command, different place, different identity, different result.

---

## 8. Shortcuts I took (and will fix later)

Being honest about shortcuts is part of doing security work.

| Shortcut | Risk | Fixed in |
|---|---|---|
| `ollama/ollama:latest` is not pinned to a version or digest | the image can change under you | the image-scanning lab |
| Removed the control-plane taint | apps share a machine with the cluster's brain | fine for a one-node lab; production uses worker nodes |
| The container runs with default security settings | it may run as root with more privileges than needed | the Pod Security lab |
| No network policies | any pod can talk to the model | the network policy lab |
| The model re-downloads on every restart | slower recovery and extra download cost | later: persistent storage |

---

## 9. What I learned

- **Kubernetes is a promise-keeper.** You describe what should exist, and it keeps checking and fixing.
- **Build the security first, then the thing.** Nothing should exist unprotected, even for a minute.
- **Docs examples aren't secure defaults.** GCP's own suggested firewall rule would have opened SSH to the internet.
- **Network controls who can reach it. Identity controls what it can reach.**
- **A model is frozen at training time** and can sound confident while being wrong.
- **Error messages are instructions.** Each one named exactly what was missing.

---

## 10. Clean up and costs

**Stop the VM when you're not using it** (from your laptop, not the VM):

```bash
gcloud compute instances stop lab-1 --zone=europe-west2-a --project=<project-id>
gcloud compute instances start lab-1 --zone=europe-west2-a --project=<project-id>
```

The cluster survives a stop and start, because containerd, kubelet and the kernel settings all start at boot. After starting, check with `kubectl get nodes`.

**Delete everything** when you're finished with the series:

```bash
gcloud compute instances update lab-1 --no-deletion-protection --zone=europe-west2-a --project=<project-id>
gcloud compute instances delete lab-1 --zone=europe-west2-a --project=<project-id>
gcloud compute routers nats delete lab-nat --router=lab-router --region=europe-west2 --project=<project-id>
gcloud compute routers delete lab-router --region=europe-west2 --project=<project-id>
gcloud compute firewall-rules delete lab-allow-ssh-iap --project=<project-id>
gcloud compute networks subnets delete lab-subnet --region=europe-west2 --project=<project-id>
gcloud compute networks delete lab-net --project=<project-id>
gcloud iam service-accounts delete lab-vm-sa@<project-id>.iam.gserviceaccount.com --project=<project-id>
```

Then remove any roles you granted yourself for the lab.

---

**Versions used:** Ubuntu 24.04.5 · Kubernetes v1.37.3 · containerd 2.2.1 · Cilium 1.20.3 · Ollama (latest, Dec 2026) · Qwen 2.5 0.5B

**Next lab:** what a GPU server actually is.
