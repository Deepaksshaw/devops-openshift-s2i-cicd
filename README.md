# Project 11: Enterprise Red Hat OpenShift S2I Deployment & TLS Routing

## Overview
This project demonstrates cloud-native application delivery on **Red Hat OpenShift** (via the Red Hat Developer Sandbox) using **Source-to-Image (S2I)**. Instead of building container images locally, OpenShift clones source code directly from GitHub, builds an immutable UBI9 Node.js 20 image inside the cluster, pushes it to the internal registry, and exposes the running workload via an edge-terminated HTTPS **`Route`**.

---

## OpenShift S2I & Ingress Architecture
```text
[GitHub Repo: devops-multi-arch-ci]
                 │
                 ▼ (oc new-app nodejs:20-ubi9~<repo>)
┌────────────────────────────────────────────────────────┐
│ OpenShift Build & Registry Pipeline                    │
│  1. BuildConfig (s2i-node-demo) clones & builds image  │
│  2. ImageStream stores tagged image in internal registry│
└────────────────────────────────────────────────────────┘
                 │ (ImageChange Trigger)
                 ▼
┌────────────────────────────────────────────────────────┐
│ OpenShift Runtime & Edge Ingress                       │
│  - Deployment: s2i-node-demo (PORT=8080, non-root UID) │
│  - Service: ClusterIP (8080/TCP)                       │
│  - Route: Edge TLS Termination (*.openshiftapps.com)   │
└────────────────────────────────────────────────────────┘
```

---

## Key OpenShift & DevOps Practices Implemented
* **Source-to-Image (S2I) Build Automation:** Uses Red Hat's Universal Base Image (`nodejs:20-ubi9`) to compile application dependencies inside a controlled build pod (`s2i-node-demo-1-build`) without requiring a local Docker daemon.
* **Arbitrary Non-Root UID Security (SCC):** OpenShift enforces strict `restricted-v2` Security Context Constraints (SCC), running containers as an assigned high-numbered non-root UID automatically.
* **Port Alignment & Runtime Configuration:** Configured `PORT=8080` via `oc set env deployment/s2i-node-demo PORT=8080` to align the Node.js HTTP listener with OpenShift's standard unprivileged `8080/TCP` Service target.
* **Edge TLS Termination (`Route`):** Exposed the internal `ClusterIP` service externally over HTTPS using an OpenShift `Route` with automatic TLS edge termination.

---

## Setup & Execution Commands

### 1. Log In to OpenShift Sandbox via `oc` CLI
```bash
oc login --token=<SANDBOX_TOKEN> --server=<SANDBOX_API_SERVER>
```

### 2. Build & Deploy Directly from Git via S2I
```bash
oc new-app nodejs:20-ubi9~https://github.com --name=s2i-node-demo
oc logs -f bc/s2i-node-demo
oc set env deployment/s2i-node-demo PORT=8080
```

### 3. Expose Edge HTTPS Route & Verify
```bash
oc create route edge s2i-node-demo --service=s2i-node-demo
oc get bc,is,pods,svc,route
curl -s "https://\$(oc get route s2i-node-demo -o jsonpath='{.spec.host}')/"
```
