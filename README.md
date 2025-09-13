# Dockerized Local Development Environment (DNMP)

A flexible Docker-based development environment for PHP applications. This setup includes a variety of services, making it easy to get a full-featured environment running quickly.

## Overview

This project provides a convenient way to run a local development environment using Docker Compose. It's pre-configured with Nginx, multiple PHP versions, MySQL, Redis, and other useful tools. The environment is designed to be easily customizable.

## Services

The following services are included in this environment:

| Service | Description | Exposed Ports |
| :--- | :--- | :--- |
| `nginx` | Nginx web server (`stable-alpine-perl` image). | `80`, `8080`, `443` |
| `mysql` | MySQL 5.7 database server. | `3306` |
| `redis` | Redis 6.0 in-memory data store. | `6379` |
| `swoole` | PHP with Swoole extension (`gnfy/swoole-fpm:1.1` image). | `9000`, `9501`, `9502` |
| `tm-php`| PHP-FPM 7.0.33 (`gnfy/tm-php:1.1` image). | `9001` |
| `consul`| Consul for service discovery and configuration. | `8500` |

The `docker-compose.yml` also includes commented-out configurations for `grpc-skeleton` and `zipkin` for distributed tracing, which can be enabled if needed.

## Prerequisites

Before you begin, ensure you have the following installed on your system:

*   [Docker](https://docs.docker.com/get-docker/)
*   [Docker Compose](https://docs.docker.com/compose/install/)

## Getting Started

1.  **Clone the repository:**
    ```bash
    git clone <repository-url>
    cd <repository-directory>
    ```

2.  **Create the application code directory:**
    This environment is configured to serve files from a `wwwroot` directory located *outside* of the project folder. Create this directory:
    ```bash
    mkdir ../wwwroot
    ```
    You can place your PHP applications or any web files inside `../wwwroot`. For example, you can create an `index.php` file for testing:
    ```php
    // ../wwwroot/index.php
    <?php phpinfo(); ?>
    ```

3.  **Start the environment:**
    Run the following command to build and start all the services in the background:
    ```bash
    docker-compose up -d
    ```

4.  **Access your application:**
    You should now be able to access your application by navigating to `http://localhost` in your web browser. The Consul UI is available at `http://localhost:8500`.

## Configuration

### Nginx

*   **Configuration files:** Nginx configurations are located in the `nginx/conf.d` directory. You can add or modify server block configurations here.
*   **Web Root:** The default web root is set to `/wwwroot`, which is mapped to the `../wwwroot` directory on your host machine.
*   **Logs:** Nginx logs are stored in the `logs/nginx` directory.

### MySQL

*   **Version:** 5.7
*   **Host:** `php-mysql-5-7` (service name from within Docker) or `localhost` (from host machine).
*   **Port:** `3306`
*   **Root Password:** `root`
*   **Data:** MySQL data is persisted in a Docker volume, so your data will be saved across restarts.

### Redis

*   **Host:** `redis` (from within Docker) or `localhost` (from host machine).
*   **Port:** `6379`
*   **Configuration:** The Redis configuration file is `redis/redis.conf`.

### PHP

This environment includes two PHP services:

1.  **`swoole`**: A PHP service with the Swoole extension installed. It listens on port `9000`.
2.  **`tm-php`**: A PHP 7.0.33 FPM service. It listens on port `9001`.

You can configure Nginx to forward PHP requests to the appropriate service based on your needs.

*   **PHP Configuration:** `php.ini` files can be found in the `php/` and `php7.0.33/` directories.
*   **Logs:** PHP logs are located in `logs/php` and `logs/php7.0.33`.

## Directory Structure

```
.
├── gRPC/             # gRPC service configuration
├── mysql/            # MySQL configuration
├── nginx/            # Nginx configuration
├── php/              # General PHP configuration
├── php7.0.33/        # PHP 7.0.33 specific configuration
├── redis/            # Redis configuration
├── swoole/           # Swoole service configuration
├── docker-compose.yml # Main Docker Compose file
└── README.md         # This file
```

## Stopping the Environment

To stop all running services, use the following command:
```bash
docker-compose down
```

To stop and remove all volumes (this will delete your MySQL data), use:
```bash
docker-compose down -v
```
