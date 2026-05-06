# Windows Containerized Deployment (3 Go) - Remote SSH Deployment

## Go 1: Prepare Windows Host

Prerequisites on Windows target machine (192.168.27.202):
- Docker Desktop installed and running
- OpenSSH Server installed & enabled (port 22 open)
- PowerShell available
- User credentials: `user` / `1234` (or adjust in inventory)

**Test SSH access from controller:**
```bash
ssh user@192.168.27.202
```

## Go 2: Wire Deployment Playbooks

Entry point:
- `playbooks/main.yml`

Inventory file:
- `inventory/inventory.ini` (targets 192.168.27.202 over SSH)

All playbooks use PowerShell remotely via SSH connection.

## Go 3: Execute Deployment via Ansible in Docker

Run from PowerShell:

```powershell
docker run --rm -it `
  -v "D:\Document\KT\KT_Chirag\Ansible\arc\Deployment\Ansible\KT\ansible-windows-containerized:/ansible" `
  willhallonline/ansible:latest-ubuntu `
  ansible-playbook -i /ansible/inventory/inventory.ini /ansible/playbooks/main.yml --check
```

**Test connectivity first:**
```powershell
docker run --rm -it `
  -v "D:\Document\KT\KT_Chirag\Ansible\arc\Deployment\Ansible\KT\ansible-windows-containerized:/ansible" `
  willhallonline/ansible:latest-ubuntu `
  ansible windows -i /ansible/inventory/inventory.ini -m win_ping
```

**Without --check to actually deploy:**
```powershell
docker run --rm -it `
  -v "D:\Document\KT\KT_Chirag\Ansible\arc\Deployment\Ansible\KT\ansible-windows-containerized:/ansible" `
  willhallonline/ansible:latest-ubuntu `
  ansible-playbook -i /ansible/inventory/inventory.ini /ansible/playbooks/main.yml
```
