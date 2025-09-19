# Ansible Nginx Deployment (Ad-hoc Commands)

This project demonstrates how to deploy a static web application using **Ansible ad-hoc commands** on multiple AWS EC2 target nodes.

---

## 🔧 Prerequisites
- Control node (Linux / WSL / Ubuntu)
- Ansible installed
- SSH key for AWS EC2 instances stored in `~/.ssh/mykey.pem`
- Target nodes: Ubuntu EC2 instances with port 22 (SSH) and 80 (HTTP) allowed in **Security Groups**

---

## 📂 Inventory File
`inventory.ini`
```ini
[webservers]
13.201.xxx.xxx ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/mykey.pem
13.233.xxx.xxx ansible_user=ubuntu ansible_ssh_private_key_file=~/.ssh/mykey.pem



⚙️ Steps
1. Test connection to target nodes
ansible -i inventory.ini all -m ping

2. Install Nginx on target nodes
ansible all -i inventory.ini -m apt -a "name=nginx state=present update_cache=yes" --become

3. Remove default Nginx web files
ansible all -i inventory.ini -m file -a "path=/var/www/html/index.html state=absent" --become

4. Copy static app from control → target servers
ansible all -i inventory.ini -m synchronize -a "src=/mnt/c/users/mosri/Devops/Dashboard-app/ dest=/var/www/html/ recursive=yes" --become


Note: For newer Ansible versions, replace synchronize with copy.

5. Restart Nginx service
ansible all -i inventory.ini -m service -a "name=nginx state=restarted" --become

6. Verify deployment

Open browser → http://<Public-IP>

If not working, ensure inbound rules allow port 80 in EC2 Security Group.

✅ Outcome

Static app deployed automatically to multiple EC2 instances

Zero manual SSH login required

Infrastructure managed using Ansible ad-hoc commands



Notes

Use .ssh/ for keys (standard practice).

This is a beginner-friendly project, real-world deployments usually use Ansible Playbooks + CI/CD (Jenkins/GitHub Actions).