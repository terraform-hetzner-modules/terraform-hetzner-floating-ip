# `terraform-hetzner-floating-ip` Architecture

One call allocates Floating IPs by caller-supplied map key. Each separate assignment uses the same key
as its IP, so moving the assignment to another server leaves the IP's Terraform address intact.

## Coverage

This section describes what the module owns, and the [generated schema report](SCHEMA.md) lists the provider fields.

### Managed resources

| Resource                        | Where | Purpose                                                               |
| ------------------------------- | ----- | --------------------------------------------------------------------- |
| `hcloud_floating_ip`            | Root  | Allocate an IPv4 or IPv6 address, optionally assigned at creation.    |
| `hcloud_floating_ip_assignment` | Root  | Attach an allocated IP to a server independently of the IP lifecycle. |

### Left out

- Guest networking belongs to the server administrator. A Hetzner assignment changes routing but cannot configure the operating system.

## Assignment ownership

An IP can have either an inline server ID or one separate assignment. Never give a second resource control
of the same association. Set `home_location` for any IP created without an inline assignment, including unassigned reserves.
An inline assignment lets Hetzner infer the location. Changing the IP type or home location replaces the IP.
