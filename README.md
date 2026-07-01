# RabbitMQ Exporter Snap

[![Pull Request](https://github.com/canonical/rabbitmq-exporter-snap/actions/workflows/pull-request.yaml/badge.svg)](https://github.com/canonical/rabbitmq-exporter-snap/actions/workflows/pull-request.yaml)
[![Release Snap](https://github.com/canonical/rabbitmq-exporter-snap/actions/workflows/release.yaml/badge.svg)](https://github.com/canonical/rabbitmq-exporter-snap/actions/workflows/release.yaml)

A snap package for [Prometheus RabbitMQ Exporter](https://github.com/kbudde/rabbitmq_exporter).

## Overview

The RabbitMQ Exporter exposes RabbitMQ metrics to Prometheus by querying
the RabbitMQ management API.

### Default Ports

| Port | Protocol | Description |
|------|----------|-------------|
| 9419 | TCP | Prometheus metrics endpoint |

## Installation

```bash
sudo snap install rabbitmq-exporter
```

## Usage

### Running as a Service (Daemon)

The snap includes a daemon service that is disabled by default. To enable and start it:

```bash
sudo snap start --enable rabbitmq-exporter
```

To stop the service:

```bash
sudo snap stop rabbitmq-exporter
```

## Configuration

### Port Configuration

```bash
# Change the Prometheus metrics endpoint port (default: 9419)
sudo snap set rabbitmq-exporter web.listen-port=9420

# Restart to apply changes
sudo snap restart rabbitmq-exporter
```

### RabbitMQ Connection

```bash
# Set the RabbitMQ management API URL (default: http://guest:guest@localhost:15672)
sudo snap set rabbitmq-exporter rabbit.url=http://user:password@localhost:15672

# Restart to apply changes
sudo snap restart rabbitmq-exporter
```

To view current configuration:

```bash
sudo snap get rabbitmq-exporter
```

## Development

This snap follows the [Canonical Observability snaps blueprint](https://github.com/canonical/observability/tree/main/blueprints/snaps).

### Prerequisites

- `snapcraft`
- `just`
- `yq`
- `gh` (GitHub CLI)

### Common Commands

```bash
# Build the snap locally
just pack

# Run tests
just test

# Update to latest upstream version
just update kbudde/rabbitmq_exporter

# Fetch latest centralized files from canonical/observability
just refresh
```

## License

Apache License 2.0
