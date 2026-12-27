# Upgrading `terraform-hetzner-floating-ip`

This module requires Terraform or OpenTofu `>= 1.7` and `hetznercloud/hcloud ~> 1.70`.

## Before you upgrade

1. Back up the state of the root configuration that calls the module.
2. Commit its `.terraform.lock.hcl`. A child module's lock file does not constrain the root.
3. Change the module version in the root configuration.
4. Run `terraform init -upgrade` or `tofu init -upgrade`.
5. Run `terraform plan` or `tofu plan`. Review the plan and the lock file changes before applying anything.

Check property names against the [documented inputs](../README.md#inputs). Terraform can silently discard
unknown properties when converting a value to an object.

Keep each IP under the same key in `ips` and `assignments`. Check the [assignment owner](../README.md#assignments)
before changing the server association.

No release has required a migration so far. The upgrade and import steps have not been tested in a live Hetzner project.

## Taking over existing resources

To switch from an inline assignment to a separate one, keep the same IP key and server ID.
The IP and its assignment are distinct resources. A `moved` block cannot turn one into the other.

1. Record the Floating IP ID, home location and server ID. Remove the inline `server_id` from the IP.
2. Supply its existing `home_location` and add the same key and server ID to `assignments`.
3. Import the assignment into `module.<name>.hcloud_floating_ip_assignment.current["<key>"]`
   using the Floating IP ID.
4. Check the plan for both resources. Stop if Terraform proposes to replace the IP or interrupt the assignment.
