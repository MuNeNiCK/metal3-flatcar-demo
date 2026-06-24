# Manifests

These files are used by the runbook:

- `ironic.yaml` creates Ironic with IrSO for the provisioning network used by
  the demo target VMs.
- `baremetalhosts-flatcar.yaml` registers one control-plane host and one worker
  host as BMO inventory. The BMC address lines contain Redfish System ID
  placeholders; fill them with the values discovered in the runbook before
  applying the file. The MAC addresses, firmware mode, and disk hint match
  `compose.yaml`.
- `cluster-flatcar.yaml` creates the two-node CAPI/CAPM3 workload cluster and
  uses the official Flatcar OpenStack qcow2 image.

In the BareMetalHosts step, read the Redfish System URIs and replace the
Redfish System ID placeholders in `baremetalhosts-flatcar.yaml`. After the
BareMetalHosts are registered and inspected, replace the BMH UID placeholders in
`cluster-flatcar.yaml` with their Kubernetes object UIDs.

On server hardware, the Ironic DHCP reservations map to provisioning NIC MAC/IP
pairs. The BareMetalHost BMC address, credential, TLS policy, MAC address,
firmware mode, and root device hint map to the machine's BMC, PXE NIC,
firmware setting, and install disk.

`snippets/capm3-flatcar-image.yaml` is reference material only. The main runbook
uses `cluster-flatcar.yaml`.
