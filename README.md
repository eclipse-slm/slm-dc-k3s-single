# Ansible Collection - fabos.k3s_single

Documentation for the collection.

The playbooks follow the contract of the SLM `ansible_service` (see `docs/development/playbook-migration.md` in the SLM
repository): they target the inventory group `ssh`, receive the credentials of the image registries as
`slm_secrets.refs.docker_registry_<i>` and install nothing at job start. The collections of
`collections/requirements.yml` are baked into the image `ghcr.io/eclipse-slm/ansible-ee-k3s-single`.
