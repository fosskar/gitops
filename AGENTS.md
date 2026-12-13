# gitops

Flux-managed GitOps repository for the Talos playground cluster (`kube-nixbox`).

## rules

- never edit `clusters/kube-nixbox/flux-system/` (managed by `flux bootstrap`)
- stay Helm-first: deploy every application via `HelmRepository` and `HelmRelease`, not kustomize overlays or patches
- when a chart cannot express a change, use `spec.postRenderers` on the `HelmRelease`
- never add standalone `Namespace` manifests; set `spec.targetNamespace` and `spec.install.createNamespace: true` in the `HelmRelease`

## architecture

Source routing:

- cluster Flux entrypoints: `clusters/kube-nixbox/{flux-system/,apps.yaml}`
- app inventory: `apps/kustomization.yaml` (lists deployed app directories)
- per-app manifests: `apps/<app>/{repo.yaml,release.yaml}`
- reference template: `apps/example/` (podinfo, kept out of `apps/kustomization.yaml`)

## verification

```bash
flux reconcile kustomization apps --with-source
```

## sharp edges

- `clusters/kube-nixbox/apps.yaml` sets `prune: true`, so removing an app directory and its entry in `apps/kustomization.yaml` deletes it from the cluster
- cluster VM and APIs (`kube-nixbox.nx3.eu:16443`, `:50000`) are managed in `fosskar/nixfiles` (`modules/nixos/virtualization/talos-vm.nix`)
