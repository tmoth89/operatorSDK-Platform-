# testapp

**Work in progress:** testapp is a Kubernetes operator for the `TestApp` custom resource. Its behavior and configuration are still under development.

This project uses the [Operator SDK](https://sdk.operatorframework.io/) for operator development and packaging.

## Development

You need Go 1.24 or later. To run locally against the cluster selected by your kubeconfig:

```sh
make install  # Install the CRD
make run      # Run the operator locally
```

Run the unit and envtest suite with:

```sh
make test
```

## Deploy

Build and push the operator image, then deploy it to your current Kubernetes context:

```sh
make docker-build docker-push IMG=<registry>/testapp:<tag>
make deploy IMG=<registry>/testapp:<tag>
```

Try the sample resource with:

```sh
kubectl apply -k config/samples/
```

Remove the sample and operator with:

```sh
kubectl delete -k config/samples/
make undeploy
make uninstall
```

Run `make help` to see the available build, deployment, and Operator SDK bundle targets.

## License

Copyright 2026 Tim Johnson. Licensed under the Apache License, Version 2.0.
