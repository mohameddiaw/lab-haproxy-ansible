# Lab — High-Availability Web Infrastructure with Ansible & HAProxy
# Lab — Infrastructure Web Haute Disponibilité avec Ansible & HAProxy

![Infrastructure](https://img.shields.io/badge/Ansible-Automation-red?logo=ansible)
![HAProxy](https://img.shields.io/badge/HAProxy-Load%20Balancer-blue)
![RHEL](https://img.shields.io/badge/OS-RHEL%20%2F%20CentOS-green?logo=redhat)
![SSH](https://img.shields.io/badge/Security-SSH%20Hardened-orange)

---

## 🇬🇧 English

### Overview

This lab demonstrates the automated deployment of a high-availability web infrastructure using **Ansible** as the orchestration engine and **HAProxy** as the load balancer. The architecture is designed for high-traffic web environments and follows production-grade security practices.

This project was built as part of the **Administrateur d'Infrastructures Sécurisées (Level 6)** training program.

---

### Architecture

```
                        +-------------------+
                        |   Ansible Server   |
                        |   (Control Node)   |
                        +--------+----------+
                                 |
                          SSH (key-based)
                                 |
               +-----------------+-----------------+
               |                                   |
     +---------+--------+               +----------+--------+
     |   HAProxy #1      |               |   HAProxy #2      |
     |  (Load Balancer)  |               |  (Load Balancer)  |
     |   Port 80 / 8080  |               |   Port 80 / 8080  |
     +---------+---------+               +----------+--------+
               |                                    |
     +---------+------------------------------------+--------+
               |                                    |
     +---------+--------+               +-----------+-------+
     |   Web Server #1   |               |   Web Server #2   |
     |  192.168.233.104  |               |  192.168.233.105  |
     +-------------------+               +-------------------+
```

**Components:**
- 1x Ansible control node (RHEL/CentOS)
- 1–2x HAProxy load balancer(s) with round-robin algorithm
- 2x Web servers (backend pool)
- SSH key-based authentication throughout
- HAProxy monitoring dashboard (port 8080)

---

### Key Features

- **Full automation** — all services deployed via Ansible playbooks (YAML)
- **Load balancing** — HAProxy with round-robin algorithm and health checks
- **SSH hardening** — key-based auth, root account disabled, dedicated service users
- **Monitoring** — built-in HAProxy stats dashboard on port 8080
- **Logging** — rsyslog integration for HAProxy event tracking
- **Scalable** — architecture supports 1 or 2 HAProxy nodes for redundancy

---

### Prerequisites

| Component | Description |
|-----------|-------------|
| OS | RHEL / CentOS (all nodes) |
| Ansible | Installed on control node |
| SSH | Key-based access configured between all nodes |
| Network | All servers reachable on the internal network |

---

### Deployment Steps

**1. Generate SSH key pair on Ansible control node**
```bash
ssh-keygen
# Store key in /home/<user>/.ssh/id_rsa
```

**2. Copy SSH key to HAProxy server(s)**
```bash
ssh-copy-id haproxy@<haproxy-ip>
```

**3. Create dedicated HAProxy user on load balancer**
```bash
adduser haproxy
passwd haproxy
```

**4. Update package lists and install HAProxy**
```bash
yum update -y
yum install haproxy -y
```

**5. Backup original config and deploy custom configuration**
```bash
mv /etc/haproxy/haproxy.cfg /etc/haproxy/haproxy.cfg.orig
sudo vi /etc/haproxy/haproxy.cfg
```

**6. Configure rsyslog for HAProxy logging**
```bash
# Create /etc/rsyslog.d/haproxy.conf
# Restart rsyslog and haproxy services
systemctl restart rsyslog
systemctl restart haproxy
```

**7. Run Ansible playbook**
```bash
ansible-playbook -i inventory/hosts deploy-infra.yml
```

---

### HAProxy Configuration Highlights

```
frontend main
    bind *:80
    default_backend app-main

backend app-main
    balance roundrobin
    option httpchk HEAD / HTTP/1.1\r\nHost:\ localhost
    server web1 192.168.233.104:80 check
    server web2 192.168.233.105:80 check

listen haproxy-monitoring *:8080
    stats enable
    stats uri /stats
    stats refresh 5s
```

---

### Security Practices Applied

- Root SSH login disabled on all nodes
- SSH key-based authentication only (no password auth)
- Dedicated non-privileged service user for HAProxy
- HAProxy monitoring dashboard protected with credentials
- rsyslog configured for audit trail

---

### Skills Demonstrated

`Ansible` `HAProxy` `RHEL/CentOS` `SSH Hardening` `Load Balancing` `Infrastructure as Code` `YAML` `rsyslog` `Linux Administration` `Web Infrastructure`

---

## 🇫🇷 Français

### Présentation

Ce lab illustre le déploiement automatisé d'une infrastructure web haute disponibilité avec **Ansible** comme moteur d'orchestration et **HAProxy** comme répartiteur de charge. L'architecture cible les environnements web à fort trafic et applique des pratiques de sécurité conformes aux standards professionnels.

Ce projet a été réalisé dans le cadre de la formation **Administrateur d'Infrastructures Sécurisées (Niveau 6)**.

---

### Architecture

```
                        +-------------------+
                        |  Serveur Ansible   |
                        |  (Nœud de contrôle)|
                        +--------+----------+
                                 |
                          SSH (par clé)
                                 |
               +-----------------+-----------------+
               |                                   |
     +---------+--------+               +----------+--------+
     |   HAProxy #1      |               |   HAProxy #2      |
     | (Répartiteur)     |               | (Répartiteur)     |
     |  Port 80 / 8080   |               |  Port 80 / 8080   |
     +---------+---------+               +----------+--------+
               |                                    |
     +---------+------------------------------------+--------+
               |                                    |
     +---------+--------+               +-----------+-------+
     | Serveur Web #1    |               | Serveur Web #2    |
     |  192.168.233.104  |               |  192.168.233.105  |
     +-------------------+               +-------------------+
```

**Composants :**
- 1 nœud de contrôle Ansible (RHEL/CentOS)
- 1 à 2 répartiteurs HAProxy (algorithme round-robin)
- 2 serveurs web (pool backend)
- Authentification SSH par clé sur tous les nœuds
- Tableau de bord de monitoring HAProxy (port 8080)

---

### Fonctionnalités principales

- **Automatisation complète** — tous les services déployés via playbooks Ansible (YAML)
- **Répartition de charge** — HAProxy avec algorithme round-robin et health checks
- **Sécurisation SSH** — authentification par clé, compte root désactivé, utilisateurs dédiés
- **Monitoring** — tableau de bord HAProxy sur le port 8080
- **Journalisation** — intégration rsyslog pour le suivi des événements HAProxy
- **Scalabilité** — architecture compatible 1 ou 2 nœuds HAProxy pour la redondance

---

### Prérequis

| Composant | Description |
|-----------|-------------|
| Système | RHEL / CentOS (tous les nœuds) |
| Ansible | Installé sur le nœud de contrôle |
| SSH | Accès par clé configuré entre tous les nœuds |
| Réseau | Tous les serveurs joignables sur le réseau interne |

---

### Compétences démontrées

`Ansible` `HAProxy` `RHEL/CentOS` `Sécurisation SSH` `Répartition de charge` `Infrastructure as Code` `YAML` `rsyslog` `Administration Linux` `Infrastructure Web`

---

## Author / Auteur

**Mohamed Diaw**
Network & Automation Engineer | IT Infrastructure Specialist
Accessibility: NVDA · JAWS · VoiceOver · TalkBack · Orca · Windows Narrator

[![LinkedIn](https://img.shields.io/badge/LinkedIn-Connect-blue?logo=linkedin)](https://linkedin.com/in/mohameddiaw)
[![GitHub](https://img.shields.io/badge/GitHub-mohameddiaw-black?logo=github)](https://github.com/mohameddiaw)
