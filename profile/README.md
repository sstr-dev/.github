## Welcome to sstr-dev

The code, configuration, and experiments behind my homelab and self-hosted
platform: infrastructure as code, GitOps, containers, automation, and the
tooling to run and evolve a real setup over time.

Built for my own use first, written so others can learn from it, reuse it, or
adapt it.

> **Where things live:** some repositories are developed here on GitHub
> (e.g. `infrastructure`, `containers`), others on my Forgejo at
> [code.sstr.dev/sstr-dev](https://code.sstr.dev/sstr-dev). Forgejo projects
> marked _mirror_ have a read-only copy here, updated on every push.

---

## Featured: Modular App

**[Modular App](https://code.sstr.dev/sstr-dev/modular-app)** — a modular,
self-hosted platform for home labs and personal infrastructure
([GitHub mirror](https://github.com/sstr-dev/modular-app)):

- **3D print farm:** live monitoring, print control, files, cameras, filament
  inventory with Spoolman/FilaMan, NFC tags, production queues, and per-print
  costs with Home Assistant energy measurement.
- **Assets and CMDB:** devices, licenses, consumables, contracts, services and
  their dependencies as a graph; linked to NetBox, Wazuh (software and
  vulnerabilities), and Paperless-ngx.
- **Devices:** ESP32 spool stations with NFC and over-the-air firmware updates
  built by CI.
- **Platform:** plugins (installable from a
  [catalog](https://github.com/sstr-dev/modular-app-plugins)), event rules,
  webhooks, jobs, notifications, OIDC, API keys, and audit logs. FastAPI and
  React, MIT licensed.
---

## Projects

| Project | Where | Description |
|---|---|---|
| [`modular-app`](https://code.sstr.dev/sstr-dev/modular-app) | Forgejo · [mirror](https://github.com/sstr-dev/modular-app) | Self-hosted platform: print farm, assets and CMDB, devices, automation |
| [`modular-app-plugins`](https://code.sstr.dev/sstr-dev/modular-app-plugins) | Forgejo · [mirror](https://github.com/sstr-dev/modular-app-plugins) | Plugins and the plugin catalog for Modular App |
| [`infrastructure`](https://github.com/sstr-dev/infrastructure) | GitHub | Homelab and platform infrastructure: Talos, Flux, OpenTofu/Terraform, Ansible |
| [`containers`](https://github.com/sstr-dev/containers) | GitHub | Container images and app builds used across my setup |
| [`renovate-config`](https://github.com/sstr-dev/renovate-config) | GitHub | Shared Renovate presets for my repositories and tooling |
| [`3d-printer-toolkit`](https://code.sstr.dev/sstr-dev/3d-printer-toolkit) | Forgejo · [mirror](https://github.com/sstr-dev/3d-printer-toolkit) | Shell toolkit for 3D printer maintenance, configuration, macros, and Git backups |
| [`stack-backup`](https://code.sstr.dev/sstr-dev/stack-backup) | Forgejo | Backup workflows for homelab services and container stacks |
| [`CRD-catalog`](https://code.sstr.dev/sstr-dev/CRD-catalog) | Forgejo | Archive of Kubernetes CRDs extracted from my cluster |
| [`esphome`](https://code.sstr.dev/sstr-dev/esphome) | Forgejo | ESPHome configurations for my devices |

---

## Themes

- self-hosting and homelab operations
- GitOps and infrastructure as code
- containers and automation
- 3D printing and smart home
- practical setups over polished marketing

I like systems that are understandable, rebuildable, and easy to change without
starting from scratch.

---

## Reuse and feedback

The org is mainly personal, but the public repositories are here to be useful:
borrow configs and ideas and fork things for your own homelab. Questions,
ideas, and reports of what is unclear or broken are welcome in
[Discussions](https://github.com/sstr-dev/community/discussions).

If something here saves you a few hours of trial and error, that is already a
win.

---

## Links

- Repositories [on GitHub](https://github.com/sstr-dev?tab=repositories) ·
  [on Forgejo](https://code.sstr.dev/sstr-dev)
- Packages: [container images on GitHub](https://github.com/sstr-dev?tab=packages&repo_name=containers) ·
  [Forgejo packages](https://code.sstr.dev/sstr-dev/-/packages) (Modular App
  images, station firmware, plugins) ·
  [plugin releases on GitHub](https://github.com/sstr-dev/modular-app-plugins/releases)
- [sstr.dev](https://sstr.dev)
- Tools I build on: [FluxCD](https://fluxcd.io/) ·
  [OpenTofu](https://opentofu.org/) · [Ansible](https://www.ansible.com/) ·
  [Home Assistant](https://www.home-assistant.io/) ·
  [Klipper](https://www.klipper3d.org/) · [Renovate](https://docs.renovatebot.com/)

Unless noted otherwise, projects here are MIT licensed.
