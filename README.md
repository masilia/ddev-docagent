[![add-on registry](https://img.shields.io/badge/DDEV-Add--on_Registry-blue)](https://addons.ddev.com)
[![tests](https://github.com/masilia/ddev-docagent/actions/workflows/tests.yml/badge.svg?branch=main)](https://github.com/masilia/ddev-docagent/actions/workflows/tests.yml?query=branch%3Amain)
[![last commit](https://img.shields.io/github/last-commit/masilia/ddev-docagent)](https://github.com/masilia/ddev-docagent/commits)
[![release](https://img.shields.io/github/v/release/masilia/ddev-docagent)](https://github.com/masilia/ddev-docagent/releases/latest)

# DDEV Docagent

## Overview

This add-on integrates Docagent into your [DDEV](https://ddev.com/) project.

## Installation

```bash
ddev add-on get masilia/ddev-docagent
ddev restart
```

After installation, make sure to commit the `.ddev` directory to version control.

## Usage

| Command | Description |
| ------- | ----------- |
| `ddev describe` | View service status and used ports for Docagent |
| `ddev logs -s docagent` | Check Docagent logs |

## Advanced Customization

To change the Docker image:

```bash
ddev dotenv set .ddev/.env.docagent --docagent-docker-image="ddev/ddev-utilities:latest"
ddev add-on get masilia/ddev-docagent
ddev restart
```

Make sure to commit the `.ddev/.env.docagent` file to version control.

All customization options (use with caution):

| Variable | Flag | Default |
| -------- | ---- | ------- |
| `DOCAGENT_DOCKER_IMAGE` | `--docagent-docker-image` | `ddev/ddev-utilities:latest` |

## Credits

**Contributed and maintained by [@masilia](https://github.com/masilia)**
