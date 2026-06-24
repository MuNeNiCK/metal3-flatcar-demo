# Runbook

This runbook creates a two-node Flatcar workload cluster with Metal3, Ironic
Standalone Operator, Bare Metal Operator, Cluster API, and CAPM3.

The demo target hosts are two `docker-vm-runner` VMs. They are used as the
bare-metal hosts that Metal3 provisions:

- `flatcar-control-plane-1`
- `flatcar-worker-1`

The validated stack is:

| Component | Version |
| --- | --- |
| Flatcar Container Linux | `4593.2.3` |
| Kubernetes | `v1.35.0` |
| Cluster API | `v1.13.2` |
| CAPM3 | `v1.13.0` |
| Ironic Standalone Operator | `v0.9.0` |
| Bare Metal Operator | `v0.13.0` |
| Flannel | `v0.28.5` |

```bash
git clone <repository-url> metal3-flatcar-demo
cd metal3-flatcar-demo
```

Run the remaining commands from the repository root.

## 0. Prerequisites and Names

This demo assumes a Linux host with rootful Docker. The target VM containers use
KVM, TAP devices, and `NET_ADMIN`.

Install these tools before starting:

- `git`
- `kubectl`
- `clusterctl`
- `curl`
- `jq`
- Docker
- Docker Compose
- `kind`

The host that starts the target VMs needs KVM and TAP networking:

```bash
ls -l /dev/kvm /dev/net/tun /dev/vhost-net
```

Output example:

```text
crw-rw-rw- 1 root kvm  10, 232 Jun 23 12:11 /dev/kvm
crw-rw-rw- 1 root root 10, 200 Jun  6 18:29 /dev/net/tun
crw-rw-rw- 1 root kvm  10, 238 Jun  6 18:29 /dev/vhost-net
```

The operator host, management cluster, Ironic, installed Flatcar nodes, and
workload nodes need outbound access to the upstream URLs used in this runbook,
or equivalent local mirrors.

Set the names used by the runbook:

```bash
export MANAGEMENT_CLUSTER_NAME=metal3-flatcar
export WORKLOAD_CLUSTER_NAME=flatcar-demo
export KUBE_CONTEXT=kind-${MANAGEMENT_CLUSTER_NAME}
export WORKLOAD_KUBECONFIG="${WORKLOAD_CLUSTER_NAME}.kubeconfig"
export REDFISH_PASSWORD=redfishpass
```

`MANAGEMENT_CLUSTER_NAME` is the kind cluster that runs the controllers.
`WORKLOAD_CLUSTER_NAME` is the CAPI cluster that Metal3 provisions on Flatcar.
`REDFISH_PASSWORD` must match the two BMC Secrets in
`manifests/baremetalhosts-flatcar.yaml`.
The demo manifests expect these values.

## 1. Management Cluster

Create the Docker networks used by the demo:

```bash
docker network create --subnet 172.28.0.0/24 m3flatcar-management
docker network create --subnet 172.29.0.0/24 m3flatcar-provisioning
```

Check the management network:

```bash
docker network inspect m3flatcar-management \
  --format '{{range .IPAM.Config}}{{println .Subnet .Gateway}}{{end}}'
```

Output example:

```text
172.28.0.0/24 172.28.0.1
```

Check the provisioning network:

```bash
docker network inspect m3flatcar-provisioning \
  --format '{{range .IPAM.Config}}{{println .Subnet .Gateway}}{{end}}'
```

Output example:

```text
172.29.0.0/24 172.29.0.1
```

Create the kind management cluster on the management network:

```bash
KIND_EXPERIMENTAL_DOCKER_NETWORK=m3flatcar-management \
  kind create cluster --name "$MANAGEMENT_CLUSTER_NAME" \
  --image kindest/node:v1.35.0
```

Connect the kind node to the provisioning network:

```bash
docker network connect m3flatcar-provisioning \
  "${MANAGEMENT_CLUSTER_NAME}-control-plane"
```

Check the kind container addresses:

```bash
docker exec "${MANAGEMENT_CLUSTER_NAME}-control-plane" \
  ip -br -4 addr show
```

Output example:

```text
lo               UNKNOWN        127.0.0.1/8 
eth0@if1383      UP             172.28.0.2/24 
eth1@if1384      UP             172.29.0.2/24
```

In this demo, `eth1` in the kind node is the provisioning-network interface.
`manifests/ironic.yaml` uses that interface for Ironic.

Check the management cluster node:

```bash
kubectl --context "$KUBE_CONTEXT" get nodes -o wide
```

Output example:

```text
NAME                           STATUS   ROLES           AGE   VERSION   INTERNAL-IP   EXTERNAL-IP   OS-IMAGE                         KERNEL-VERSION   CONTAINER-RUNTIME
metal3-flatcar-control-plane   Ready    control-plane   36s   v1.35.0   172.28.0.2    <none>        Debian GNU/Linux 12 (bookworm)   7.0.9-arch2-1    containerd://2.2.0
```

## 2. Target VMs

The demo uses two Docker networks:

| Network | CIDR | Used for |
| --- | --- | --- |
| `m3flatcar-management` | `172.28.0.0/24` | kind, controllers, Redfish endpoints |
| `m3flatcar-provisioning` | `172.29.0.0/24` | Ironic DHCP/PXE/deploy traffic and workload nodes |

`compose.yaml` starts each target VM container on both networks. With this
Compose file, the target VM container sees the management network as `eth0` and
the provisioning network as `eth1`. Redfish is served on the management IP.
`docker-vm-runner` uses `NETWORK_MODE=container` and
`NETWORK_CONTAINER_INTERFACE=eth1` to connect the VM PXE NIC to the
provisioning network.

Start the two target VMs:

```bash
docker compose up -d m3flatcar-node1 m3flatcar-node2
```

After the VMs start, check the target VM containers:

```bash
docker ps --filter name=m3flatcar \
  --format 'table {{.Names}}\t{{.Networks}}\t{{.Status}}'
```

Output example:

```text
NAMES             NETWORKS                                      STATUS
m3flatcar-node1   m3flatcar-management,m3flatcar-provisioning   Up 44 minutes (healthy)
m3flatcar-node2   m3flatcar-management,m3flatcar-provisioning   Up 44 minutes (healthy)
```

Continue after both rows include `(healthy)`.

## 3. Management Components

Install the CAPI providers:

```bash
EXP_KUBEADM_BOOTSTRAP_FORMAT_IGNITION=true clusterctl init \
  --kubeconfig-context "$KUBE_CONTEXT" \
  --core cluster-api:v1.13.2 \
  --bootstrap kubeadm:v1.13.2 \
  --control-plane kubeadm:v1.13.2
```

Check the CAPI core pod:

```bash
kubectl --context "$KUBE_CONTEXT" -n capi-system get pods
```

Output example:

```text
NAME                                      READY   STATUS    RESTARTS      AGE
capi-controller-manager-9577f8854-px65q   1/1     Running   1 (18m ago)   42m
```

Check the CAPI bootstrap pod:

```bash
kubectl --context "$KUBE_CONTEXT" -n capi-kubeadm-bootstrap-system get pods
```

Output example:

```text
NAME                                                         READY   STATUS    RESTARTS      AGE
capi-kubeadm-bootstrap-controller-manager-58c6c458b6-lf7q8   1/1     Running   1 (18m ago)   42m
```

Check the CAPI control-plane pod:

```bash
kubectl --context "$KUBE_CONTEXT" -n capi-kubeadm-control-plane-system get pods
```

Output example:

```text
NAME                                                             READY   STATUS    RESTARTS      AGE
capi-kubeadm-control-plane-controller-manager-74c958f4b5-sz5wq   1/1     Running   0             42m
```

Install CAPM3:

```bash
clusterctl init \
  --kubeconfig-context "$KUBE_CONTEXT" \
  --infrastructure metal3:v1.13.0
```

Check the CAPM3 pod:

```bash
kubectl --context "$KUBE_CONTEXT" -n capm3-system get pods
```

Output example:

```text
NAME                                        READY   STATUS    RESTARTS      AGE
capm3-controller-manager-5cc76c87f5-jf764   1/1     Running   0             41m
```

Install Ironic Standalone Operator:

```bash
kubectl --context "$KUBE_CONTEXT" apply -f \
  https://github.com/metal3-io/ironic-standalone-operator/releases/download/v0.9.0/install.yaml
```

Check the IrSO pod:

```bash
kubectl --context "$KUBE_CONTEXT" -n ironic-standalone-operator-system get pods
```

Output example:

```text
NAME                                                             READY   STATUS    RESTARTS   AGE
ironic-standalone-operator-controller-manager-66b467d4f6-q96g8   1/1     Running   1 (18m ago)   41m
```

Install BMO with IrSO integration:

```bash
kubectl --context "$KUBE_CONTEXT" create namespace baremetal-operator-system
kubectl --context "$KUBE_CONTEXT" apply -k \
  "github.com/metal3-io/baremetal-operator/config/use-irso?ref=v0.13.0"
```

Check the BMO pod:

```bash
kubectl --context "$KUBE_CONTEXT" -n baremetal-operator-system \
  get pods -l control-plane=controller-manager
```

Output example:

```text
NAME                                                     READY   STATUS    RESTARTS      AGE
baremetal-operator-controller-manager-7cccfd4c75-zk6zq   1/1     Running   1 (18m ago)   41m
```

## 4. Ironic

`manifests/ironic.yaml` configures Ironic for this demo. These are the
provisioning-network values:

| Field | Demo value |
| --- | --- |
| Provisioning CIDR | `172.29.0.0/24` |
| Dynamic DHCP pool | `172.29.0.200` - `172.29.0.250` |
| Gateway | `172.29.0.1` |
| DNS resolver for installed nodes | `172.17.0.1` |
| Ironic IP | `172.29.0.10` |
| Control-plane DHCP reservation | `02:9b:7d:00:00:01,172.29.0.100` |
| Worker DHCP reservation | `02:9b:7d:00:00:02,172.29.0.101` |

The demo reserves memorable addresses inside the provisioning subnet: Ironic
uses `.10`, the control-plane node and workload API endpoint use `.100`, and
the worker uses `.101`.
The two target hosts use the fixed DHCP reservations above, not the dynamic
pool.
`172.17.0.1` is the DNS resolver used by the validation host for installed
Flatcar nodes while they download Kubernetes systemd-sysext files. Use a DNS
resolver that the installed Flatcar nodes can reach and that can resolve
`extensions.flatcar.org`.

For server hardware, use the same fields for the provisioning subnet, gateway,
DNS resolver, Ironic address, and optional MAC/IP reservations on that network.

Create Ironic:

```bash
kubectl --context "$KUBE_CONTEXT" apply -f manifests/ironic.yaml
```

Check Ironic:

```bash
kubectl --context "$KUBE_CONTEXT" -n baremetal-operator-system get ironic,pods,svc
```

Output example:

```text
NAME                             INSTALLED VERSION   READY
ironic.ironic.metal3.io/ironic   35.0                True

NAME                                                         READY   STATUS    RESTARTS      AGE
pod/baremetal-operator-controller-manager-7cccfd4c75-zk6zq   1/1     Running   1 (18m ago)   41m
pod/ironic-service-7f645c98c4-tc2qh                          5/5     Running   0             40m

NAME                                                            TYPE        CLUSTER-IP      EXTERNAL-IP   PORT(S)    AGE
service/baremetal-operator-controller-manager-metrics-service   ClusterIP   10.96.20.195    <none>        8443/TCP   41m
service/baremetal-operator-webhook-service                      ClusterIP   10.96.137.233   <none>        443/TCP    41m
service/ironic                                                  ClusterIP   10.96.36.120    <none>        80/TCP     40m
```

Continue after the Ironic row shows `READY` `True` and the Ironic service pod
shows `5/5` `Running`.

Check the Ironic API:

```bash
curl -sS http://172.29.0.10:6385/v1 | jq -r '{id, status, version}'
```

Output example:

```json
{
  "id": "v1",
  "status": null,
  "version": {
    "id": "v1",
    "links": [
      {
        "href": "http://172.29.0.10:6385/v1/",
        "rel": "self"
      }
    ],
    "status": "CURRENT",
    "min_version": "1.1",
    "version": "1.111"
  }
}
```

## 5. BareMetalHosts

Read each Redfish System URI through the target VM container management IP. In
this demo, sushy-tools exposes the libvirt domain UUID as the Redfish System ID.
Use the final path segment from the URI in the BareMetalHost BMC address.

Read the control-plane Redfish System URI from the operator host:

```bash
curl -ksS -u "admin:${REDFISH_PASSWORD}" \
  https://172.28.0.11:8443/redfish/v1/Systems |
  jq -r '.Members[0]["@odata.id"]'
```

Output example:

```text
/redfish/v1/Systems/b238cf53-eb2a-4fc7-8d24-19a3349557a5
```

Record the final path segment, `b238cf53-eb2a-4fc7-8d24-19a3349557a5`, as the
control-plane Redfish System ID in this example.

Read the worker Redfish System URI from the operator host:

```bash
curl -ksS -u "admin:${REDFISH_PASSWORD}" \
  https://172.28.0.12:8443/redfish/v1/Systems |
  jq -r '.Members[0]["@odata.id"]'
```

Output example:

```text
/redfish/v1/Systems/a2f210f8-298f-4dcd-b786-297b7c7a782a
```

Record the final path segment, `a2f210f8-298f-4dcd-b786-297b7c7a782a`, as the
worker Redfish System ID in this example.

Edit `manifests/baremetalhosts-flatcar.yaml`.

Replace the Redfish System ID placeholders in the BMC addresses:

- `CHANGE_ME_CONTROL_PLANE_SYSTEM_ID`: final path segment from the
  control-plane command output;
- `CHANGE_ME_WORKER_SYSTEM_ID`: final path segment from the worker command
  output.

Build each BMC address from the target VM Redfish endpoint that the `curl`
command queried and the Redfish System path returned by that endpoint.
`172.28.0.11:8443` is the control-plane target VM Redfish endpoint, and
`172.28.0.12:8443` is the worker target VM Redfish endpoint:

```yaml
address: redfish+https://172.28.0.11:8443/redfish/v1/Systems/<control-plane-system-id>
address: redfish+https://172.28.0.12:8443/redfish/v1/Systems/<worker-system-id>
```

The host and port in each BareMetalHost `address` must match the target VM
Redfish endpoint used to read that host's System URI.

The manifest already matches the two target VMs:

| Host | MAC | Boot mode | Disk hint | Label |
| --- | --- | --- | --- | --- |
| `flatcar-control-plane-1` | `02:9b:7d:00:00:01` | `UEFI` | `/dev/vda` | `metal3-flatcar-demo/host-role=control-plane` |
| `flatcar-worker-1` | `02:9b:7d:00:00:02` | `UEFI` | `/dev/vda` | `metal3-flatcar-demo/host-role=worker` |

For server hardware, these values come from the BMC endpoint, BMC credential,
PXE NIC MAC address, firmware mode, and install disk you intend to overwrite.

Apply the inventory:

```bash
kubectl --context "$KUBE_CONTEXT" apply -f manifests/baremetalhosts-flatcar.yaml
```

Check the BareMetalHosts:

```bash
kubectl --context "$KUBE_CONTEXT" get bmh -n default -o wide
```

Output example after registration and inspection:

```text
NAME                      STATUS   STATE       CONSUMER   BMC                                                                                       ONLINE   ERROR   AGE
flatcar-control-plane-1   OK       available              redfish+https://172.28.0.11:8443/redfish/v1/Systems/b238cf53-eb2a-4fc7-8d24-19a3349557a5   true             13m
flatcar-worker-1          OK       available              redfish+https://172.28.0.12:8443/redfish/v1/Systems/a2f210f8-298f-4dcd-b786-297b7c7a782a   true             13m
```

Continue after both rows show `STATE` `available`.

## 6. Workload Cluster

This demo uses the official Flatcar OpenStack qcow2 image directly:

```yaml
image:
  url: https://stable.release.flatcar-linux.net/amd64-usr/4593.2.3/flatcar_production_openstack_image.img
  checksum: b6b88e9634c6f44b696f0ed5dc6f136d
  checksumType: md5
  diskFormat: qcow2
```

`manifests/ironic.yaml` reserves `172.29.0.100` for
`flatcar-control-plane-1`, so `manifests/cluster-flatcar.yaml` uses
`172.29.0.100:6443` as the workload API endpoint.

Display the `.metadata.uid` values of the BareMetalHost resources:

```bash
kubectl --context "$KUBE_CONTEXT" get bmh -n default \
  flatcar-control-plane-1 flatcar-worker-1 \
  -o custom-columns=NAME:.metadata.name,UID:.metadata.uid
```

Output example:

```text
NAME                      UID
flatcar-control-plane-1   841cacc1-251c-48d8-9c8c-01f29ae77c69
flatcar-worker-1          4d810306-76cb-4f31-a29a-f7fcc519d2be
```

Edit `manifests/cluster-flatcar.yaml` and replace the placeholders used in the
kubelet `metal3.io/uuid` labels with the `UID` column values:

- `CHANGE_ME_CONTROL_PLANE_BMH_UID`: UID of `flatcar-control-plane-1`;
- `CHANGE_ME_WORKER_BMH_UID`: UID of `flatcar-worker-1`.

The workload kubeconfig uses the API endpoint from
`Metal3Cluster.spec.controlPlaneEndpoint`. In this demo that endpoint is
`172.29.0.100:6443`, because `manifests/ironic.yaml` reserves `172.29.0.100` for
the control-plane host. After the control-plane node boots, the operator host
must be able to reach that address.

Apply the workload cluster:

```bash
kubectl --context "$KUBE_CONTEXT" apply -f manifests/cluster-flatcar.yaml
```

Provisioning takes several minutes. Check the management cluster state while the
hosts are being provisioned:

```bash
kubectl --context "$KUBE_CONTEXT" -n default get machine \
  -l cluster.x-k8s.io/control-plane \
  -o custom-columns=NAME:.metadata.name,NODE:.status.nodeRef.name,PHASE:.status.phase
```

Output example:

```text
NAME                 NODE                      PHASE
flatcar-demo-trb4c   flatcar-control-plane-1   Running
```

```bash
kubectl --context "$KUBE_CONTEXT" -n default get bmh flatcar-control-plane-1 \
  -o custom-columns=NAME:.metadata.name,STATE:.status.provisioning.state,CONSUMER:.spec.consumerRef.name
```

Output example:

```text
NAME                      STATE         CONSUMER
flatcar-control-plane-1   provisioned   flatcar-demo-trb4c
```

Continue after the control-plane Machine has `NODE` `flatcar-control-plane-1`
and the `flatcar-control-plane-1` BareMetalHost has `STATE` `provisioned`.
The worker host can still be provisioning at this point.

## 7. Kubeconfig and CNI

Get the workload kubeconfig:

```bash
clusterctl get kubeconfig "$WORKLOAD_CLUSTER_NAME" \
  --kubeconfig-context "$KUBE_CONTEXT" > "$WORKLOAD_KUBECONFIG"
```

Check the workload node before CNI:

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" get nodes -o wide
```

Output example:

```text
NAME                      STATUS     ROLES           AGE   VERSION   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                                             KERNEL-VERSION    CONTAINER-RUNTIME
flatcar-control-plane-1   NotReady   control-plane   35s   v1.35.0   172.29.0.100   <none>        Flatcar Container Linux by Kinvolk 4593.2.3 (Oklo)   6.12.93-flatcar   containerd://2.1.5
```

Install Flannel:

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" apply -f \
  https://github.com/flannel-io/flannel/releases/download/v0.28.5/kube-flannel.yml
```

Output example:

```text
namespace/kube-flannel created
serviceaccount/flannel created
clusterrole.rbac.authorization.k8s.io/flannel created
clusterrolebinding.rbac.authorization.k8s.io/flannel created
configmap/kube-flannel-cfg created
daemonset.apps/kube-flannel-ds created
```

Check the workload nodes:

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" get nodes -o wide
```

Repeat this check until both `flatcar-control-plane-1` and
`flatcar-worker-1` show `Ready`.

Output example:

```text
NAME                      STATUS   ROLES           AGE   VERSION   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                                             KERNEL-VERSION    CONTAINER-RUNTIME
flatcar-control-plane-1   Ready    control-plane   11m    v1.35.0   172.29.0.100   <none>        Flatcar Container Linux by Kinvolk 4593.2.3 (Oklo)   6.12.93-flatcar   containerd://2.1.5
flatcar-worker-1          Ready    <none>          104s   v1.35.0   172.29.0.101   <none>        Flatcar Container Linux by Kinvolk 4593.2.3 (Oklo)   6.12.93-flatcar   containerd://2.1.5
```

Check the Flannel pods:

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" -n kube-flannel get pods -o wide
```

Output example:

```text
NAME                    READY   STATUS    RESTARTS   AGE   IP             NODE                      NOMINATED NODE   READINESS GATES
kube-flannel-ds-s2sc4   1/1     Running   0          11m    172.29.0.100   flatcar-control-plane-1   <none>           <none>
kube-flannel-ds-sw7m6   1/1     Running   0          104s   172.29.0.101   flatcar-worker-1          <none>           <none>
```

Check the Kubernetes system pods:

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" -n kube-system get pods -o wide
```

Output example:

```text
NAME                                              READY   STATUS    RESTARTS   AGE   IP             NODE                      NOMINATED NODE   READINESS GATES
coredns-7d764666f9-4jvnb                          1/1     Running   0          11m    10.244.0.3     flatcar-control-plane-1   <none>           <none>
coredns-7d764666f9-x67lc                          1/1     Running   0          11m    10.244.0.2     flatcar-control-plane-1   <none>           <none>
etcd-flatcar-control-plane-1                      1/1     Running   0          11m    172.29.0.100   flatcar-control-plane-1   <none>           <none>
kube-apiserver-flatcar-control-plane-1            1/1     Running   0          11m    172.29.0.100   flatcar-control-plane-1   <none>           <none>
kube-controller-manager-flatcar-control-plane-1   1/1     Running   0          11m    172.29.0.100   flatcar-control-plane-1   <none>           <none>
kube-proxy-6bv6s                                  1/1     Running   0          11m    172.29.0.100   flatcar-control-plane-1   <none>           <none>
kube-proxy-bxvkf                                  1/1     Running   0          104s   172.29.0.101   flatcar-worker-1          <none>           <none>
kube-scheduler-flatcar-control-plane-1            1/1     Running   0          11m    172.29.0.100   flatcar-control-plane-1   <none>           <none>
```

Check Metal3 and CAPI state from the management cluster:

```bash
kubectl --context "$KUBE_CONTEXT" -n default get cluster,kcp,machinedeployment,machine,bmh,m3m -o wide
```

Output example:

```text
NAME                                    CLUSTERCLASS   AVAILABLE   CP DESIRED   CP CURRENT   CP READY   CP AVAILABLE   CP UP-TO-DATE   W DESIRED   W CURRENT   W READY   W AVAILABLE   W UP-TO-DATE   PAUSED   PHASE         AGE   VERSION
cluster.cluster.x-k8s.io/flatcar-demo                  True        1            1            1          1              1               1           1           1         1             1              False    Provisioned   24m   

NAME                                                             CLUSTER        AVAILABLE   DESIRED   CURRENT   READY   AVAILABLE   UP-TO-DATE   PAUSED   INITIALIZED   AGE   VERSION
kubeadmcontrolplane.controlplane.cluster.x-k8s.io/flatcar-demo   flatcar-demo   True        1         1         1       1           1            False    true          24m   v1.35.0

NAME                                              CLUSTER        AVAILABLE   DESIRED   CURRENT   READY   AVAILABLE   UP-TO-DATE   PAUSED   PHASE     AGE   VERSION
machinedeployment.cluster.x-k8s.io/flatcar-demo   flatcar-demo   True        1         1         1       1           1            False    Running   24m   v1.35.0

NAME                                                CLUSTER        NODE NAME                 PROVIDER ID                                                   FAILURE DOMAIN   READY   AVAILABLE   UP-TO-DATE   INTERNAL-IP    EXTERNAL-IP   OS-IMAGE                                             PAUSED   PHASE     AGE   VERSION
machine.cluster.x-k8s.io/flatcar-demo-fzssd-bv72s   flatcar-demo   flatcar-worker-1          metal3://default/flatcar-worker-1/flatcar-demo-fzssd-bv72s                     True    True        True         172.29.0.101                 Flatcar Container Linux by Kinvolk 4593.2.3 (Oklo)   False    Running   24m   v1.35.0
machine.cluster.x-k8s.io/flatcar-demo-trb4c         flatcar-demo   flatcar-control-plane-1   metal3://default/flatcar-control-plane-1/flatcar-demo-trb4c                    True    True        True         172.29.0.100                 Flatcar Container Linux by Kinvolk 4593.2.3 (Oklo)   False    Running   24m   v1.35.0

NAME                                              STATUS   STATE         CONSUMER                   BMC                                                                                       ONLINE   ERROR   AGE
baremetalhost.metal3.io/flatcar-control-plane-1   OK       provisioned   flatcar-demo-trb4c         redfish+https://172.28.0.11:8443/redfish/v1/Systems/b238cf53-eb2a-4fc7-8d24-19a3349557a5   true             31m
baremetalhost.metal3.io/flatcar-worker-1          OK       provisioned   flatcar-demo-fzssd-bv72s   redfish+https://172.28.0.12:8443/redfish/v1/Systems/a2f210f8-298f-4dcd-b786-297b7c7a782a   true             31m

NAME                                                                     AGE   PROVIDERID                                                    PROVISIONED   CLUSTER
metal3machine.infrastructure.cluster.x-k8s.io/flatcar-demo-fzssd-bv72s   24m   metal3://default/flatcar-worker-1/flatcar-demo-fzssd-bv72s    true          flatcar-demo
metal3machine.infrastructure.cluster.x-k8s.io/flatcar-demo-trb4c         24m   metal3://default/flatcar-control-plane-1/flatcar-demo-trb4c   true          flatcar-demo
```

## 8. Workload Access Check

Use the workload kubeconfig to create test resources:

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" create namespace access-check
```

Output example:

```text
namespace/access-check created
```

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" -n access-check \
  create configmap api-write --from-literal=ok=container-mode-e2e
```

Output example:

```text
configmap/api-write created
```

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" -n access-check \
  run pause-on-worker --image=registry.k8s.io/pause:3.10 --restart=Never \
  --overrides='{"spec":{"nodeSelector":{"kubernetes.io/hostname":"flatcar-worker-1"}}}'
```

Output example:

```text
pod/pause-on-worker created
```

Check the created resources:

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" -n access-check \
  get all,configmap -o wide
```

Output example:

```text
NAME                  READY   STATUS    RESTARTS   AGE   IP           NODE               NOMINATED NODE   READINESS GATES
pod/pause-on-worker   1/1     Running   0          30s   10.244.1.2   flatcar-worker-1   <none>           <none>

NAME                         DATA   AGE
configmap/api-write          1      30s
configmap/kube-root-ca.crt   1      51s
```

This proves the kubeconfig can operate the created workload cluster and that a
test pod can run on the worker node.

## Cleanup

Delete the access-check namespace:

```bash
kubectl --kubeconfig "$WORKLOAD_KUBECONFIG" delete namespace access-check
```

Output example:

```text
namespace "access-check" deleted
```

Delete the workload cluster:

```bash
kubectl --context "$KUBE_CONTEXT" delete -f manifests/cluster-flatcar.yaml --ignore-not-found
```

Cluster deletion and Metal3 deprovisioning are asynchronous. Repeat the next
two checks until the workload Machines are gone and the BareMetalHosts are no
longer consumed:

```bash
kubectl --context "$KUBE_CONTEXT" -n default get machine
```

Output example:

```text
No resources found in default namespace.
```

```bash
kubectl --context "$KUBE_CONTEXT" -n default get bmh \
  -o custom-columns=NAME:.metadata.name,STATE:.status.provisioning.state,CONSUMER:.spec.consumerRef.name
```

Output example:

```text
NAME                      STATE       CONSUMER
flatcar-control-plane-1   available   <none>
flatcar-worker-1          available   <none>
```

Delete the BareMetalHost inventory and Ironic:

```bash
kubectl --context "$KUBE_CONTEXT" delete -f manifests/baremetalhosts-flatcar.yaml --ignore-not-found
kubectl --context "$KUBE_CONTEXT" delete -f manifests/ironic.yaml --ignore-not-found
```

Remove the management components and kind cluster:

```bash
kubectl --context "$KUBE_CONTEXT" delete -k \
  "github.com/metal3-io/baremetal-operator/config/use-irso?ref=v0.13.0" \
  --ignore-not-found

kubectl --context "$KUBE_CONTEXT" delete -f \
  https://github.com/metal3-io/ironic-standalone-operator/releases/download/v0.9.0/install.yaml \
  --ignore-not-found

kind delete cluster --name "$MANAGEMENT_CLUSTER_NAME"
```

Remove the target VM containers, data volumes, and demo Docker networks:

```bash
docker compose down -v
docker network rm m3flatcar-provisioning m3flatcar-management
```
