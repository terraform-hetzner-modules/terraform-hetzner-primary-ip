# `terraform-hetzner-primary-ip` Architecture

One call manages a set of IPv4 and IPv6 Primary IPs. Each key in `ips` identifies a Terraform resource.
Changing the display name keeps its address stable. Changing the IP family or location replaces the IP.

## Coverage

This section describes what the module owns, and the [generated schema report](SCHEMA.md) lists the provider fields.

### Managed resources

| Resource            | Where | Purpose                                                                |
| ------------------- | ----- | ---------------------------------------------------------------------- |
| `hcloud_primary_ip` | Root  | Allocate a Primary IP in a location or assign it directly to a server. |

### Left out

- The provider rejects the obsolete `datacenter` setting. Use a location or an existing server to determine placement.

## Assignment ownership

When the module allocates an IP by location, a server can claim it through its public network configuration.
When the IP specifies an assignee, the IP resource owns the association. Using both paths gives the same
association two owners.
