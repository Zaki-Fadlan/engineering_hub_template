# Server Access Inventory 
**Last Updated:** 2026-02-18
**Security Notice:** Jangan tulis password di file ini! Gunakan Password Manager (Bitwarden/KeePass). 
 
## 1. Production Server (Cloud/VPS) 
| Server Name | IP Address | User | Port | Method | Key/Auth Location | 
| :--- | :--- | :--- | :--- | :--- | :--- | 
| ClickHouse Node 1 | 103.x.x.x | ubuntu | 2222 | SSH Key | `Onedrive/Keys/prod-key.pem` | 
| Kafka Broker | 103.x.x.y | root | 22 | SSH Key | `Onedrive/Keys/prod-key.pem` | 
 
## 2. On-Premise / Edge Gateway 
| Location | Local IP | WAN IP | User | Method | Notes | 
| :--- | :--- | :--- | :--- | :--- | :--- | 
| Site Pabrik A | 192.168.1.50 | 202.x.x.x | pi | SSH/VNC | Harus connect VPN dulu | 
| Site Bendungan B | 192.168.8.1 | - | admin | Web HTTP | Modem GSM (IP Dinamis) |
