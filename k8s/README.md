# Medicare Hub on Kubernetes

These manifests are for a local Kind demo. The API intentionally uses the reserved
`.invalid` database hostname, so it logs a PostgreSQL connection error and stays
unavailable. The separate memory job is capped at 64 MiB and should finish as
`OOMKilled`. No real database URL or credential is checked into this repository.

## Build images

Run from the `medicarehub` repository root:

```powershell
docker build -f apps\api\Dockerfile -t medicarehub-api:local .
docker build -f apps\web\Dockerfile -t medicarehub-web:local .
```

## Create an isolated Kind cluster

The commands use a workspace-local kubeconfig and do not change the active kubectl
context. They create a separate cluster named `medicarehub`; they do not modify any
other local cluster.

```powershell
New-Item -ItemType Directory -Force .local | Out-Null
kind create cluster --name medicarehub --config k8s\kind-config.yaml --kubeconfig .local\kubeconfig --wait 120s
kind load docker-image medicarehub-api:local medicarehub-web:local --name medicarehub
```

Create random local-only runtime values. The actual working database URL remains in
the Kubernetes Secret and is deliberately not used by the API Deployment:

```powershell
$jwtSecret = node -p "require('node:crypto').randomBytes(48).toString('base64url')"
$dbPassword = node -p "require('node:crypto').randomBytes(32).toString('base64url')"
$databaseUrl = "postgresql://hp:$dbPassword@medicarehub-postgres:5432/hospital_platform?schema=public"
kubectl --kubeconfig .local\kubeconfig apply -f k8s\namespace.yaml
kubectl --kubeconfig .local\kubeconfig -n medicarehub create secret generic medicarehub-runtime --from-literal=JWT_ACCESS_SECRET=$jwtSecret --from-literal=POSTGRES_PASSWORD=$dbPassword --from-literal=DATABASE_URL=$databaseUrl --dry-run=client -o yaml | kubectl --kubeconfig .local\kubeconfig apply -f -
Remove-Variable jwtSecret, dbPassword, databaseUrl
kubectl --kubeconfig .local\kubeconfig apply -k k8s
```

## Inspect the failures

```powershell
kubectl --kubeconfig .local\kubeconfig -n medicarehub get pods
kubectl --kubeconfig .local\kubeconfig -n medicarehub logs deployment/medicarehub-api --previous
kubectl --kubeconfig .local\kubeconfig -n medicarehub describe pod -l app=medicarehub-memory-oom
```

The API pod restarts because `medicarehub-postgres.invalid` cannot resolve. PostgreSQL
and Redis remain healthy, making the bad connection target the failure. The OOM job
allocates memory only inside its 64 MiB container limit.

The frontend remains accessible for the demo:

```powershell
kubectl --kubeconfig .local\kubeconfig port-forward -n medicarehub service/medicarehub-web 8080:80
```

Open `http://localhost:8080`. API requests will fail until the API's
`DATABASE_URL` is switched to the `medicarehub-runtime` Secret's `DATABASE_URL` key.
Do not copy the generated local secret into a manifest or commit it.

To remove only this demo cluster, run:

```powershell
kind delete cluster --name medicarehub --kubeconfig .local\kubeconfig
```

## Export a kubeconfig for Faultline

The Faultline exporter uses the active `kubectl` context. Point it at this
demo's isolated kubeconfig before running it:

```powershell
$env:KUBECONFIG = (Resolve-Path .local\kubeconfig).Path
kubectl config current-context
.\scripts\Export-FaultlineKubeconfig.ps1 -MedicareHubAddress 192.168.18.35
```

Replace the example address with the IPv4 address and API port reachable from
the Faultline host. The address must also be present in the Kubernetes API
certificate SANs. The generated credential file defaults to
`.local\medicarehub-faultline-kubeconfig.yaml`; transfer it securely and do not
commit it.
