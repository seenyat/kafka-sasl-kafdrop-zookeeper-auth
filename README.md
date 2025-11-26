# Kafka with SASL/SCRAM-SHA-512 + Kafdrop + Zookeeper

Docker Compose setup for Kafka with proper SASL/SCRAM-SHA-512 authentication and Kafdrop UI behind nginx basic auth.

## Quick Start

```bash
docker compose up -d
```

## Services

| Service | Port | Description |
|---------|------|-------------|
| Kafka | 9093 | External access (host machine) |
| Kafka | 29092 | Docker internal access |
| Kafdrop UI | 9000 | Web UI (behind nginx auth) |
| Zookeeper | 2181 | Kafka metadata |

## Credentials

| User | Password | Purpose |
|------|----------|---------|
| `kafka_admin` | `kafka_admin_password` | Superuser for admin operations |
| `kafdrop_user` | `kafdrop_password` | Kafdrop UI connection to Kafka |
| `app_user` | `app_password` | Application user |
| `admin` | `admin_password` | Kafdrop web UI login |

## Connecting from Host

Use `admin.properties` for CLI tools:

```bash
kafka-topics --bootstrap-server localhost:9093 --command-config admin.properties --list
```

## Key Features

- SCRAM-SHA-512 authentication on all Kafka listeners
- ACL authorizer enabled (`KAFKA_ALLOW_EVERYONE_IF_NO_ACL_FOUND=false`)
- Kafdrop protected by nginx basic auth
- Automatic user/topic/ACL initialization via init containers
