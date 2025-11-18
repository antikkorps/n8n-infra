# Infrastructure n8n (Self-Hosted)

Ce dépôt contient la configuration Infrastructure as Code (IaC) pour déployer n8n avec une base de données PostgreSQL via Docker Compose.

## 📋 Pré-requis

- Docker & Docker Compose installés sur le serveur.
- Un nom de domaine pointant vers le serveur (si accès externe).
- Un reverse proxy (Traefik/Nginx) si le port 5678 n'est pas exposé directement ou pour gérer le SSL (recommandé).

## 🚀 Installation Initiale

1.  **Cloner le dépôt :**

    ```bash
    git clone git@github.com:ton-org/n8n-infra.git
    cd n8n-infra
    ```

2.  **Configurer l'environnement :**
    Copiez le fichier d'exemple et éditez les valeurs.

    ```bash
    cp .env.example .env
    nano .env
    ```

    > ⚠️ **IMPORTANT :** Générez une `N8N_ENCRYPTION_KEY` unique. Si vous perdez cette clé, tous les identifiants (Credentials) stockés dans n8n seront perdus.
    > Commande pour générer une clé : `openssl rand -hex 24`

3.  **Lancer la stack :**

    ```bash
    docker-compose up -d
    ```

4.  **Accès :**
    - L'interface est accessible sur `http://votre-ip:5678` (ou votre domaine configuré).
    - Utilisez les identifiants définis dans `N8N_BASIC_AUTH_USER`.

## 🔄 Mettre à jour n8n

Pas besoin de tout réinstaller. Pour mettre à jour vers la dernière version stable :

```bash
# 1. Télécharger la dernière image Docker
docker-compose pull

# 2. Recréer les conteneurs (la DB n'est pas effacée, c'est un volume)
docker-compose up -d
```
