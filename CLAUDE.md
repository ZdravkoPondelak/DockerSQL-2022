# CLAUDE.md

This file provides guidance to Claude Code (claude.ai/code) when working with code in this repository.

## Repository Overview

This repository contains a Dockerfile for building a Microsoft SQL Server 2022 image on Ubuntu 22.04 (jammy).

## Docker Commands

**Build the image:**
```bash
docker build -t mssql-2022 .
```

**Run a container:**
```bash
docker run -e MSSQL_SA_PASSWORD='<StrongPassword>' -p 1433:1433 mssql-2022
```

**Connect with sqlcmd (inside container):**
```bash
/opt/mssql-tools*/bin/sqlcmd -S localhost -U sa -P "${MSSQL_SA_PASSWORD}" -Q "SELECT @@VERSION"
```

## Architecture

The Dockerfile uses a single-layer `RUN` pattern to minimize image size:
1. Install prerequisites (curl, apt-transport-https, gnupg, ca-certificates)
2. Add Microsoft GPG key to `/usr/share/keyrings/microsoft.gpg`
3. Register the Microsoft apt repository for SQL Server 2022 (`ubuntu/22.04/mssql-server-2022 jammy`)
4. Install `mssql-server` and `mssql-server-fts` (Full-Text Search)
5. Clean up apt cache

**Runtime requirements:**
- `MSSQL_SA_PASSWORD` must be set as an environment variable at `docker run` time (not baked into the image)
- `ACCEPT_EULA=Y` and `DEBIAN_FRONTEND=noninteractive` are set at build time
- Port 1433 is exposed; health check uses `sqlcmd SELECT 1` (30s interval, 30s start period)
- Architecture is locked to `amd64` via `FROM amd64/ubuntu:22.04`
