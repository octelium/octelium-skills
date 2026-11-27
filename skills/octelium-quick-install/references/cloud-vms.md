# Single-node cloud VMs

Provider docs and installer source checked: 27 November 2026. These steps apply to a dedicated
Linux VM running the quick installer, which installs K3s. EKS/AKS/GKE/DOKS worker nodes use the
octelium-kubernetes-install skill instead.

## Addresses and ports

The installer uses two addresses for different purposes:

| Setting | Purpose |
| --- | --- |
| `--public-ip <IPv4>` | Published Gateway address; written to `octelium.com/override-gw-ip` on the node |
| No `--nat` | Region/Ingress external IP is the public IPv4 |
| `--nat` | Region/Ingress external IP is the primary interface's IPv4; the public Gateway address stays public |

`--nat` does not create a port mapping, public IP or cloud firewall rule. Use it when the cloud
maps a public address to the VM's private interface address. Verify both the provider's address
assignment and the local route; an IP echo service alone can return a shared outbound NAT IP
that cannot receive connections to this VM.

```bash
ip -4 route get 1.1.1.1
ip -4 addr show
```

The first command's `src` is the primary address used by the installer. Compare it with the
public IP assigned to this specific VM in the provider API/console. A public IP differing from
`src` calls for `--nat`; a VM with no inbound public mapping needs one before a public install.
`--force-machine-ip` is for a deliberately private lab, not a fix for public cloud routing.

Prepare inbound rules at the cloud layer and the host:

| Traffic | Destination |
| --- | --- |
| TCP 443 | This VM's Octelium HTTPS Ingress |
| UDP 53820 | This VM's Gateway WireGuard listener |
| UDP 8443 | This VM's Gateway QUIC listener, only with `--quicv0` |
| TCP 80 | Only if the chosen HTTP exposure/certificate procedure needs it |

If ports are overridden with `OCTELIUM_WIREGUARD_PORT` or `OCTELIUM_QUIC_PORT`, use those values
in the rules and pass them explicitly through `sudo env`. The installer can configure supported
host firewalls, but cannot configure a cloud security group or NSG. Restrict SSH/Kubernetes API
access to the management path; Octelium clients do not need public TCP 6443.

## AWS EC2

1. Use an instance with a public IPv4 or associated Elastic IP and a public-subnet route to an
   Internet Gateway. EC2 maps that public IPv4 to the private address; it is not assigned to
   the Linux interface. Use `--nat --public-ip <INSTANCE_PUBLIC_IP>`.
   [EC2 address mapping](https://docs.aws.amazon.com/AWSEC2/latest/UserGuide/working-with-ip-addresses.html),
   [Internet Gateway routing](https://docs.aws.amazon.com/vpc/latest/userguide/VPC_Internet_Gateway.html).
2. Add the TCP/UDP rules above to the security groups attached to this instance's interfaces,
   checking subnet ACLs as well. Opening a separate ELB's security group does not expose the
   VM's Gateway. [Security group rules](https://docs.aws.amazon.com/vpc/latest/userguide/security-group-rules.html).
3. A private-subnet instance using a NAT Gateway's Elastic IP has outbound connectivity only.
   That address is not a valid direct Gateway endpoint. Use an actual instance public mapping
   and route, or establish a separate inbound design before installing.
   [NAT Gateway behavior](https://docs.aws.amazon.com/vpc/latest/userguide/vpc-nat-gateway.html).

For DNS stability, plan the instance address lifecycle before install rather than advertising
the current address of an outbound NAT service.

## Google Compute Engine

Assign an external IPv4 to the VM's NIC, preferably a reserved static address when it must
survive instance lifecycle changes. Google implements external IPv4 through one-to-one NAT;
use `--nat --public-ip <VM_EXTERNAL_IPV4>`.
[Public IPv4 mapping](https://docs.cloud.google.com/vpc/docs/ip-addresses),
[Static external addresses](https://docs.cloud.google.com/compute/docs/ip-addresses/configure-static-external-ip-address).

To read the address for the selected instance:

```bash
gcloud compute instances describe <INSTANCE> --project <PROJECT> --zone <ZONE> \
  --format='get(networkInterfaces[0].accessConfigs[0].natIP)'
```

This selects the first NIC/access configuration; inspect the full instance network configuration
when it has several interfaces. An empty result means this field has no external IPv4.
[Instance network properties](https://docs.cloud.google.com/compute/docs/instances/view-network-properties).

Create VPC ingress allow rules for TCP 443 and the required UDP ports, targeted at this VM by
the chosen network tag/service account, and check applicable firewall policies.
[VPC firewall rules](https://docs.cloud.google.com/firewall/docs/firewalls).
Cloud NAT alone does not accept unsolicited inbound traffic, so its address must not be used
for `--public-ip`. [Cloud NAT behavior](https://docs.cloud.google.com/nat/docs/troubleshooting).

## Azure VMs

Associate a public IP resource with the VM NIC's IP configuration. Azure translates incoming
traffic from that public IP to the private NIC address; use
`--nat --public-ip <NIC_PUBLIC_IPV4>`. Permit the required ports in both the subnet and NIC NSGs
when both are present, and inspect their effective rules.
[VM public IP association and NSGs](https://learn.microsoft.com/en-us/azure/virtual-network/ip-services/associate-public-ip-address-vm).

An Azure NAT Gateway provides outbound connectivity. It is not the public inbound mapping
needed for the installer/Gateway. A load balancer's frontend also does not by itself establish
per-VM UDP forwarding.
[Azure NAT Gateway](https://learn.microsoft.com/en-us/azure/nat-gateway/nat-overview).

## DigitalOcean Droplets, Hetzner and other VM/VPS providers

- A Droplet can have public and private addresses; public IPv4 is an explicit creation option.
  Check the actual assignment instead of choosing a VPC-only instance for the direct public
  plan. Add the required rules to any associated Cloud Firewall.
  [Droplet networking options](https://docs.digitalocean.com/products/droplets/how-to/create/),
  [Firewall rules](https://docs.digitalocean.com/products/networking/firewalls/how-to/configure-rules/).
- Hetzner Cloud servers require a Primary IP for public networking; choose an IPv4 for this
  installer path. An attached Hetzner Firewall blocks inbound traffic without allow rules, so
  add the HTTPS and Gateway UDP rules.
  [Primary IPs](https://docs.hetzner.com/cloud/servers/primary-ips/overview/),
  [Firewall behavior](https://docs.hetzner.com/cloud/firewalls/overview/).
- For these providers, Vultr, OVHcloud, Linode or another VPS, omit `--nat` only when the public
  address is actually the primary interface address used by the installer. An additional,
  floating or reserved IP is not interchangeable with the primary address: verify its inbound
  mapping and routing before passing it to `--public-ip`.

## Installation and durable storage

After the host, address, firewall and domain checks, a NATed VM's command is:

```bash
sudo env OCTELIUM_SKIP_MESSAGES=true bash install-cluster.sh \
  --domain <DOMAIN> --nat --public-ip <VM_PUBLIC_IPV4>
```

Fetch/inspect the script first as in SKILL.md. Add the chosen version/package options only
after checking its `--help`. With Cordium pre-builds or snapshots, plan `--cordium --longhorn`
and the additional disk/memory requirements; do not install a cloud's managed-Kubernetes CNI
on this K3s host. K3s already has a primary network and the installer configures Multus.

For PostgreSQL, the installer uses a local PV at `--db-dir` (default `/mnt/octelium/db`), not a
cloud CSI volume. If using an attached persistent disk, mount it persistently at the intended
path before running the installer, verify the mounted device with `findmnt`/`lsblk`, and include
that disk and the private installer state in backups. VM root-disk or instance snapshots do not
establish that an independently attached database disk was backed up.

Wait for the installer and Ingress, then set public DNS to the **public** VM address even though
`--nat` uses a private Region external IP locally. Finish TLS and first login with
[post-install.md](post-install.md). A successful public HTTPS request does not verify UDP:
also test an authenticated client tunnel from outside the VM's network.

Source: the [published installer](https://octelium.com/install-cluster.sh), version 2.3.
Check the downloaded installer's version and behavior before relying on those details.
