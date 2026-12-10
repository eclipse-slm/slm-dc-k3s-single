# Eclipse SLM capability: K3s single node

This repository is a deployment capability of [Eclipse SLM](https://github.com/eclipse-slm/slm). It installs a
single-node [K3s](https://k3s.io) Kubernetes server on one host and deploys / undeploys services on it from Kubernetes
manifest files.

- **INSTALL** (`install.yml`, role `setup`): installs the Python package `kubernetes` on the host (apt on Ubuntu and
  Debian, pip / dnf on CentOS), downloads the official installer from `https://get.k3s.io` and installs K3s as server
  (`server --cluster-init --node-external-ip <ansible_host>`, node name `k3s-single-node`). K3s `v1.36.0+k3s1` is
  installed by default, `v1.34.7+k3s1` on Ubuntu <= 20.04 and CentOS < 9. On a Raspberry Pi (device-tree model,
  `/etc/rpi-issue` or `lsb_release` id `Raspbian`) whose memory cgroup controller is disabled,
  `cgroup_memory=1 cgroup_enable=memory` is added to `/boot/firmware/cmdline.txt` (Raspberry Pi OS 12+ and Ubuntu;
  `/boot/cmdline.txt` on older Raspberry Pi OS) and the host is rebooted, only if the parameters were added. The
  installation is skipped if K3s is already installed (`/var/lib/rancher/k3s/server/node-token` exists).
- **UNINSTALL** (`uninstall.yml`): runs `/usr/local/bin/k3s-uninstall.sh`, if present.
- **DEPLOY** (`deploy.yml`, role `use`): creates the namespace `service_id` and applies every document of
  `manifest_file` in it, using the kubeconfig `/etc/rancher/k3s/k3s.yaml` of the host. For each docker registry in
  `slm_secrets.refs.docker_registry_<i>` whose address occurs in a container image of a `Deployment`, a
  `kubernetes.io/dockerconfigjson` secret is created and added to the `imagePullSecrets` of the deployment.
- **UNDEPLOY** (`undeploy.yml`): deletes the namespace `service_id` (and everything in it).

Supported targets: hosts with Python 3.9 or newer (ansible-core 2.22): Ubuntu 22.04 / 24.04, Debian 12 / 13, CentOS
Stream 9 / 10 (tested on Jenkins, see [Tests](#tests)) and Raspberry Pi OS (not tested automatically). Debian 11 is end
of life and no longer tested. Ubuntu 18.04 /
20.04 and CentOS 7 / 8 ship an older Python: they are no longer tested and only work with a newer Python installed first
(see [Execution environment](#execution-environment)); their molecule scenarios are kept but not run. The capability
supports the deployment type `KUBERNETES` and has no cluster member types (one host, connection type `ssh`).

### Parameters

| Action | Variable | Description |
|---|---|---|
| INSTALL | `k3s_exec` (optional) | Additional arguments for `k3s server` |
| INSTALL | `k3s_version` (optional) | K3s version to install, e.g. `v1.36.0+k3s1` |
| DEPLOY | `service_id` | Id of the service instance; used as namespace |
| DEPLOY | `manifest_file` | Content of the Kubernetes manifest file (one or more YAML documents) |
| DEPLOY | `slm_secrets.refs.docker_registry_<i>` (optional) | `{address, username, password}` of private registries |
| UNDEPLOY | `service_id` | Id of the service instance whose namespace is deleted |

The playbooks return no results (`set_stats`).

## Usage with Eclipse SLM

1. Import the capability in the SLM by repository URL and tag (*Resource Management → Capabilities → Import*), e.g.
   `https://github.com/eclipse-slm/slm-dc-k3s-single` and tag `1.1.0`. The SLM fills `repo` and `ref` of every action
   from this URL and tag and replaces `${capability.version}` in the image with the tag.
2. Install the capability on a resource (connection type `ssh`) in the SLM UI.
3. Deploy service offerings of deployment type `KUBERNETES` on the resource.

The playbooks follow the contract of the SLM `ansible_service` (playbook contract `1.0`, see
`docs/development/playbook-migration.md` in the SLM repository): they target the inventory group `ssh`, receive the
credentials of the image registries as `slm_secrets.refs.docker_registry_<i>` and install nothing at job start.

## Usage without Eclipse SLM

The playbooks can be run with plain `ansible-playbook`. Inventory (`inventory.ini`); the host must be in the group
`ssh` and reachable as a user with `sudo`:

```ini
[ssh]
k3s-host ansible_host=192.168.1.10 ansible_user=ubuntu
```

Extra vars for DEPLOY / UNDEPLOY (`vars.yml`; INSTALL and UNINSTALL need none):

```yaml
service_id: my-service
manifest_file: |
  apiVersion: apps/v1
  kind: Deployment
  metadata:
    name: nginx
  spec:
    selector:
      matchLabels: {app: nginx}
    template:
      metadata:
        labels: {app: nginx}
      spec:
        containers:
          - name: nginx
            image: nginx:1.27
# optional, for private registries
# slm_secrets:
#   refs:
#     docker_registry_0: {address: registry.example.com, username: user, password: secret}
```

Dependencies, either

- installed locally: `ansible-galaxy collection install -r collections/requirements.yml` (the playbooks need no
  roles; the root `requirements.yml` only lists a role for the molecule tests), then

  ```bash
  ansible-playbook -i inventory.ini install.yml
  ansible-playbook -i inventory.ini deploy.yml -e @vars.yml
  ```

- or by running inside the execution environment image of the capability (working directory `/runner`, user
  `1000:0`, home `/home/runner`; the SSH keys must be readable by uid 1000):

  ```bash
  docker run --rm -v "$PWD:/runner/project" -v ~/.ssh:/home/runner/.ssh:ro \
    ghcr.io/eclipse-slm/ansible-ee-k3s-single:1.1.0 \
    ansible-playbook -i /runner/project/inventory.ini /runner/project/deploy.yml -e @/runner/project/vars.yml
  ```

The kubeconfig of the cluster is `/etc/rancher/k3s/k3s.yaml` on the host (readable by root; its server address is
`https://127.0.0.1:6443`).

## Execution environment

The playbooks of this capability run in their own execution environment image
`ghcr.io/eclipse-slm/ansible-ee-k3s-single`, defined in the directory `execution-environment/`:

- `Dockerfile`: starts from the Eclipse SLM base image `ghcr.io/eclipse-slm/slm-ansible-service/ee-base:2.22-1`
  (ansible-core 2.22, Python 3.13; pinned via `ARG BASE_IMAGE`; the base image is versioned independently of the SLM)
  and installs the files below; nothing is installed at job start.
- `requirements.txt` (Python packages), `requirements.yml` (collections), `roles.yml` (roles): exactly what the
  playbooks of this repository need. Keep them in sync with `collections/requirements.yml` and
  `roles/requirements.yml`.

The image is built by the workflow `.github/workflows/build-execution-environment.yml` (reusable workflow of
`eclipse-slm/slm-ansible-service`): a tag `X.Y.Z` builds and pushes `ghcr.io/eclipse-slm/ansible-ee-k3s-single:X.Y.Z`, the branch
`main` builds `:main`, pull requests only build. `capability.json` references the image as
`ghcr.io/eclipse-slm/ansible-ee-k3s-single:${capability.version}`; the SLM replaces the placeholder with the imported
tag, so playbooks and image always have the same version.

ansible-core 2.22 requires **Python 3.9 or newer on the target hosts**. Hosts whose system Python is older (Ubuntu
20.04 and 18.04, CentOS 8 and 7) need a newer Python (e.g. built by the role `slm-ansible-role-python`) and
`ansible_python_interpreter` pointing to it. Capability versions up to 1.1.x run on the base image
`ghcr.io/eclipse-slm/ansible-ee-base:1.0.0` (ansible-core 2.17, Python 3.7 or newer on the targets).

## Tests

The playbooks are tested with molecule **in the execution environment of the capability**, i.e. with exactly the
ansible-core, collections, roles and Python packages the SLM runs them with
([eclipse-slm/slm#97](https://github.com/eclipse-slm/slm/issues/97)). The test image
`ghcr.io/eclipse-slm/ansible-ee-k3s-single:<tag>-molecule` is the execution environment plus molecule and the molecule
drivers (OpenStack, vSphere, docker), built by `.github/workflows/build-execution-environment.yml` next to the execution
environment (tag `X.Y.Z` -> `:X.Y.Z-molecule`, `main` -> `:main-molecule`, pull requests build only).

**VM tests on Jenkins** (`Jenkinsfile`, OpenStack): one parallel branch per platform runs in the test image (as root)
and

1. installs the test-only create/destroy role `ipa-big.molecule_openstack` 1.0.10 from the root `requirements.yml`
   (nothing of the execution environment is installed at test time),
2. creates the VMs (1 VM per platform) and runs install, uninstall (role `setup`; the deploy / undeploy steps are
   commented out) as molecule scenarios `<step>-<platform>`,
3. destroys the VMs.

Image: `ghcr.io/eclipse-slm/ansible-ee-k3s-single:<tag>-molecule` for a tag build, `:main-molecule` for all other
builds; the job parameter / environment variable `MOLECULE_TEST_IMAGE` overrides it. Branch builds therefore use the
execution environment of `main`: a change of `execution-environment/` is tested on Jenkins only after its merge (the
pull request build of the image in GitHub Actions covers the image itself). Credentials: `OS_AUTH_URL`, `OS_USERNAME`,
`OS_PASSWORD` (Jenkins credential `openstack-credentials`, application credential). Jenkins does not report its results
to GitHub.

There are **no container tests** in GitHub Actions for this capability: k3s needs a kernel of its own (cgroups, kernel
modules, iptables / nftables of the cluster network); a container on the shared kernel of a GitHub runner would not test
that. Approach and limits: `ee/README.md` (section *Molecule tests*) in
[eclipse-slm/slm-ansible-service](https://github.com/eclipse-slm/slm-ansible-service).

### Test matrix

| Operating system | Jenkins (OpenStack VMs) | GitHub Actions (containers) |
|---|---|---|
| Ubuntu 24.04 | ✓ `Ubuntu 24.04 64-bit` | – |
| Ubuntu 22.04 | ✓ `Ubuntu 22.04 64-bit` | – |
| Debian 13 | ✓ `Debian 13 64-bit` | – |
| Debian 12 | ✓ `Debian 12 64-bit` | – |
| Debian 11 | – (end of life; scenarios kept, not run) | – |
| CentOS 10 Stream | ✓ `CentOS 10 Stream 64-bit` | – |
| CentOS 9 Stream | ✓ `CentOS 9 Stream 64-bit` | – |
| Raspbian | – (scenarios disabled) | – |
| Ubuntu 18.04 / 20.04, CentOS 7 / 8 | – (no longer tested: Python < 3.9; scenarios kept, not run) | – |

## Compatibility

| SLM version | capability version | playbook contract | notes |
|---|---|---|---|
| 1.3.0 | 1.0.0 | – | AWX based execution |
| 1.4.0 | 1.0.0 | – | AWX based execution |
| 1.5.0 | 1.1.0 | 1.0 | `ansible_service` |
| 1.5.0 | 2.0.0 | 1.0 | `ansible_service`; ansible-core 2.22 (targets need Python >= 3.9) |

From SLM 1.5.0 on, compatibility follows the playbook contract (`playbookContract` in `capability.json`): a capability
is compatible if its contract has the same major version as the one of the SLM and a minor version less than or equal
to it; the SLM rejects incompatible capabilities at import.

## License

Apache License 2.0, see [LICENSE](LICENSE).
