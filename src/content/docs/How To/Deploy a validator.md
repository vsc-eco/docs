---
title: Run a validator node
sidebar:
  order: 9
---

This repository hosts the Docker Compose file necessary for deploying the Magi node.


## Prerequisites

Requirements:
- Hive account (100HP minimum for RCs)
- 2000 Hive bonded to your Magi node (required for participating in consensus)
- Technical knowledge of using a command line interface
- Docker and docker-compose installed. Please see [https://docs.docker.com/get-docker/](https://docs.docker.com/get-docker/) for installation guide for docker. 

System requirements are very low, in the future requirements will rise as network usage incrases.

System requirements:
- Raspberry pi 4 or better
- 4 cores, 8GB ram or better

## Setup

1. Install [Docker](https://docs.docker.com/get-docker/) and [Docker compose v2](https://docs.docker.com/compose/install/).
2. `git clone https://github.com/vsc-eco/vsc-deployment` Clone this repository as a normal user (not root/admin) to a desired location. It's crucial to ensure the Docker user has write permissions in the directory where you plan to initiate the Docker Compose file.
3. `docker compose run init` Initialize the configuration files
4. Edit the config file located at `./data/config/identityConfig.json` and be sure to add in your Hive username and active key
5. `docker compose up -d` Start the Docker containers. This will add a GraphQL server on port 8080, a MongoDB instance on port 27021, and a libp2p connection on port 10720.

## Starting Up

To launch the node, execute `docker compose up -d` from the command line (or `docker-compose up -d` depending on your docker compose version).

For real-time log observation, use `docker logs go-vsc-node -f`.

## Maintenance

You update the node yourself. We announce every new version on [discord](http://discord.gg/yvGXZsQTU6) and [twitter](https://twitter.com/vsc_eco). Please update soon after that, because the network can only switch to a new version when enough nodes run it. In your `vsc-deployment` folder, run:

```sh
docker compose up -d
```

This downloads the newest node image and, if there is a new one, restarts the node on it. If the announcement says that the `vsc-deployment` repository changed too, run `git pull` first.

Automatic updates are off by default. Keep them off on a mainnet node: that server holds a share of the bridge keys, and an automatic update runs whatever was published last.

