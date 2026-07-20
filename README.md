# angular preview-chain security research replica

Faithful replica of angular/angular's adev preview deployment chain, created for a
Google OSS VRP supply-chain security assessment. See:
https://github.com/oxcabe (researcher). This repo contains NO Angular source code.

- `.github/workflows/adev-preview-deploy.yml` — byte-identical to angular/angular@main
  (pin `angular/dev-infra/github-actions/previews/upload-artifacts-to-firebase@442c2fcb`),
  except the Firebase project/site env values point at a researcher-owned throwaway project.
- `.github/workflows/adev-preview-build.yml` — identical triggers/label-gate/pinned pack
  action; only the heavy Angular build steps are replaced by a trivial static build.
- `adev/firebase.json`, `.nvmrc` — copied from angular/angular@main.
