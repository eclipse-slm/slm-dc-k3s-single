# Ansible Collection - fabos.k3s_single

Documentation for the collection.

The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository): they target the inventory group `ssh`, receive the credentials of the image registries as
`slm_secrets.refs.docker_registry_<i>` and install nothing at job start. The collections of
`collections/requirements.yml` are baked into the image `ghcr.io/eclipse-slm/ansible-ee-k3s-single`.

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-k3s-single`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/ansible-ee-base` (pinned via
  `ARG BASE_IMAGE`) and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-k3s-single:X.Y.Z`, the branch `main` builds
`:main`, pull requests only build. The capability definition (`capability.json`) references the image and the git
`ref` of the playbooks with the same tag, e.g. `ghcr.io/eclipse-slm/ansible-ee-k3s-single:1.1.0` and `1.1.0`.
