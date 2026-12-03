# Self-host on Kubernetes

Two options, both with a password and persistent storage:

- **Valkey 9:** the Valkey project's own Helm chart. It also covers replicas
  and Sentinel when you need high availability.
- **Redis 8:** a small manifest in this repo for one Redis node. Redis Ltd's
  own Kubernetes operator is for Redis Enterprise only.

Both expect a default StorageClass in the cluster.

## Valkey 9 with the official Helm chart

```sh
kubectl create secret generic valkey-users \
  --from-literal=default="$(openssl rand -base64 32)"
helm repo add valkey https://valkey.io/valkey-helm/
helm install valkey valkey/valkey -f kubernetes/valkey-values.yaml
```

[`kubernetes/valkey-values.yaml`](../kubernetes/valkey-values.yaml) turns on
the password for the `default` user and a 1 Gi volume. For replicas, Sentinel
and every other setting, see the chart's
[README](https://github.com/valkey-io/valkey-helm).

## Redis 8 with a plain manifest

```sh
kubectl create secret generic redis-password \
  --from-literal=password="$(openssl rand -base64 32)"
kubectl apply -f kubernetes/redis.yaml
kubectl rollout status statefulset/redis
```

[`kubernetes/redis.yaml`](../kubernetes/redis.yaml) runs one Redis 8 pod with
append-only persistence on a 1 Gi volume, behind a `redis` Service on port
6379. Change the storage size and memory limit to fit your data.

## Connect

Inside the cluster, apps connect to the Service name, for example
`redis://default:<password>@redis:6379`. Read the password from its secret:

```sh
kubectl get secret redis-password -o jsonpath='{.data.password}' | base64 -d
```

To try it from your machine:

```sh
kubectl port-forward svc/redis 6379:6379
```

Then connect to `127.0.0.1:6379` as [connect.md](connect.md) shows. For the
Valkey release, find its Service name with `kubectl get svc`. Keep the Service
internal; do not expose Redis with a public LoadBalancer.

## Why not the Bitnami chart?

Since 2025 Bitnami's free Redis and Valkey images have moved to a legacy
repository that gets no updates, and current images need a paid subscription.
See [bitnami/charts#35164](https://github.com/bitnami/charts/issues/35164).
