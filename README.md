# projet_simu_soc — Homelab cybersécurité (Vagrant + Ansible)

> **Travail en cours.** Le lab est en **phase 0** : socle d'infrastructure as code avec deux VM. Ce dépôt documente la progression étape par étape.

## Objectif

Construire de A à Z un homelab reproductible pour pratiquer l'administration système, les réseaux et la cybersécurité :

- création et provisionnement des machines par code (**Vagrant** + **Ansible**) ;
- simulation d'un réseau interne segmenté (routage, firewall, DMZ, VLAN, bastion) ;
- journalisation et supervision des alertes en temps réel (SIEM, IDS) ;
- une machine d'attaque Kali pour générer des scénarios et les détecter.

## État actuel

| Élément                                                                       | Statut                                         |
| ----------------------------------------------------------------------------- | ---------------------------------------------- |
| 2 VM Ubuntu 24.04 (`vm1`, `vm2`) via une boucle Ruby dans le Vagrantfile      | Réalisé                                        |
| Réseau interne VirtualBox `lab` (10.10.10.0/24), ping entre VM                | Réalisé                                        |
| Ansible branché comme provisioner Vagrant (inventaire généré automatiquement) | ✅                                              |
| Premier playbook : paquets de base, utilisateur `admin`, clé SSH              | 🔄 en cours de validation (test d'idempotence) |
| Découpage du playbook en rôles                                                | à venir                                        |

## Architecture actuelle

```
            Hôte (Ubuntu, VirtualBox)
              │  127.0.0.1:2222 ──► vm1:22   (NAT, SSH Vagrant/Ansible)
              │  127.0.0.1:2200 ──► vm2:22
   ┌──────────┴──────────┐        ┌─────────────────────┐
   │ vm1                 │        │ vm2                 │
   │ intnet: 10.10.10.11 ├── lab ─┤ intnet: 10.10.10.12 │
   └─────────────────────┘        └─────────────────────┘
```

- **Carte 1 (NAT)** : accès Internet sortant et SSH depuis l'hôte via port forwarding (géré par Vagrant).
- **Carte 2 (réseau interne `lab`)** : liaison entre VM uniquement, l'hôte n'y a pas accès.

## Prérequis

- VirtualBox
- Vagrant
- Ansible, avec la collection `ansible.posix` :
  ```bash
  ansible-galaxy collection install ansible.posix
  ```
- Une clé SSH ed25519 sur l'hôte (`~/.ssh/id_ed25519.pub`), déposée pour l'utilisateur `admin` :
  ```bash
  ssh-keygen -t ed25519
  ```

## Utilisation

```bash
vagrant up                 # crée les VM et lance le provisioning au premier démarrage
vagrant provision          # rejoue uniquement le playbook Ansible
vagrant reload --provision # redémarre puis rejoue le playbook
vagrant ssh vm1            # connexion avec l'utilisateur vagrant
vagrant destroy -f         # supprime les VM
```

Vérifications :

```bash
vagrant ssh vm1 -c "ping -c3 10.10.10.12"            # connectivité interne
ssh -p 2222 -i ~/.ssh/id_ed25519 admin@127.0.0.1     # accès admin par clé
```

## Ce que fait le provisioning (`main.yaml`)

1. Test de connexion (`ping`, message de debug).
2. Installation des paquets de base : `vim`, `curl`, `git`, `htop`, `net-tools`.
3. Création de l'utilisateur `admin` (groupe `sudo`) et autorisation de la clé SSH publique de l'hôte.

## Structure du dépôt

```
.
├── Vagrantfile        # définition des VM, du réseau et du provisioner Ansible
├── main.yaml          # playbook actuel (sera découpé en rôles)
├── ansible.cfg        # configuration Ansible du projet
├── inventory.yaml     # inventaire manuel, pour lancer Ansible hors Vagrant
└── ansible/           # emplacement prévu pour site.yml, group_vars et rôles
```

## Choix de lab et points de sécurité connus

Ces choix sont **volontaires pour un environnement de test** et seront revus lors de l'étape de durcissement :

- `host_key_checking = False` dans `ansible.cfg` : les VM sont détruites et recréées sur les mêmes ports, ce qui ferait échouer la vérification d'empreinte SSH. 
- **sudo sans mot de passe hérité de la box** : la box `bento/ubuntu-24.04` accorde `NOPASSWD` à tout le groupe `sudo`. L'utilisateur `admin` en hérite sans que le playbook l'ait configuré. Problème à traiter dans un futur rôle `hardening`.
- Les clés privées générées par Vagrant (`.vagrant/`) sont exclues du dépôt via `.gitignore`.

## Feuille de route

- [ ] Découper le playbook en rôles (`common`, `users`)
- [ ] Rôle de durcissement SSH / sudo
- [ ] Bastion d'administration
- [ ] Firewall, DMZ, VLAN, émulation de routeurs
- [ ] Architecture cible : Kali (attaque), cible Ubuntu (DVWA / Juice Shop), SIEM Wazuh, IDS Suricata
- [ ] Cartographie du SI (Mercator, guide ANSSI)
