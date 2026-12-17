# Ansible Web Hosting Automation

[![Infrastructure CI](https://github.com/somarkn99/ansible-web-hosting-automation/actions/workflows/ci.yml/badge.svg?branch=main)](https://github.com/somarkn99/ansible-web-hosting-automation/actions/workflows/ci.yml)

One Ansible playbook configures two Nginx servers from a shared list of websites. Change a site's `enabled` flag to take it offline on both servers while keeping its files, Linux account and Nginx configuration.

This personal infrastructure lab runs locally with Docker Compose. GitHub Actions provisions fresh containers and runs the playbook twice to check that a second run makes no changes.

## Quick start

Use macOS or Linux with Git, Python 3.13, Docker Compose v2 and curl. Start Docker first. Ports 8081 and 8082 must be free. Initial setup requires internet access.

```bash
git clone https://github.com/somarkn99/ansible-web-hosting-automation.git
cd ansible-web-hosting-automation
python3.13 -m venv .venv
source .venv/bin/activate
python -m pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml
```

Run the following commands from the repository root so Ansible loads [ansible.cfg](ansible.cfg).

```bash
docker compose up -d --wait
ansible webservers -m ansible.builtin.ping
ansible-playbook site.yml
```

Both hosts should return `pong`. The playbook then installs Nginx, deploys the sites and checks the HTTP responses. The containers run `sleep infinity` as their main process, so container readiness alone does not indicate that Nginx is serving requests.

### Verify routing from the host

```bash
curl -fsS http://127.0.0.1:8081/health
curl -fsS -H 'Host: shop.test' http://127.0.0.1:8081/ | grep -E '<h1>|Domain:|Server:'
curl -fsS -H 'Host: shop.test' http://127.0.0.1:8082/ | grep -E '<h1>|Domain:|Server:'
```

Expect `healthy` from the first request. Both pages should show **Online Store** and **shop.test**. The server name should change from `web-01` to `web-02`.

## Architecture

```mermaid
flowchart TB
    inventory["Inventory and website definitions"] --> play["Ansible playbook"]
    play -->|Docker connection| first["web-01 · Nginx"]
    play -->|Docker connection| second["web-02 · Nginx"]
    client["Local HTTP client"] -->|127.0.0.1 port 8081| first
    client -->|127.0.0.1 port 8082| second
```

The port selects the container. The HTTP `Host` header selects the site inside that container. This lets you test name-based virtual hosting without changing DNS or editing `/etc/hosts`.

[Docker Compose](compose.yaml) creates two Debian-based targets from `python:3.13-slim`. Ansible connects through `community.docker.docker` using the container names in [the inventory](inventory/hosts.yml). Keep the Compose project name unchanged so those names match.

| Request | Expected response on both servers |
| --- | --- |
| `127.0.0.1` at `/health` | 200 with `healthy` |
| `shop.test` at `/` | 200 with Online Store |
| `portfolio.test` at `/` | 200 with Personal Portfolio |
| `blog.test` at `/` while disabled | 404 |
| `unknown.invalid` at `/` | 404 |

## How the playbook works

[site.yml](site.yml) runs input validation before either role changes the hosts. The [validation tasks](roles/websites/tasks/validate.yml) check required fields, domain and username formats, duplicate names and Boolean flags.

| Component | Responsibility |
| --- | --- |
| [nginx role](roles/nginx/tasks/main.yml) | Installs and starts Nginx, configures the default 404 response and checks the health endpoint. |
| [websites role](roles/websites/tasks/main.yml) | Creates accounts and directories, renders pages and virtual hosts, manages symlinks and verifies routing. |
| [Nginx handlers](roles/nginx/handlers/main.yml) | Run `nginx -t` before requesting a reload. Pending handlers run before HTTP verification. |

Each site has a dedicated system account with a non-login shell. Its document root uses mode `0750` and its index page uses `0640`. The site account owns both, and the `www-data` group can read the content. Nginx configuration files belong to root. All sites share the same Nginx worker identity, so this lab does not provide full tenant isolation.

## Enable or disable a site

Edit the existing entry in [webservers.yml](inventory/group_vars/webservers.yml). For example, set the blog to `true` to bring it online.

```yaml
  - domain: blog.test
    user: blog
    title: "Technology Blog"
    enabled: true
```

Preview the change on the provisioned hosts, apply it and check the response.

```bash
ansible-playbook site.yml --check --diff
ansible-playbook site.yml
curl -i -H 'Host: blog.test' http://127.0.0.1:8081/
```

With `enabled: true`, expect HTTP 200 and **Technology Blog**. Set it back to `false` and rerun the playbook to restore HTTP 404. Disabling removes the link from `sites-enabled` while retaining the configuration in `sites-available`. Keep the entry in the list so Ansible can manage its disabled state.

## Verify idempotency and repair drift

Run the playbook again without changing the inventory. Each host should report `changed=0`, `unreachable=0` and `failed=0`.

For a manual recovery exercise, remove group read access from the shop page on **web-01 only**. This deliberately interrupts that site in the local lab.

```bash
docker compose exec -T web-01 chmod 0600 /var/www/shop/index.html
curl -I -H 'Host: shop.test' http://127.0.0.1:8081/
```

Expect HTTP 403. Preview the repair, apply it and repeat the request.

```bash
ansible-playbook site.yml --check --diff
ansible-playbook site.yml --diff
curl -I -H 'Host: shop.test' http://127.0.0.1:8081/
```

The diff should show a change from `0600` to `0640` on `web-01`. The site should return HTTP 200 again without an Nginx reload. Ansible repairs drift when the playbook runs. This exercise is manual and runs outside CI.

## Continuous integration

The [GitHub Actions workflow](.github/workflows/ci.yml) runs on pull requests targeting `main`, pushes to `main` and manual dispatches.

| Job | Checks |
| --- | --- |
| Code Quality | Runs strict YAML linting and Ansible Lint. |
| Syntax Validation | Validates Compose configuration, displays the inventory graph and checks playbook syntax. |
| Integration Testing | Waits for both jobs, creates fresh containers, checks connectivity, provisions both hosts and verifies HTTP responses. Runs the playbook again and requires zero changes on both hosts. |

The workflow collects container logs on failure and attempts cleanup even if a test fails. HTTP checks run inside each container. The curl examples above also exercise the published ports.

To run the static checks locally with the virtual environment active, use the development dependencies.

```bash
python -m pip install -r requirements-dev.txt
yamllint --strict .yamllint site.yml compose.yaml requirements.yml inventory/ roles/ .github/workflows/
ansible-lint
docker compose config --quiet
ansible-inventory --graph
ansible-playbook site.yml --syntax-check
```

## Reset the lab

```bash
docker compose down
```

This removes the lab containers and their local website files. To rebuild, repeat the provisioning steps. After a container restart, rerun the playbook to start Nginx again.
