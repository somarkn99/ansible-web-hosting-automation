# Ansible Web Hosting Automation

A personal DevOps project that uses Ansible to host several websites on a group of Nginx servers. The sites are defined in one YAML list. Ansible validates the list, configures every server from it, and checks over HTTP that each site responds as expected.

Two local Docker containers stand in for the servers, so the whole project runs on one machine without cloud accounts or SSH keys.

```mermaid
flowchart LR
    A[websites list] --> B[Validate input]
    B --> C[Install and configure Nginx]
    C --> D[Create users, files and virtual hosts]
    D --> E[Verify over HTTP]
```

## Quick start

You need Docker with Compose v2 and Python 3.13 or later.

```bash
git clone https://github.com/somarkn99/ansible-web-hosting-automation.git
cd ansible-web-hosting-automation

python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt
ansible-galaxy collection install -r requirements.yml

docker compose up -d
ansible-playbook site.yml
```

Request a site from each server:

```bash
curl -H "Host: shop.test" http://127.0.0.1:8081/
curl -H "Host: shop.test" http://127.0.0.1:8082/
```

Both return the "Online Store" page. The `Server:` line shows which server answered, `web-01` or `web-02`.

To open the sites in a browser, add this line to `/etc/hosts`, then visit <http://shop.test:8081>:

```text
127.0.0.1 shop.test blog.test portfolio.test
```

Remove the containers when you finish:

```bash
docker compose down
```

## Manage websites

Sites are listed in [inventory/group_vars/webservers.yml](inventory/group_vars/webservers.yml):

```yaml
websites:
  - domain: shop.test
    user: shop
    title: "Online Store"
    enabled: true
```

| Field | Rule |
| --- | --- |
| `domain` | Unique, lowercase, one label followed by `.test` |
| `user` | Unique Linux username; `root`, `www-data` and `nobody` are rejected |
| `title` | Non-empty text shown on the page |
| `enabled` | `true` to serve the site, `false` to take it offline and keep its files |

Edit the list and run `ansible-playbook site.yml` again to apply the change. In the sample data, `blog.test` is disabled, so it returns 404.

Deleting an entry does not remove the site from servers where it is already deployed. Set `enabled: false` and run the playbook to take it offline.

## What the playbook does

[site.yml](site.yml) stops on all servers if any server fails. It runs three stages:

1. **Validate.** Checks every entry against the rules above before changing anything.
2. **Configure Nginx.** The [nginx role](roles/nginx/tasks/main.yml) installs and starts Nginx, adds a `/health` endpoint, and returns 404 for unknown domains.
3. **Deploy websites.** The [websites role](roles/websites/tasks/main.yml) creates the user, document root, index page and virtual host for each site.

Some details worth noting:

- **Separate ownership.** Each site has its own system user with no login shell. Directories use mode `0750` and pages `0640`, with read access for Nginx through the `www-data` group.
- **Safe reloads.** Nginx reloads only when its configuration changes, and `nginx -t` must pass first.
- **Built-in verification.** Enabled sites must return their own title, domain and server name. Disabled and unknown domains must return 404. Otherwise the run fails.
- **Idempotence.** On a new container, the first run made 10 changes and the second made none.

## Useful commands

```bash
# Test the connection to both servers
ansible webservers -m ansible.builtin.ping

# Configure one server
ansible-playbook site.yml --limit web-01

# Preview changes on servers that are already configured
ansible-playbook site.yml --check --diff

# Check server health
curl http://127.0.0.1:8081/health
```

## Project structure

```text
.
├── ansible.cfg              # Inventory and role paths
├── compose.yaml             # Two local containers used as servers
├── inventory/
│   ├── hosts.yml            # Servers and connection settings
│   └── group_vars/
│       └── webservers.yml   # Website definitions
├── requirements.txt         # Pinned ansible-core version
├── requirements.yml         # Pinned community.docker collection
├── roles/
│   ├── nginx/               # Web server, default host and health check
│   └── websites/            # Validation, users, content and virtual hosts
└── site.yml                 # Main playbook
```

## Limitations

- Sites use HTTP only and the reserved `.test` domain, so this setup is for local use.
- Nginx is not the container's main process. After restarting a container, run the playbook again to start it.
- `--check` fails on a new container because the `apt` module needs `python3-apt`, which the first normal run installs.
- There is no load balancer. Each server is reached through its own port, 8081 or 8082.
