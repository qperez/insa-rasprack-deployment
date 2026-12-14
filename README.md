# insa-rasprack-deployment

Ansible playbooks to install and configure the rasprack Raspberry Pis.

## Ansible roles deployed

The `site.yaml` playbook applies the following roles to the `rasprack-prod` group:

| Role / tag                | Effect |
|---------------------------|--------|
| `docker`                  | Removes conflicting Docker packages, installs Docker CE and Compose from the official repository, adds `raspberry` to the `docker` group and runs a `hello-world` test |
| `omzsh`                   | Installs zsh, Oh My Zsh (`gentoo` theme) and `zsh-syntax-highlighting`, and starts zsh from `.bashrc` |
| `utils`                   | Installs `btop`, `micro`, `inxi` and `screenfetch` |
| `beszel_agent` / `beszel` | Runs the [Beszel](https://beszel.dev) monitoring agent in a Docker container |

## Machines

The inventory is defined in `inventory.yml`:

| Group              | Addresses              | Part of `rasprack-prod` |
|--------------------|------------------------|-------------------------|
| `raspberry-others` | 192.168.50.106 and 107 | yes |
| `margaret-h`       | 192.168.50.101         | yes |
| `rasprack-102`     | 192.168.50.102         | no  |

## Requirements

On the machine running the deployment:

- Ansible (`ansible-core` 2.13 or later);
- the Docker collection: `ansible-galaxy collection install community.docker`;
- `sshpass`, for password authentication (`-k`);
- network access to `192.168.50.0/24`.

On each Raspberry Pi:

- 64-bit Raspberry Pi OS (Debian-based);
- SSH enabled;
- a `raspberry` user with `sudo` rights;
- Internet access.

## Beszel configuration

The Beszel hub must already exist: this repository only deploys the agents.

In the hub, click "Add System" and copy the values into
`roles/beszel_agent/defaults/main.yml`:

```yaml
beszel_agent_key: "ssh-ed25519 AAAA..."
beszel_agent_hub_url: "http://<hub-address>:8090"
beszel_agent_token: "<token>"
```

With several machines, use the universal token (in the hub settings).

## Deployment

Run all commands from the root of the repository.

Check that the machines respond:

```sh
ansible -i inventory.yml rasprack-prod -m ansible.builtin.ping -u raspberry -k
```

Deploy everything:

```sh
ansible-playbook -i inventory.yml site.yaml -u raspberry -k -K
```

`-k` prompts for the SSH password and `-K` for the `sudo` password. Connect as the
`raspberry` user: the shell configuration applies to that account.

If Beszel is not configured, add `--skip-tags beszel`.

Deploy a single role (Beszel requires Docker to be installed already):

```sh
ansible-playbook -i inventory.yml site.yaml --tags beszel -u raspberry -k -K
```

Target a single machine:

```sh
ansible-playbook -i inventory.yml site.yaml --limit 192.168.50.101 -u raspberry -k -K
```

### Machine 192.168.50.102

It is not covered by `site.yaml`. A separate playbook installs Docker only:

```sh
ansible-playbook -i inventory.yml standalone/deploy-docker-192.168.50.102.yml -u raspberry -k -K
```

## Checking the deployment

On a Raspberry Pi:

```sh
docker ps                  # the beszel-agent container should be "Up"
docker logs beszel-agent   # key, token or hub connection errors
```

The machine should then show up as connected in the hub.
