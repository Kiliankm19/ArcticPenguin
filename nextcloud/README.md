# ☁️ Nextcloud
## About Nextcloud

Nextcloud is a self-hosted file storage and sharing platform. It enables file synchronization, secure sharing, calendar and contacts management, as well as real-time collaboration. With its extensible app ecosystem and strong focus on privacy, Nextcloud provides full control over personal and professional data.

## Features

| | |
|---|---|
| File synchronization and sharing | Collaborative document editing |
| End-to-end encryption | Two-factor authentication |
| Mail, calendar and contacts | Extensive application ecosystem |
| Chat and video calls | File versioning |

## Installation with Docker

The configuration we prepared is based on the official Docker image. We added LDAP support to this image and published it on Docker Hub. Docker Compose uses this image to start the container with local configuration for Nextcloud and Apache with SSL enabled.

Password configuration and database selection are performed after Nextcloud startup, although these parameters can also be defined in configuration files.