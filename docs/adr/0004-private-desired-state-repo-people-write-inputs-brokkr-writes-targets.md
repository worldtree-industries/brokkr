---
status: accepted
---

# The Desired State lives in a private `desired-state` repo: people write its inputs, brokkr writes its output

Every Environment's Desired State lives in a new **private** repo, `worldtree-industries/desired-state`, which has three top-level directories:

- **`config/`**: brokkr's inputs (Org Defaults, Load Balancer names, and each Environment's one Target).
- **`agents/<env>/`**: the Agent's own install, as plain YAML applied by hand.
- **`targets/<env>/`**: the rendered output.

People change `config/` and `agents/` only through PRs, with devops as CODEOWNERS. Only the Control Plane's GitHub App writes `targets/`, committing straight to `main` with one commit per Deploy, Rollback, cancel or removal. CI refuses anything else. Decided in [Map: brokkr v1 → Where an Environment's desired state lives](https://github.com/worldtree-industries/brokkr/issues/7).

## Considered Options

- **A directory in `talos-k8s-bootstrap`.** Rejected: it's a personal repo of hand-managed infrastructure written by people, and the direction is for it to become obsolete.
- **The brokkr repo.** Rejected: it's public code with a different lifecycle, and a Deploy shouldn't be a commit next to the code that made it.
- **A public repo,** like the rest of the org. Rejected: it holds no secret values, but it lays out the cluster's internals (namespaces, internal hostnames, secret item names, issuers, image digests).
- **Inputs and output in separate repos.** Rejected: keeping `config/` beside `targets/` means a Deploy commit's parent pins exactly the Org Defaults it used, and one clone rebuilds an Environment.

## Consequences

- DR is `kubectl apply -R` of `agents/<env>` and then `targets/<env>`, once the infrastructure is back. Rendered files are named so that lexical order applies cleanly.
- The Control Plane's App must bypass branch protection on `main`, so the CI check on which paths each writer may touch is what enforces the boundary.
- Agents need a read-only deploy key for a private repo, delivered like any other secret.
