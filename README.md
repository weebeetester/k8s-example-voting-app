# Example Voting app demonstrating the basics of K8S

## Run as pods

```bash
cd pods
kubectl apply -f .
```

## Run as deployments

```bash
cd deployments
kubectl apply -f .
```

## Cleanup
```bash
cd pods
kubectl delete -f .
cd deployments
kubectl delete -f .
```

