# Troubleshooting Guide

## Common Issues

### 1. High CPU / Memory Usage
- **Check**: `top` or `htop`
- **Action**: Identify process using resources. Check logs for loops or memory leaks.

### 2. Service Unavailable (502/503)
- **Check**: Application logs, Load Balancer status.
- **Action**: Restart service `systemctl restart myservice`, check upstream connection.

### 3. Disk Full
- **Check**: `df -h`
- **Action**: Clean up logs (`/var/log`), docker prune (`docker system prune`).

## Debugging Workflow
1. Can you reproduce it?
2. What changed recently? (Deployments, Config changes)
3. Check the logs!
4. Isolate the component.
