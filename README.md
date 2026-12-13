# gitops

Flux-managed GitOps repository for the Talos playground cluster (`kube-nixbox`).

Applications are deployed via Helm charts and `HelmRelease`. Flux
`Kustomization` objects act only as the delivery layer, without kustomize
overlays or patches (when a chart cannot express something, use
`spec.postRenderers` on the `HelmRelease`).

## Layout

```
clusters/
  kube-nixbox/
    flux-system/      # Flux's own manifests, managed by `flux bootstrap` (do not edit)
    apps.yaml         # Flux Kustomization: applies ./apps, prunes deletions
apps/
  kustomization.yaml  # lists the app directories to deploy
  <app>/              # one directory per application
    repo.yaml         # HelmRepository (chart source)
    release.yaml      # HelmRelease (chart, values, targetNamespace)
```

## Adding an application

1. Create `apps/<app>/` with `repo.yaml` (`HelmRepository`) and `release.yaml`
   (`HelmRelease`). Set `spec.targetNamespace` and
   `spec.install.createNamespace: true` in the `HelmRelease` instead of adding
   separate `Namespace` manifests. `apps/example/` is a reference (`podinfo`)
   that stays undeployed until listed in `resources`.
2. Add `- <app>` to `resources` in `apps/kustomization.yaml`.
3. Commit and push. Flux reconciles on its interval, or trigger it immediately:

   ```bash
   flux reconcile kustomization apps --with-source
   ```

To remove an application, delete its directory and resource entry and push.
`prune: true` removes it from the cluster.

## Cluster access

Cluster and VM are managed in [nixfiles](https://github.com/fosskar/nixfiles)
(`modules/nixos/virtualization/talos-vm.nix`). APIs: `kube-nixbox.nx3.eu:16443`
(Kubernetes) and `kube-nixbox.nx3.eu:50000` (Talos).
