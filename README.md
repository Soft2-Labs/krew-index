# Soft2Labs krew index

A [custom Krew index](https://krew.sigs.k8s.io/docs/user-guide/custom-indexes/) for the k2ools kubectl plugins.

```sh
kubectl krew index add soft2 https://github.com/Soft2-Labs/krew-index.git
kubectl krew install soft2/unklog
kubectl krew install soft2/kdiag
kubectl krew install soft2/file2pod
```

Or all of them at once, with a menu to reach them: `kubectl krew install soft2/k2ools`.

Update with `kubectl krew upgrade`.

| Plugin | Description |
| --- | --- |
| [unklog](https://unklog.soft2.ai) | Debug pods: every container log side by side, previous logs, events and issue hints |
| [kdiag](https://kdiag.soft2.ai) | Network diagnostics from inside a pod: what it can reach, with curl, dig, nc and ping |
| [file2pod](https://file2pod.soft2.ai) | Copy files to, from and between pods in two panels, like Midnight Commander, even without tar in the image |
| [k2ools](https://k2ools.soft2.ai) | unklog, kdiag and file2pod in one plugin, with a menu: browse namespaces, workloads and pods, then open one with a tool |

The manifests in `plugins/` are written by each plugin's release workflow; don't edit them by hand.
