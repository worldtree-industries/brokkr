---
status: accepted
---

# Everyday cluster access goes through authentik; Omni is for cluster management

People use `kubectl` against `togekiss` through an authentik issuer added to the API server's `AuthenticationConfiguration` (groups prefixed `oidc:`). Kubernetes RBAC decides what they can do: `togekiss-view` reads everything except Secrets, exec, port-forward and ServiceAccount tokens; `togekiss-devops` also administers the listed infrastructure namespaces. No `oidc:` subject ever has write access in a Project namespace, to anything cluster-scoped, or to RBAC, so only the Agent changes Deployables.

Omni logins (role `Admin`, which means `system:masters`) are for devops and admins only, and only for upgrades, DR, cluster-scoped and RBAC changes, and break-glass. Omni's login never depends on authentik, because authentik runs inside the cluster it would be needed to repair. A direct client-certificate kubeconfig is the last resort when Omni is down. Decided in [Map: brokkr v1 → How human access to togekiss is limited so only the Agent changes Deployables](https://github.com/worldtree-industries/brokkr/issues/17).

## Considered Options

- **Omni for everyone**, with developers on Omni `Reader` plus an Omni ACL group bound by RBAC. Rejected: developers shouldn't have cluster-management logins at all, and Omni should stay reserved for rare, deliberate work.
- **A `ValidatingAdmissionPolicy` that only lets the Agent change objects labelled `managed-by: brokkr`**, so even `system:masters` is kept off Deployables. Rejected in favour of plain RBAC: once developers have no Omni logins, only admins hold `system:masters`, and they are the break-glass people. A hand edit by an admin is reverted by the Agent's drift loop.
- **No `kubectl` for developers.** Rejected: read-only access is useful day to day, even though nothing in a developer's normal flow needs it.

## Consequences

- Repairs inside a Project namespace (including its database and buckets) need an Omni session or break-glass, until a just-in-time access system exists (out of scope for v1).
- If authentik is down, everyday `kubectl` is down too. That's what the Omni and direct-kubeconfig paths are for.
- Adding the authentik issuer must keep whatever Omni already put in `authentication-config.yaml`.
