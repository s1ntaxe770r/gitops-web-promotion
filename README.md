# gitops-web-promotion

GitOps source for the Octopus + Argo CD promotion demo. A single web app promoted
from `dev` to `production` as one immutable Octopus release. Octopus updates the
`newTag` in each overlay's `kustomization.yaml` and commits; Argo CD syncs.
