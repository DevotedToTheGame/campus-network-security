# Enterprise Campus Network Security & Application Defense

**Author:** Taiwo Ajose

## Overview

This project implements a secure campus network using Containerlab, Docker, iptables and ModSecurity. The network separates Student, Faculty, IT Admin and Services subnets while enforcing network and application security policies.

## Prerequisites

- Linux
- Docker
- Containerlab
- Internet connection
- Sudo privileges

## Build Docker Images

```bash
docker build -t custom-juiceshop:latest ./images/juiceshop
docker build -t custom-waf:latest ./images/modsec
```

## Deploy Network

```bash
sudo clab deploy -t lab.clab.yml
```


