# My-Bio-Website – End-to-End CI/CD Pipeline 🚀

This repository demonstrates a **full real-world DevOps pipeline** using **Jenkins + Docker + Docker Hub + Ansible + k3s (Kubernetes)**.

The goal is simple and practical:

> **Any code change → Docker image build → push to Docker Hub → automatic deployment on a k3s cluster**

No magic. No shortcuts. This is how things are actually done in production.

---

## 🧠 Architecture Overview

```
Developer
   ↓
GitHub (Source Code)
   ↓
Jenkins Pipeline
   ├─ Clean Workspace
   ├─ Clone Repo
   ├─ Build Docker Image
   ├─ Push Image to Docker Hub
   └─ Run Ansible Playbook
           ↓
        k3s Cluster (VM)
           ↓
        Website exposed via NodePort
```

---

## 🛠 Tech Stack

- **GitHub** – Source control
- **Jenkins** – CI/CD Orchestrator
- **Docker** – Image build & packaging
- **Docker Hub** – Image registry
- **Ansible** – Configuration management & deployment
- **k3s** – Lightweight Kubernetes
- **Ubuntu VM** – Deployment target

---

## 📁 Repository Structure

```
.
├── Dockerfile
├── index.html
├── ansible.cfg
├── inventory.ini
├── playbook.yml
└── Jenkinsfile (defined in Jenkins UI or repo)
```

---

## 🔐 Jenkins User & Permissions (IMPORTANT)

Jenkins **does NOT run as your Linux user**.

It runs as:

```
user: jenkins
home: /var/lib/jenkins
```

So Jenkins must have **its own SSH keys, known_hosts file, and permissions**.

### Required setup:

```
/var/lib/jenkins/
├── workspace/
├── .ssh/
│   ├── id_rsa_vm
│   ├── id_rsa_vm.pub
│   └── known_hosts
```

Permissions:

```bash
sudo chown -R jenkins:jenkins /var/lib/jenkins/.ssh
sudo chmod 700 /var/lib/jenkins/.ssh
sudo chmod 600 /var/lib/jenkins/.ssh/id_rsa_vm
```

Add VM to known_hosts **correctly**:

```bash
ssh-keyscan -H <VM_IP> | sudo tee -a /var/lib/jenkins/.ssh/known_hosts > /dev/null
```

---

## 🧪 Ansible Inventory (`inventory.ini`)

```ini
[all]
server01 ansible_host=192.168.1.3 ansible_user=ubuntu ansible_ssh_private_key_file=/var/lib/jenkins/.ssh/id_rsa_vm
```

> ⚠️ Inventory **must exist inside Jenkins workspace**, even if cloned from GitHub.

---

## 📜 Ansible Playbook (`playbook.yml`)

```yaml
---
- hosts: all
  become: true
  tasks:

    - name: Update APT cache
      apt:
        update_cache: yes

    - name: Deploy site on k3s
      ansible.builtin.shell: kubectl create deployment site --image=abdueissa/site || true

    - name: Expose site on NodePort
      ansible.builtin.shell: kubectl expose deployment site --type=NodePort --port=80 || true

    - name: Get NodePort of the site service
      ansible.builtin.shell: kubectl get svc site -o jsonpath='{.spec.ports[0].nodePort}'
      register: site_port

    - name: Show the access URL
      debug:
        msg: "Access your site at: http://{{ ansible_host }}:{{ site_port.stdout }}"
```

---

## 🐳 Docker Hub Configuration

- Docker Hub Username: **abdueissa**
- Repository: **abdueissa/site**

### Jenkins Credentials

Stored securely in Jenkins:

- **ID**: `dockerhub-creds`
- **Type**: Username & Password
- **Password**: Docker Hub **Access Token** (NOT your real password)

> ❌ Never hardcode Docker credentials in pipelines

---

## ⚙️ Jenkins Pipeline (Clean & Simple)

```groovy
pipeline {
    agent any

    environment {
        IMAGE_NAME = "abdueissa/site"
        IMAGE_TAG  = "latest"
    }

    stages {

        stage('Clean Workspace') {
            steps {
                cleanWs()
            }
        }

        stage('Clone Repo') {
            steps {
                git branch: 'main', url: 'https://github.com/AbdullrahmanEissa/My-Bio-Website.git'
            }
        }

        stage('Build Docker Image') {
            steps {
                sh "docker build -t ${IMAGE_NAME}:${IMAGE_TAG} ."
            }
        }

        stage('Push Image to Docker Hub') {
            steps {
                withCredentials([usernamePassword(
                    credentialsId: 'dockerhub-creds',
                    usernameVariable: 'DOCKER_USER',
                    passwordVariable: 'DOCKER_PASS'
                )]) {
                    sh '''
                        echo "$DOCKER_PASS" | docker login -u "$DOCKER_USER" --password-stdin
                        docker push ${IMAGE_NAME}:${IMAGE_TAG}
                    '''
                }
            }
        }

        stage('Deploy with Ansible (k3s)') {
            steps {
                sh 'ansible-playbook -i inventory.ini playbook.yml'
            }
        }
    }

    post {
        success {
            echo '✅ PIPELINE SUCCESS'
        }
        failure {
            echo '❌ PIPELINE FAILED'
        }
    }
}
```

---

## 🧩 Common Issues & Fixes

### ❌ Docker permission denied

```
permission denied while trying to connect to the Docker daemon socket
```

✅ Fix:

```bash
sudo usermod -aG docker jenkins
sudo systemctl restart jenkins
```

---

### ❌ Ansible works with sudo but not Jenkins

Reason:

- Jenkins has **its own SSH identity**
- Inventory path or SSH key path incorrect

Fix:

- Inventory inside Jenkins workspace
- Correct SSH key path
- Proper permissions

---

## 🌍 Final Result

After a successful pipeline run:

```
Access your site at: http://192.168.1.3:<NodePort>
```

The site is:
- Built automatically
- Pushed to Docker Hub
- Deployed on Kubernetes
- Exposed via NodePort

---

## 📈 Skill Level Assessment

This project demonstrates **real DevOps engineer skills**:

✅ CI/CD pipelines
✅ Secure credentials handling
✅ Docker image lifecycle
✅ Infrastructure automation
✅ Kubernetes deployment

👉 This is **Junior → Mid DevOps level**, and **absolutely interview-ready**.

---

## 🧠 Final Note

This repo is not a tutorial toy.

It’s a **working production-style pipeline**.

If you understand every step here — you’re officially playing in the real DevOps league 🏆

---

**Author:** Abdullrahman Eissa
