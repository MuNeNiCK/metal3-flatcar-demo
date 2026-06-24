# Architecture

This demo provisions two target VMs with Metal3, then creates a two-node
Flatcar workload cluster with CAPI/CAPM3.

## Network

![Logical network diagram](assets/network.svg)

Editable source: [network.drawio](assets/network.drawio).

Ironic has a management side and a provisioning side. BMO and Ironic reach each
target Redfish endpoint on the management network. Ironic DHCP/PXE/deploy
traffic and the installed Flatcar node IPs use the provisioning network.
The target VM containers use `docker-vm-runner` container networking: Redfish
stays on the management network, and the VM PXE NIC is attached to the
provisioning network interface inside the target container.
The Network diagram groups endpoints by subnet. It is not a traffic flow.

## Kubernetes Components

```mermaid
flowchart TB
  operator["Operator host"]

  subgraph mgmtCluster["kind management cluster"]
    capi["CAPI"]
    capm3["CAPM3"]
    bmo["Bare Metal Operator"]
    irso["Ironic Standalone Operator"]
    ironic["Ironic"]
    bmh["BareMetalHost resources"]
    cluster["CAPI Cluster resources"]

    irso --> ironic
    bmo --> bmh
    capi --> cluster
    capm3 --> cluster
    capm3 --> bmh
  end

  subgraph targetHosts["target VM hosts"]
    cpHost["flatcar-control-plane-1"]
    workerHost["flatcar-worker-1"]
  end

  subgraph workload["Flatcar workload cluster"]
    api["Kubernetes API<br/>172.29.0.100:6443"]
    cpNode["control-plane node"]
    workerNode["worker node"]
    flannel["Flannel CNI"]
  end

  operator --> mgmtCluster
  bmh --> cpHost
  bmh --> workerHost
  cluster --> cpNode
  cluster --> workerNode
  cpHost --> cpNode
  workerHost --> workerNode
  cpNode --> api
  flannel --> cpNode
  flannel --> workerNode
  operator -.->|workload kubeconfig| api
```

## Demo Values

| Purpose | Value |
| --- | --- |
| Management subnet | `172.28.0.0/24` |
| Control-plane Redfish endpoint | `172.28.0.11:8443` |
| Worker Redfish endpoint | `172.28.0.12:8443` |
| Provisioning subnet | `172.29.0.0/24` |
| Provisioning gateway | `172.29.0.1` |
| Ironic IP | `172.29.0.10` |
| DNS resolver used by installed nodes | `172.17.0.1` |
| Dynamic DHCP pool | `172.29.0.200` - `172.29.0.250` |
| Control-plane node IP and workload API endpoint | `172.29.0.100` |
| Worker node IP | `172.29.0.101` |
| Control-plane DHCP reservation | `02:9b:7d:00:00:01,172.29.0.100` |
| Worker DHCP reservation | `02:9b:7d:00:00:02,172.29.0.101` |
| Control-plane BMC address | `redfish+https://172.28.0.11:8443/redfish/v1/Systems/<control-plane-system-id>` |
| Worker BMC address | `redfish+https://172.28.0.12:8443/redfish/v1/Systems/<worker-system-id>` |
| Control-plane boot MAC | `02:9b:7d:00:00:01` |
| Worker boot MAC | `02:9b:7d:00:00:02` |
| Boot mode | `UEFI` |
| Target disk hint | `/dev/vda` |

The manifests in this repository use a readable address pattern inside the
provisioning subnet: Ironic is `.10`, the control-plane node and workload API
endpoint are `.100`, and the worker is `.101`.
The two target hosts use fixed DHCP reservations, not the dynamic DHCP pool.

On server hardware, replace those values with the BMC endpoint, provisioning
NIC MAC address, firmware mode, and install disk for each machine.

## Flow

The runbook follows this order:

1. Create a kind management cluster.
2. Start two Redfish/iPXE-capable target VMs.
3. Install CAPI, CAPM3, IrSO, and BMO.
4. Create Ironic for the provisioning network.
5. Register the two target hosts.
6. Create the Flatcar workload cluster.
7. Install Flannel.
8. Verify Kubernetes access with the workload kubeconfig.

## External Access

The demo uses pinned upstream artifacts:

| Actor | Artifact path |
| --- | --- |
| Operator host | upstream manifests and Flannel manifest |
| Management cluster | controller and Ironic container images |
| Ironic | Flatcar qcow2 image URL or site mirror |
| Installed Flatcar nodes | Kubernetes systemd-sysext URL or site mirror |
| Workload nodes | Kubernetes, CNI, and access-check workload images |

Closed environments need mirrors for each path.

## Flatcar

The demo uses the official Flatcar OpenStack qcow2 image directly:

```yaml
image:
  url: https://stable.release.flatcar-linux.net/amd64-usr/4593.2.3/flatcar_production_openstack_image.img
  checksum: b6b88e9634c6f44b696f0ed5dc6f136d
  checksumType: md5
  diskFormat: qcow2
```

The workload-cluster manifest installs the Flatcar Kubernetes systemd-sysext
before running kubeadm.

## Final State

The completed demo has:

- `flatcar-control-plane-1` Ready;
- `flatcar-worker-1` Ready;
- Flannel running on both nodes;
- workload kubeconfig access from the operator host.
