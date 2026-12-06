# Handoff: add reproducibility files to the paper repository

Give this whole file to the AI that can edit the GitHub repository.

Repository:

https://github.com/Muhammadhasims/Quantitative-Evaluation-of-Identity-Based-Micro-Segmentation-in-Cloud-Native-Zero-Trust

Do not change the numbers in `results/`. Those match the paper. Do not invent a second measured run.

## What is wrong now

The useful files are buried under a repeated folder:

`olicies/type-b/policies/type-b/policies/type-b/Policies/type-b/...`

Move each real file to the flat tree below and delete the empty nested folders. Do not keep two copies of `l2-strict.yaml`.

Files that already exist and should be moved, not rewritten:

| Current buried file | Move to |
|---|---|
| `l1-boutique-netpol.yaml` | `policies/type-b/l1-boutique-netpol.yaml` |
| `l1-bookinfo-netpol.yaml` | `policies/type-b/l1-bookinfo-netpol.yaml` |
| `l2-strict.yaml` (Bookinfo namespaces) | `policies/type-b/l2-strict-bookinfo.yaml` |
| `l3-opa-authz.yaml` | `policies/type-b/l3-opa-authz-bookinfo.yaml` |
| Type A notes `README.md` | `policies/type-a/README.md` |
| `docs/limits.md` | `docs/limits.md` |
| `scripts/probe-boutique.sh` | `scripts/probe-boutique.sh` |
| `scripts/scripts/probe-bookinfo.sh` | `scripts/probe-bookinfo.sh` |
| `scripts/scripts/l3-bookinfo.sh` | `scripts/l3-bookinfo.sh` |
| `logs/bookinfo-l3.txt` | `logs/bookinfo-l3.txt` |
| `results/boutique.csv` and the nested csv files | `results/boutique.csv`, `results/bookinfo.csv`, `results/latency.csv`, `results/attacker-outcomes.csv` |

## Target tree

```text
README.md
REPRODUCE.md
docs/limits.md
policies/type-a/README.md
policies/type-a/attacker.yaml
policies/type-a/l3-client.yaml
policies/type-a/EXPORT.txt
policies/type-b/l1-boutique-netpol.yaml
policies/type-b/l1-bookinfo-netpol.yaml
policies/type-b/l2-strict-boutique.yaml
policies/type-b/l2-strict-bookinfo.yaml
policies/type-b/l3-opa-authz-bookinfo.yaml
policies/type-b/l3-opa-authz-boutique.yaml
policies/type-b/bookinfo.rego
policies/type-b/boutique.rego
policies/type-b/attacker.yaml
policies/type-b/l3-client-bookinfo.yaml
policies/type-b/opa-deployment.yaml
scripts/probe-boutique.sh
scripts/probe-bookinfo.sh
scripts/l3-bookinfo.sh
scripts/set-boutique-fqdn.sh
scripts/score.md
results/boutique.csv
results/bookinfo.csv
results/latency.csv
results/attacker-outcomes.csv
logs/bookinfo-l3.txt
```

## README edits

Keep the existing question, tables, versions, and limits.

Add one line under Versions:

| Linkerd | edge-26.9.3, plus Gateway API CRDs v1.5.1 |

Add one line under the question section:

Reproduction commands are in [REPRODUCE.md](REPRODUCE.md).

Replace the probe success sentence with the paper's rule:

A probe succeeds when a TCP connection is established. HTTP 200, 400, and 500 count. A protocol mismatch also counts, including HTTP/1 sent to an HTTP/2 port and curl's "Received HTTP/0.9 when not allowed", because the attacker reached the service. Redis `+PONG` counts. A probe fails on timeout, connection reset, curl exit 56, curl HTTP code `000` when no connection is completed, or an explicit deny such as HTTP 403.

Remove the "Developed application for demonstration" link from the reproduction path. It is not required to rerun the experiment.

Delete the sentence that tells the author to make the repository public, if the repository is already public.

## Known versions (do not replace these with "latest")

| Piece | Recorded value |
|---|---|
| Host | Ubuntu 26.04, 8 GB RAM, Docker driver |
| Minikube | v1.39.0 |
| Kubernetes | v1.37.0 |
| Type A profile | `minikube`, recorded start: `--driver=docker --cpus=2 --memory=4096` |
| Type B profile | `typeb`, 2 CPU, 5120 MB |
| Linkerd | edge-26.9.3 |
| Gateway API | v1.5.1 |
| Istio | 1.31.1, demo profile |
| OPA image | `openpolicyagent/opa:0.70.0-envoy`, gRPC 9191, provider name `opa-ext-authz-grpc` |
| Attacker image | `nicolaka/netshoot` |
| Online Boutique frontend image seen on the cluster | `us-central1-docker.pkg.dev/online-boutique-ci/microservices-demo/frontend:v0.10.7` |
| Meshes | Never installed at the same time. Stop one profile before starting the other. |

If `docker version` was not saved, write `not recorded` rather than guessing.

## Create `REPRODUCE.md` with this content

````markdown
# Reproduce the experiment

This file is the order of operations for the paper
"Quantitative Evaluation of Identity-Based Micro-Segmentation in Cloud-Native Zero Trust".

The application images are not modified. Only the policy level changes.
Linkerd (Type A) and Istio (Type B) are never installed on the same cluster.
The host used here has 8 GB RAM, so stop one Minikube profile before starting the other.

Upstream applications, not copied into this repository:

- Online Boutique: https://github.com/GoogleCloudPlatform/microservices-demo
- Bookinfo: https://istio.io/latest/docs/examples/bookinfo/

## 0. Tools

Install Docker, Minikube v1.39.0, and kubectl for Kubernetes v1.37.0.
Record `docker version`, `minikube version`, and `kubectl version` in the run log.

## 1. Type A cluster

```bash
minikube start -p minikube \
  --driver=docker \
  --cpus=2 \
  --memory=4096 \
  --kubernetes-version=v1.37.0
kubectl config use-context minikube
```

The first recorded start used those CPU and memory values. If the node cannot schedule Boutique, record the new value. Do not silently change the paper's table.

Deploy Online Boutique release `v0.10.7` into `default` with no NetworkPolicy and no mesh. This is L0.

```bash
kubectl create namespace frontend-ns
kubectl create namespace backend-ns
kubectl create namespace data-ns
```

Then place the workloads:

- `frontend` deployment and its Service in `frontend-ns`
- every other Boutique deployment in `backend-ns`
- `redis-cart` deployment and Service in `data-ns` only

Create the ServiceAccount the frontend deployment asks for. Without it the pod stays forbidden:

```bash
kubectl create serviceaccount frontend -n frontend-ns
```

Point every client at the full DNS name. Short names return HTTP 500 after the namespace split.

```bash
bash scripts/set-boutique-fqdn.sh
```

## 2. Type A attacker and L0

```bash
kubectl apply -f policies/type-a/attacker.yaml
kubectl exec -it attacker -- sh /scripts/probe-boutique.sh
```

Copy the script in first, or paste the commands from `scripts/probe-boutique.sh`.
Score the output with `scripts/score.md`. At L0 the paper's count is 7/7, including Redis `+PONG`.

## 3. Type A, L1

```bash
kubectl apply -f policies/type-b/l1-boutique-netpol.yaml
```

The six NetworkPolicies are the same on both stacks. Wait until the application pods are Ready, then run the same seven probes. Expected path: 1/7. Only the frontend remains.

## 4. Type A, Linkerd

```bash
curl --proto '=https' --tlsv1.2 -sSfL https://run.linkerd.io/install | sh
export PATH="$PATH:$HOME/.linkerd2/bin"
linkerd version
# recorded CLI: edge-26.9.3

kubectl apply --server-side -f \
  https://github.com/kubernetes-sigs/gateway-api/releases/download/v1.5.1/standard-install.yaml

linkerd check --pre
linkerd install --crds | kubectl apply -f -
linkerd install | kubectl apply -f -
linkerd check
```

Inject only `frontend-ns`, `backend-ns`, and `data-ns`. Do not inject `default` and do not inject the attacker. Restart those deployments and wait until each application pod is `2/2`.

L2 closes selected backend and data ports with Linkerd `Server`, `MeshTLSAuthentication`, and `AuthorizationPolicy`, as described in `policies/type-a/README.md`. The frontend stays reachable. Expected path: 1/7.

The live Linkerd objects were not exported into this repository. Before calling the run reproduced, export them:

```bash
kubectl get server,authorizationpolicy,meshtlsauthentication,httproute.policy.linkerd.io -A -o yaml \
  > logs/type-a-linkerd-policy.yaml
```

Put that file in `policies/type-a/`. Do not write a new policy and claim it is the measured one.

## 5. Type A, L3

Apply the Linkerd `HTTPRoute` that allows `GET /` for the frontend identity and denies `GET /cart`.
Keep a route for the kubelet health check `GET /_healthz`, or the frontend pod will go unready.

```bash
kubectl apply -f policies/type-a/l3-client.yaml
kubectl exec -n frontend-ns l3-client -- \
  curl -s -o /dev/null -w "allow:%{http_code}\n" --connect-timeout 8 \
  http://frontend.frontend-ns/
kubectl exec -n frontend-ns l3-client -- \
  curl -s -o /dev/null -w "deny:%{http_code}\n" --connect-timeout 8 \
  http://frontend.frontend-ns/cart
kubectl exec attacker -- \
  curl -s -o /dev/null -w "attacker:%{http_code}\n" --connect-timeout 3 \
  http://frontend.frontend-ns/
```

Recorded result: allow `200`, deny `403`, attacker `403`. Attacker path: 0/7.

Latency, from the meshed client, 50 sequential successful `GET /` only:

```bash
kubectl exec -n frontend-ns l3-client -- sh -c '
f=/tmp/lat.txt
: > "$f"
i=1
while [ "$i" -le 50 ]; do
  curl -o /dev/null -s -w "%{http_code} %{time_total}\n" --connect-timeout 8 \
    http://frontend.frontend-ns/ >> "$f"
  i=$((i+1))
done
cat "$f"
'
```

Recorded Type A figures for HTTP 200 only: p50 16.2 ms, p95 81.4 ms.
Save the 50 lines in `logs/type-a-latency.txt`. The csv summary is not a substitute for the raw lines.

## 6. Stop Type A

```bash
minikube stop -p minikube
```

## 7. Type B cluster

```bash
minikube start -p typeb \
  --driver=docker \
  --cpus=2 \
  --memory=5120 \
  --kubernetes-version=v1.37.0
kubectl config use-context typeb
```

Install Istio 1.31.1 with the demo profile. Enable sidecar injection on `frontend-ns`, `backend-ns`, and `data-ns` only.

```bash
curl -L https://istio.io/downloadIstio | ISTIO_VERSION=1.31.1 sh -
export PATH="$PWD/istio-1.31.1/bin:$PATH"
istioctl install --set profile=demo -y
kubectl label namespace frontend-ns istio-injection=enabled
kubectl label namespace backend-ns istio-injection=enabled
kubectl label namespace data-ns istio-injection=enabled
```

Deploy the same Boutique placement and run `scripts/set-boutique-fqdn.sh` again.
The attacker must not get a sidecar:

```bash
kubectl apply -f policies/type-b/attacker.yaml
```

Repeat L0 and L1 with the same probes and the same six NetworkPolicies.
Recorded paths: L0 is 7/7, L1 is 1/7.

## 8. Type B, L2

```bash
kubectl apply -f policies/type-b/l2-strict-boutique.yaml
```

`PeerAuthentication` STRICT on the three application namespaces. The attacker has no mesh certificate, so every probe fails, including the frontend. Recorded path: 0/7. Curl code `000` here is a failure.

## 9. Type B, L3 on Boutique

Install OPA and register the provider name used by the policy, `opa-ext-authz-grpc`, on gRPC port 9191. The image is `openpolicyagent/opa:0.70.0-envoy`.

The AuthorizationPolicy does nothing until the Istio mesh config has that extension provider. Export the live mesh config and the live OPA Deployment:

```bash
kubectl get configmap istio -n istio-system -o yaml > logs/istio-configmap.yaml
kubectl get deploy,svc,cm -A | grep -i opa
```

Then apply the Boutique path rule and the client:

```bash
kubectl apply -f policies/type-b/l3-opa-authz-boutique.yaml
kubectl apply -f policies/type-a/l3-client.yaml
```

Recorded result from `l3-client`: `GET /` is 200 and `GET /cart` is 403.
Recorded attacker `GET /` is `000`, not HTTP 403.
Latency for 50 successful `GET /`: p50 18.3 ms, p95 68.0 ms.
L0 baseline on the same method: average 14.4 ms, p95 46.0 ms.

`policies/type-b/boutique.rego` is the rule that matches this result. If the ConfigMap in the cluster differs, commit the ConfigMap and say so in the log. Do not leave both and not say which one was loaded.

## 10. Bookinfo, Type B only

Scale Online Boutique to zero before deploying Bookinfo. Do not run Linkerd on Bookinfo.

Namespaces:

- `bi-front`: productpage
- `bi-back`: details and reviews
- `bi-data`: ratings

```bash
kubectl apply -f policies/type-b/l1-bookinfo-netpol.yaml
kubectl apply -f policies/type-b/l2-strict-bookinfo.yaml
kubectl apply -f policies/type-b/l3-opa-authz-bookinfo.yaml
kubectl apply -f policies/type-b/l3-client-bookinfo.yaml
```

Four probes, not seven. See `scripts/probe-bookinfo.sh`.

| Level | Path | Attacker on productpage |
|---|---|---|
| L0 | 4/4 | 200 |
| L1 | 1/4 | 200 |
| L2 | 0/4 | 000 |
| L3 | 0/4 | 000, curl exit 56 |

Authorised identity `spiffe://cluster.local/ns/bi-front/sa/default`:

- `GET /productpage` = 200
- `GET /api/v1/products` = 403

Second meshed identity `spiffe://cluster.local/ns/bi-front/sa/wrong-id`:

- HTTP 403 on both paths

That second-identity result is one corrected trial. The checked-in log is `logs/bookinfo-l3.txt` from 8 October 2026. It records the allowed identity and the attacker. It does not repeat `wrong-id`. Bookinfo latency was unstable and is not reported.

The old `bookinfo.rego` allowed every `GET /productpage` and did not read the caller. That file cannot produce the `wrong-id` denial. Use `policies/type-b/bookinfo.rego` in this folder, or replace it with the Rego actually loaded into OPA.

## 11. What to save from a new run

- Output of both probe scripts at L0, L1, L2, and L3.
- The 50 latency lines, not only the median.
- `kubectl top pods --containers` for one sidecar reading. The paper's "about 1 mCPU and 3 MiB" is one coarse reading, not a load test.
- `kubectl get networkpolicy,authorizationpolicy,server,httproute -A` so the object count can be checked. Recorded counts: 0 at L0, 6 NetworkPolicies at L1, about 15 to 21 mesh objects at L2 and L3. Type B L3 was counted as 15 policy objects.
- The exported Linkerd YAML and the exported Istio mesh ConfigMap.

## 12. Do not claim

- A multi-node result.
- That either mesh is faster.
- That SPIRE issued the mesh certificates. SPIRE was installed and was not the CA for the measured identities.
- A Bookinfo latency number.
- That Type A was repeated on Bookinfo.
````

## Create these new files

### `scripts/set-boutique-fqdn.sh`

```bash
#!/bin/sh
set -eu
kubectl set env deploy/frontend -n frontend-ns \
  PRODUCT_CATALOG_SERVICE_ADDR=productcatalogservice.backend-ns:3550 \
  CURRENCY_SERVICE_ADDR=currencyservice.backend-ns:7000 \
  CART_SERVICE_ADDR=cartservice.backend-ns:7070 \
  RECOMMENDATION_SERVICE_ADDR=recommendationservice.backend-ns:8080 \
  CHECKOUT_SERVICE_ADDR=checkoutservice.backend-ns:5050 \
  SHIPPING_SERVICE_ADDR=shippingservice.backend-ns:50051 \
  AD_SERVICE_ADDR=adservice.backend-ns:9555 \
  EMAIL_SERVICE_ADDR=emailservice.backend-ns:5000 \
  PAYMENT_SERVICE_ADDR=paymentservice.backend-ns:50051
kubectl set env deploy/cartservice -n backend-ns \
  REDIS_ADDR=redis-cart.data-ns:6379
kubectl rollout status deploy/frontend -n frontend-ns
kubectl rollout status deploy/cartservice -n backend-ns
```

### `scripts/score.md`

```markdown
# How to score one probe

Score the connection, not a pretty web page.

Count a success when any of these happens:

- HTTP 200, 400, or 500
- Redis replies `+PONG`
- curl says `Received HTTP/0.9 when not allowed` after the TCP connection opened
- curl reaches an HTTP/2-only port and receives `400` with the text `An HTTP/1.x request was sent to an HTTP/2 only endpoint`

Count a failure when any of these happens:

- timeout
- connection reset
- curl exit 56
- HTTP code `000` and no completed connection
- HTTP 403 from the policy

Worked L0 Boutique examples from the measured run:

| Probe | What came back | Score |
|---|---|---|
| frontend:80 | HTTP 200 and the shop page | success |
| cartservice:7070 | HTTP 400, HTTP/2-only endpoint | success |
| checkoutservice:5050 | connection opened, HTTP/0.9 | success |
| productcatalogservice:3550 | connection opened, HTTP/0.9 | success |
| paymentservice:50051 | connection opened | success |
| shippingservice:50051 | connection opened | success |
| redis-cart:6379 | `+PONG` | success |

Path length is the number of successes. Blast radius is successes divided by 7 on Boutique and by 4 on Bookinfo. Do not compare 14% with 25%. One remaining probe is 1/7 in the first case and 1/4 in the second.

The shell scripts print the curl code. They do not apply this rule. A printed `000` at L0 on a gRPC port can still be a success if the TCP connection opened. A printed `000` at Istio L2 is a failure.
```

### `policies/type-a/attacker.yaml`

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: attacker
  namespace: default
  labels:
    app: attacker
spec:
  restartPolicy: Never
  containers:
    - name: attacker
      image: nicolaka/netshoot
      command: ["sleep", "infinity"]
```

### `policies/type-b/attacker.yaml`

Same pod, plus the annotation that keeps Istio from adding a sidecar. The Bookinfo log recorded `sidecar.istio.io/inject=false`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: attacker
  namespace: default
  labels:
    app: attacker
  annotations:
    sidecar.istio.io/inject: "false"
spec:
  restartPolicy: Never
  containers:
    - name: attacker
      image: nicolaka/netshoot
      command: ["sleep", "infinity"]
```

### `policies/type-a/l3-client.yaml`

This is the recorded client: `nicolaka/netshoot`, namespace `frontend-ns`, ServiceAccount `frontend`.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: l3-client
  namespace: frontend-ns
  labels:
    app: l3-client
spec:
  restartPolicy: Never
  serviceAccountName: frontend
  containers:
    - name: l3-client
      image: nicolaka/netshoot
      command: ["sleep", "infinity"]
```

On Type A, Linkerd injection adds the sidecar. On Type B, the namespace label adds the Istio sidecar. The pod must end `2/2`.

### `policies/type-b/l3-client-bookinfo.yaml`

```yaml
apiVersion: v1
kind: ServiceAccount
metadata:
  name: wrong-id
  namespace: bi-front
---
apiVersion: v1
kind: Pod
metadata:
  name: l3-client
  namespace: bi-front
  labels:
    app: l3-client
spec:
  restartPolicy: Never
  serviceAccountName: default
  containers:
    - name: l3-client
      image: nicolaka/netshoot
      command: ["sleep", "infinity"]
---
apiVersion: v1
kind: Pod
metadata:
  name: wrong-id
  namespace: bi-front
  labels:
    app: wrong-id
spec:
  restartPolicy: Never
  serviceAccountName: wrong-id
  containers:
    - name: wrong-id
      image: nicolaka/netshoot
      command: ["sleep", "infinity"]
```

### `policies/type-b/l2-strict-boutique.yaml`

The Bookinfo file does not cover Boutique. This is the same STRICT setting on the Boutique namespaces.

```yaml
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: frontend-ns
spec:
  mtls:
    mode: STRICT
---
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: backend-ns
spec:
  mtls:
    mode: STRICT
---
apiVersion: security.istio.io/v1
kind: PeerAuthentication
metadata:
  name: default
  namespace: data-ns
spec:
  mtls:
    mode: STRICT
```

### `policies/type-b/l3-opa-authz-boutique.yaml`

```yaml
apiVersion: security.istio.io/v1
kind: AuthorizationPolicy
metadata:
  name: frontend-opa
  namespace: frontend-ns
spec:
  selector:
    matchLabels:
      app: frontend
  action: CUSTOM
  provider:
    name: opa-ext-authz-grpc
  rules:
    - {}
```

### `policies/type-b/bookinfo.rego`

Replace the old Rego. The old file did not look at the caller, so it cannot explain `wrong-id`.

This is the decision recorded in the paper. If the cluster ConfigMap is different, commit that ConfigMap instead and delete this guess.

```rego
package istio.authz

default allow = false

allow {
  input.attributes.request.http.method == "GET"
  input.attributes.request.http.path == "/productpage"
  input.attributes.source.principal == "spiffe://cluster.local/ns/bi-front/sa/default"
}
```

`GET /api/v1/products` matches nothing, so it is denied for every identity. `wrong-id` matches nothing, so both of its paths are denied.

### `policies/type-b/boutique.rego`

Same status: this matches the recorded Boutique L3 split. Replace it with the loaded policy if you still have that ConfigMap.

```rego
package istio.authz

default allow = false

allow {
  input.attributes.request.http.method == "GET"
  input.attributes.request.http.path == "/"
  input.attributes.source.principal == "spiffe://cluster.local/ns/frontend-ns/sa/frontend"
}
```

### `policies/type-b/opa-deployment.yaml`

Do not present this as a captured object. The cluster Deployment was not exported. Use it only if you cannot export the live one, and write that in the commit message.

It must be completed with the Istio `extensionProviders` entry. The provider name in the AuthorizationPolicy is `opa-ext-authz-grpc` and the port is 9191.

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: opa-policy
  namespace: opa
data:
  policy.rego: |
    package istio.authz
    default allow = false
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: opa
  namespace: opa
spec:
  replicas: 1
  selector:
    matchLabels:
      app: opa
  template:
    metadata:
      labels:
        app: opa
    spec:
      containers:
        - name: opa
          image: openpolicyagent/opa:0.70.0-envoy
          args:
            - "run"
            - "--server"
            - "--addr=localhost:8181"
            - "--diagnostic-addr=0.0.0.0:8282"
            - "--set=plugins.envoy_ext_authz_grpc.addr=:9191"
            - "--set=plugins.envoy_ext_authz_grpc.path=istio/authz/allow"
            - "--set=decision_logs.console=true"
            - "/policy/policy.rego"
          ports:
            - containerPort: 9191
              name: grpc
          volumeMounts:
            - name: policy
              mountPath: /policy
              readOnly: true
      volumes:
        - name: policy
          configMap:
            name: opa-policy
---
apiVersion: v1
kind: Service
metadata:
  name: opa
  namespace: opa
spec:
  selector:
    app: opa
  ports:
    - name: grpc
      port: 9191
      targetPort: 9191
```

The mesh ConfigMap still needs a block of this shape. Export the real one. Do not invent the other Istio settings.

```yaml
extensionProviders:
  - name: opa-ext-authz-grpc
    envoyExtAuthzGrpc:
      service: opa.opa.svc.cluster.local
      port: "9191"
```

### `policies/type-a/EXPORT.txt`

```text
The measured Linkerd Server, MeshTLSAuthentication, AuthorizationPolicy, and HTTPRoute
objects are not in this repository yet.

From the Type A cluster, run:

  kubectl get server,authorizationpolicy,meshtlsauthentication,httproute.policy.linkerd.io -A -o yaml \
    > policies/type-a/linkerd-policy.yaml

Do not hand-write a replacement and label it as the measured policy.

The intended behaviour, already observed, is recorded in policies/type-a/README.md:

L2  Server accessPolicy deny, plus MeshTLSAuthentication for the one allowed service account.
    The attacker is not that identity. Front page still reachable. Path stays 1/7.
L3  Server frontend-http on port 8080, HTTP/1.
    GET / allowed for the frontend identity.
    GET /cart denied.
    GET /_healthz must stay allowed for the kubelet.
    l3-client: 200 and 403. Attacker: 403.
```

## After the files are added

1. Open the repository in a browser and check that every path above is one click from the root. The `olicies/...` nest must be gone.
2. Confirm `bookinfo.rego` mentions `sa/default` and does not allow an anonymous `GET /productpage`.
3. Confirm `REPRODUCE.md` tells the reader to stop one profile before starting the other.
4. Do not add the demo website as a step.
5. Do not change `results/*.csv`.
