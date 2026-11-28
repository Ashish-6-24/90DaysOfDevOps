# Day 71: Modularizing Ansible with Roles, Galaxy, Jinja2 Templates, and Vault

## Overview

Growing playbooks quickly become hard to read when package installs, config files, service handlers, and credentials all sit in one YAML file. In this session, I broke a single-file setup into modular pieces suited for managing separate web, application, and database hosts on Ubuntu EC2.

The work focused on four practical areas: rendering host-specific configs with Jinja2, packaging Nginx setup into a custom role, pulling community roles through Ansible Galaxy, and locking down database credentials with Ansible Vault.

## Tasks Completed

### Task 1: Dynamic Configs with Jinja2 Templates
- Built `nginx-vhost.conf.j2` to populate listening ports, hostnames, root paths, and log filenames from playbook variables and gathered system facts.
- Adapted the sample RHEL `yum` tasks for Ubuntu by updating the `apt` cache, switching to the OS-agnostic `package` module, and removing `/etc/nginx/sites-enabled/default` to prevent port 80 collisions.
- Previewed line-by-line config changes prior to rollout by running `ansible-playbook` with `--diff`.
- Verified over SSH that `/etc/nginx/conf.d/terraweek-app.conf` and `index.html` contained resolved host values with no leftover Jinja2 syntax.

### Task 2: Exploring Ansible Role Layout
- Initialized a standard `roles/webserver` directory tree via `ansible-galaxy init`.
- Inspected how Ansible automatically resolves relative filenames inside `tasks/`, `handlers/`, `templates/`, `files/`, `defaults/`, `vars/`, and `meta/`.
- Compared variable precedence between `defaults/main.yml` (lowest priority, meant for user overrides) and `vars/main.yml` (high priority, reserved for internal role constants).

### Task 3: Building a Custom Webserver Role
- Split Nginx installation, default-site cleanup, directory creation, and service startup into `roles/webserver/tasks/main.yml`.
- Authored `nginx.conf.j2`, `vhost.conf.j2`, and `index.html.j2` under the role's `templates/` folder, setting `www-data` ownership and `max_connections` defaults for Ubuntu.
- Added a `Restart Nginx` handler in `handlers/main.yml` so service reloads happen only when a template file actually changes.
- Called the role from `site.yml` with custom `app_name` and `http_port` values, then confirmed the rendered page loaded over HTTP via `curl`.

### Task 4: Installing Community Roles via Ansible Galaxy
- Queried Galaxy from the CLI for existing Ubuntu Nginx and MySQL roles.
- Installed `geerlingguy.docker` and checked its local path with `ansible-galaxy list`.
- Configured Docker on the `app` host group through a short playbook calling the community role.
- Added a `requirements.yml` manifest pinning `geerlingguy.docker` to version `7.4.1` alongside `geerlingguy.ntp` so teammates or CI runners can reproduce the exact setup with one command.

### Task 5: Securing Secrets with Ansible Vault
- Encrypted `group_vars/db/vault.yml` with AES-256 via `ansible-vault create` to store database passwords and an API key safely.
- Practiced inspecting, updating, and encrypting files in place using `view`, `edit`, and `encrypt` subcommands.
- Confirmed playbooks load encrypted `[db]` group variables automatically at runtime without printing plain-text secrets to terminal logs.
- Set up a `chmod 600` `.vault_pass` file, excluded it in `.gitignore`, and referenced it in `ansible.cfg` for non-interactive runs.

### Task 6: Multi-Tier Deployment Combining Roles, Templates, and Vault
- Combined the custom `webserver` role (`web`), `geerlingguy.docker` (`app`), and database provisioning (`db`) inside a unified `site.yml` playbook.
- Wrote `templates/db-config.j2` to inject `ansible_default_ipv4.address` and decrypted Vault passwords into `/etc/db-config.env`.
- Restricted `/etc/db-config.env` to `root` ownership with `0600` file permissions and verified both the permissions and rendered values over SSH.

## Key Learnings

- Separating tasks, handlers, defaults, and templates into roles keeps multi-server repositories readable and lets different playbooks reuse the same service logic.
- Putting customizable parameters in `defaults/main.yml` keeps roles flexible, while `vars/main.yml` protects internal constants from accidental overrides.
- Jinja2 filters like `| default(80)` prevent playbook failures when optional variables are left unset.
- Handlers paired with `notify` avoid unnecessary service restarts on servers whose configuration files stayed identical.
- Pinning role versions in `requirements.yml` stops upstream role updates from unexpectedly breaking working deployments.
- Storing encrypted `vault.yml` files inside `group_vars/` keeps credentials safe in Git while `.vault_pass` allows unattended execution in CI/CD pipelines.

## Tools & Technologies

- Ansible & Ansible Galaxy
- Ansible Vault (AES-256)
- Jinja2 & YAML
- Ubuntu Linux (AWS EC2)
- Nginx
- Docker

## Outcome

By the end of Day 71, I replaced flat single-file playbooks with a multi-tier `site.yml` workflow covering web, application, and database hosts on Ubuntu EC2. Running one playbook now provisions Nginx through a custom role, installs Docker via Ansible Galaxy, and writes encrypted database credentials to a locked-down environment file.

Day 71 complete.

#90DaysOfDevOps #TrainWithShubham #Ansible #DevOps #Automation #Linux #AWS #CloudComputing