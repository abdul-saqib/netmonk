### NetMonk 🛡️

**NetMonk** is a lightweight Kubernetes controller that monitors Pod resources and protects the integrity of Kubernetes NetworkPolicies by preventing changes to pod labels that are referenced by active NetworkPolicy selectors.

By ensuring that critical labels remain immutable, NetMonk helps platform teams maintain secure, predictable, and consistent network behavior across Kubernetes clusters.

---

#### 🚀 Features

- 🔍 **Real-time Pod Monitoring**  
  Watches Pod create and update events across the cluster.

- 🔒 **NetworkPolicy Label Protection**  
  Prevents changes to pod labels that are actively used by NetworkPolicy selectors.

- ⚖️ **Policy Integrity Enforcement**  
  Ensures NetworkPolicies continue to behave as intended by blocking label drift.

- ☸️ **Kubernetes-Native**  
  Designed as a Kubernetes controller for seamless cluster integration.

- 🪶 **Lightweight & Focused**  
  Minimal footprint with a single responsibility: protect NetworkPolicy behavior.

---

#### 🧠 How NetMonk Works

1. NetMonk watches all **NetworkPolicy** resources to determine which labels are used in selectors.
2. It monitors **Pod** create and update events in real time.
3. When a Pod label change is detected:
   - If the label is referenced by an active NetworkPolicy, the change is blocked or flagged.
   - If the label is not used by any NetworkPolicy, the update is allowed.
4. This guarantees consistent and predictable network enforcement.

---

#### Prerequisites

Ensure the following are installed:

* Go 1.21+
* Podman
* KIND
* kubectl
* make


#### 1. Build the Controller Image

Run:

```sh
make build
```

This uses Podman to build the controller image using the provided Dockerfile.

---

#### 2. Load Image into KIND

KIND cannot directly see Podman images. Load the image explicitly:

```sh
make load
```

This pushes the built image into the internal container runtime of your KIND nodes.

---

#### 3. Deploy the Controller

Apply RBAC and controller Deployment manifests:

```sh
make deploy
```

Or use the combined workflow:

```sh
make all
```
