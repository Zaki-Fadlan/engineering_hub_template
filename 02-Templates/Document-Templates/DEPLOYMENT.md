# Deployment Guide

## Overview
Instructions for deploying the application to various environments (Staging, Production).

## Prerequisites
- Docker / Docker Compose
- VPN Access (if applicable)
- SSH Key

## Staging Deployment
1. SSH into the staging server.
2. Pull the latest code: `git pull origin staging`
3. Build containers: `docker-compose build`
4. Restart services: `docker-compose up -d`

## Production Deployment
⚠️ **Approval Required**
1. Ensure all tests verify pass in CI/CD pipeline.
2. SSH into production server.
3. Run deployment script: `./deploy.sh`

## Rollback Plan
If deployment fails:
1. Revert docker image tag to previous version.
2. Run `docker-compose up -d`.
