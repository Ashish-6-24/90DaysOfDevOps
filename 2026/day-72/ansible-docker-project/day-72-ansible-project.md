# Day 72: Deploying a Containerized Web Service with Ansible

## Project Summary

This hands-on build uses Ansible to configure a small group of Linux hosts and
publish a web service through Nginx. A single playbook coordinates reusable
roles, so setup and deployment steps can be repeated consistently instead of
being entered manually on each server.

The managed fleet contains Debian- and Red Hat-family systems. Ansible facts
select the suitable package-management tasks for each host.

## What the Automation Covers

- Apply baseline configuration to every inventory host.
- Install Docker and launch the web container on the web host.
- Place Nginx in front of the container as the HTTP entry point.
- Keep optional Docker Hub login values in Ansible Vault rather than in
  unencrypted source control.
- Check the container endpoint and validate Nginx configuration during
  deployment.
- Allow the common, Docker, and Nginx plays to be run independently with tags.

## System Layout

The Ansible controller connects to each managed host over SSH. The common role
runs across the inventory; the Docker and Nginx roles are limited to the web
host.

```text
                         SSH :22
               +--------------------------+
               | Ansible controller       |
               | site.yml + inventory.ini |
               +------------+-------------+
                            |
            +---------------+----------------+
            |               |                |
            v               v                v
      +-----------+   +-----------+    +-----------+
      | Web host  |   | App host  |    | DB host   |
      | RHEL      |   | Ubuntu    |    | Amazon    |
      |           |   |           |    | Linux     |
      | Nginx :80 |   | Common    |    | Common    |
      |    |      |   | role only |    | role only |
      |    v      |   +-----------+    +-----------+
      | Docker host port :8080       |
      |    |                         |
      |    v                         |
      | myapp container, port :80    |
      +-----------------------------+
                 ^
                 |
       HTTP client :80
```

The web host's Nginx forwards normal requests to `127.0.0.1:8080`, which Docker
maps to port 80 inside the `myapp` container. Port 8080 is not intended as a
public entry point; external reachability depends on network firewall rules.
The `/health` route is answered by Nginx, while a separate Ansible URI check
tests the container endpoint.

The app and database hosts are inventory members, but this playbook does not
install an application or database service on them.

## Repository Guide

- `ansible.cfg` sets the inventory location and local Vault password-file path.
- `inventory.ini` groups the web, application, and database hosts.
- `site.yml` ties the three deployment stages together.
- `group_vars/all.yml` defines shared configuration, including baseline
  packages and timezone.
- `group_vars/web/vars.yml` contains web-specific settings.
- `group_vars/web/vault.yml` is the location for protected Docker Hub values.

The roles are stored under `roles/`:

### Common role

This role prepares every managed machine. It refreshes package indexes using
the host's package manager, installs baseline tools, sets the configured
hostname and timezone, and creates the `deploy` account. Debian hosts receive
the Python apt libraries needed by Ansible before apt tasks run. Amazon Linux
uses `curl-minimal` to avoid a package conflict.

### Docker role

This role is applied to the web group. It selects repository and package
installation steps based on the detected operating system, enables Docker at
boot, and adds the deployment account to the Docker group. On RHEL, it also
prepares the matching kernel modules required by Docker's networking.

The role pulls the configured image (`nginx:latest` by default), starts the
`myapp` container with a restart policy, maps host port 8080 to container port
80, and retries an HTTP check until the endpoint returns status 200.

### Nginx role

This role installs Nginx, removes the platform's default site configuration,
and deploys the main and proxy configuration from Jinja2 templates. It tests
the generated configuration before ensuring the service is running. On RHEL,
it persistently enables the SELinux boolean needed for Nginx to connect to its
upstream.

## Protecting Registry Credentials

The Docker role can authenticate to Docker Hub when non-placeholder username
and token values are supplied. Store those values in an Ansible Vault-encrypted
variables file and keep the Vault password outside version control. Do not put
real credentials in this document, inventory, or a committed plain-text file.

For a local Vault password file, make sure it is excluded by `.gitignore` and
that `ansible.cfg` points to the correct path. The current public Nginx image
does not require registry authentication.

## Request Path

1. A client sends an HTTP request to the web host on port 80.
2. Nginx handles the request and forwards application traffic to
   `127.0.0.1:8080`.
3. Docker directs that host port to port 80 inside `myapp`.
4. The response travels back through Nginx to the client.

Nginx also provides `/health`, returning a short `OK` response. This confirms
the Nginx endpoint is answering; the Docker role's separate check confirms the
container itself responds.

## Running and Checking the Deployment

Install the collections used by the roles:

```bash
ansible-galaxy collection install community.docker ansible.posix
```

Check playbook syntax, then preview planned changes:

```bash
ansible-playbook site.yml --syntax-check
ansible-playbook site.yml --check --diff
```

Apply the full configuration:

```bash
ansible-playbook site.yml
```

Or run an individual stage:

```bash
ansible-playbook site.yml --tags common
ansible-playbook site.yml --tags docker --limit web-server
ansible-playbook site.yml --tags nginx --limit web-server
```

Before deployment, make sure the inventory addresses are current and that SSH
from the controller is permitted by the server network rules.

### Verification commands

On the controller, check the public Nginx endpoint and health route:

```bash
curl -I --max-time 10 http://WEB_SERVER_PUBLIC_IP/
curl -i --max-time 10 http://WEB_SERVER_PUBLIC_IP/health
```

On the web host, confirm Docker and the container endpoint:

```bash
sudo systemctl is-active docker
sudo docker ps --filter name=myapp
curl -I --max-time 10 http://127.0.0.1:8080/
```

Port 8080 may time out from another machine if the security group or host
firewall does not allow it. That does not by itself indicate a failed
container; first verify the host-local request above. Avoid opening this port
to all internet sources when Nginx on port 80 is the intended public route.

## Ansible Techniques in Use

| Technique | Where it appears |
|---|---|
| Inventory groups | Select web, app, and database hosts |
| Facts and conditions | Choose OS-appropriate package and service tasks |
| Playbooks and roles | Separate baseline, Docker, and Nginx work |
| Variables | Set package, image, port, and timezone values |
| Jinja2 templates | Render Nginx configuration |
| Handlers | Reload Nginx or restart Docker after relevant changes |
| Ansible Vault | Store optional registry credentials securely |
| Tags and limits | Run a selected role against chosen hosts |
| Idempotent modules | Keep repeated deployments aligned with declared state |
| URI checks | Confirm HTTP responses from the container and Nginx |

## Skills Practiced

This deployment brings together inventory management, privilege escalation,
role organization, conditional task execution, templating, handlers, and
secret handling. It also demonstrates how a single playbook can coordinate
different Linux distributions while keeping application-specific work scoped
to the host that needs it.

## Result

The intended outcome is a repeatable setup in which the controller configures
the fleet, starts the Dockerized Nginx application on the web host, and
publishes it through the host's Nginx reverse proxy. The controller can
validate the result through the HTTP endpoint without manually repeating the
installation steps on each deployment.

## 90-Day DevOps Practice

This exercise is part of a practical DevOps learning sequence, using
configuration management and container tooling to turn server setup into
versioned, repeatable automation.

**Tools:** Ansible, AWS EC2, Docker, Docker Hub, Nginx, Ansible Vault, YAML,
Jinja2, Linux, and SSH.
