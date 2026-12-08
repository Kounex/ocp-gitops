# OAuth

The cluster's `OAuth/cluster` in one place: the local htpasswd identity
provider (users come from Doppler through `ExternalSecret/htpasswd`) and the
custom login and provider-selection pages.

## Login theme

`apps/login-theme/login.html` and `providers.html` are the pages OpenShift
serves. The kustomization generates versioned Secrets in `openshift-config`.
When editing the HTML, bump the corresponding Secret name in
`apps/kustomization.yml` and its reference in `apps/oauth.yml` so the OAuth
operator reloads the template. To generate a starting template,
run `oc adm create-login-template` or `oc adm create-provider-selection-template`.
