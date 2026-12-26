# GitHub Actions Runners: Adding a Repository

This guide explains how to attach another GitHub repository to the self-hosted
runner container `github-runner-01` (LXC VMID 207, `192.168.100.27`).

## How it works

A GitHub runner process registers to exactly **one** scope: a repository, an
organization, or an enterprise. To serve several repositories from the same
container, the `github_runner` role runs **one runner instance per scope**, each
with its own directory, work directory, and systemd service.

Instances are declared in
[`group_vars/all/github_runners.yml`](../group_vars/all/github_runners.yml)
under `github_runner_instances`. For each entry the role
([`roles/github_runner/tasks/runner_instance.yml`](../roles/github_runner/tasks/runner_instance.yml)):

1. Creates `dir` and `work_dir`, owned by the `runner` user.
2. Downloads and extracts the runner (`github_runner_version`) into `dir`.
3. Runs `config.sh --unattended --replace` with the instance `url`, `token`,
   `name`, and `labels`. This step only runs when `dir/.runner` does not exist yet
   **and** the token is not empty.
4. Templates `/etc/systemd/system/<service_name>.service`, then enables and
   starts the service.

All instances share the container's CPU, RAM, and Docker daemon (2 cores,
4 GB RAM by default). If jobs from several repositories run at the same time,
increase the container resources in `group_vars/proxmox.yml`.

## Current instances

| Instance name | Repository | Directory | Service | Vault token variable |
|---|---|---|---|---|
| `github-runner-01` | `mqnoy/itssender` | `/opt/actions-runner` | `actions.runner` | `vault_github_runner_token` |
| `github-runner-01-cuevorn-flow-backend` | `mqnoy/cuevorn-flows-backend` | `/opt/actions-runner-cuevorn-flow-backend` | `actions.runner-cuevorn-flow-backend` | `vault_github_runner_token_cuevorn_flow_backend` |

Keep this table up to date when you add or remove an instance.

## Adding a new repository

The example below adds the repository `mqnoy/my-repo`. Replace `my-repo` and
`my_repo` with your repository name.

### 1. Get a registration token

On GitHub, open the repository and go to **Settings → Actions → Runners →
New self-hosted runner**. Copy the token from the `./config.sh --token ...`
line.

> [!IMPORTANT]
> Registration tokens expire after about **1 hour**. Get the token right before
> you run the playbook.

### 2. Store the token in the vault

```bash
ansible-vault edit group_vars/all/vault.yml
```

Add a variable with a unique name:

```yaml
vault_github_runner_token_my_repo: "YOUR_TOKEN"
```

### 3. Declare the instance

Append an entry to `github_runner_instances` in
`group_vars/all/github_runners.yml`:

```yaml
  - name: "{{ github_runner_name }}-my-repo"
    url: "https://github.com/mqnoy/my-repo"
    token: "{{ vault_github_runner_token_my_repo | default('') }}"
    dir: /opt/actions-runner-my-repo
    work_dir: /opt/actions-runner-my-repo/_work
    service_name: actions.runner-my-repo
    labels:
      - self-hosted
      - linux
      - x64
      - docker
      - my-repo
```

Rules for each entry:

- `name`, `dir`, and `service_name` **must be unique** across all instances.
- `| default('')` lets the play skip registration instead of failing when the
  token is missing.
- Add a repository-specific label (such as `my-repo`) so workflows can target
  this instance explicitly. Reuse shared labels like `arm64-builder` or `oci`
  only when the workflow needs those tools.

### 4. Run the playbook

```bash
source .venv/bin/activate
ansible-playbook -i inventory.yml site.yml --limit github_runner --ask-vault-pass
```

Instances that are already registered are left as they are. Only the new
instance is registered.

### 5. Verify

```bash
ansible github_runner -i inventory.yml -b -m shell \
  -a "systemctl status 'actions.runner*' --no-pager" --ask-vault-pass
```

On GitHub, the runner should appear as **Idle** under the repository's
**Settings → Actions → Runners**.

### 6. Use it in a workflow

```yaml
jobs:
  build:
    runs-on: [self-hosted, linux, x64, my-repo]
    steps:
      - uses: actions/checkout@v4
```

## Organization-level runner (alternative)

If the repositories belong to a GitHub **organization**, one instance can serve
many repositories:

- Set `url: "https://github.com/<org>"`.
- Get the token from **Org → Settings → Actions → Runners**.
- Use **runner groups** to control which repositories can use the runner.

Personal accounts (such as `github.com/mqnoy`) do not support account-level
runners. Repositories under a personal account need one instance each.

## Re-registering or removing an instance

- **Re-register** (for example after you remove the runner on GitHub): delete the
  local registration, then run the playbook again with a fresh token.

  ```bash
  ansible github_runner -i inventory.yml -b -m shell --ask-vault-pass \
    -a "systemctl stop actions.runner-my-repo && rm -f /opt/actions-runner-my-repo/.runner"
  ```

- **Remove**: remove the runner on GitHub (**Settings → Actions → Runners → … → Remove**),
  then on the container run `systemctl disable --now actions.runner-my-repo`,
  delete `/etc/systemd/system/actions.runner-my-repo.service` and
  `/opt/actions-runner-my-repo`, and remove the entry from
  `github_runner_instances` and its vault variable.

## Security notes

> [!CAUTION]
> Do not attach self-hosted runners to **public** repositories. Pull requests
> from forks could run arbitrary code inside the container, including Docker
> access and any SSH keys used for OCI deployments.

- Tokens stay in the encrypted `group_vars/all/vault.yml`. Never commit them in
  plain text.
- Registration tasks use `no_log: true` so tokens do not appear in Ansible
  output.
