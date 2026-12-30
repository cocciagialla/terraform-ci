Create a named "ci-user" account service used by the CI/CD pipelines.

To retrieve the token of the service account "ci-user" run:
```shell
kubectl -n kube-system describe secret $(kubectl -n kube-system get secret | grep ci-user | awk '{print $1}')
```


## Secret check before commit

The `.githooks/pre-commit` hook runs [gitleaks](https://github.com/gitleaks/gitleaks) (in Docker) on the staged changes and blocks the commit when it finds a secret. Enable it once per clone:

```bash
git config core.hooksPath .githooks
```

- The hook only exists on branches that contain `.githooks/`: on the others commits pass unchecked, with no warning. With `core.hooksPath` set, the hooks in `.git/hooks` no longer run.
- The rules are in `.gitleaks.toml`; test the hook with `sh .githooks/test.sh`.
- Skip a false positive with a `gitleaks:allow` comment on the line.
- It does not catch everything: plain passwords, for example, pass.
