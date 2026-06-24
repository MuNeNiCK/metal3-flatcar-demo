# Documentation

Read these documents in order:

1. [Runbook](runbook.md) gives the command flow for creating the management
   cluster, starting two `docker-vm-runner` target VMs, installing the
   components, registering control-plane and worker hosts, creating the CAPM3
   workload cluster, installing CNI, and validating Metal3, CAPI, and
   Kubernetes state.
2. [Architecture](architecture.md) explains the management network,
   provisioning network, Metal3 components, and workload-cluster flow.
3. [References](references.md) lists the upstream pages referenced by this demo.

The demo scope is a two-node Metal3 + CAPI/CAPM3 workload cluster: one
control-plane node and one worker node, both started as `docker-vm-runner`
target VMs.

The runbook uses kind for the management cluster and Docker Compose for the
target VMs. The manifests contain the demo values used by those target VMs.
