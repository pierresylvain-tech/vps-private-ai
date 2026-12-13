# Assistant IA Privé sur VPS Linux (Ollama + Open WebUI + Caddy)

Déploiement complet et sécurisé d'une instance **Open WebUI** connectée à **Ollama** en local sur un VPS Ubuntu 24.04, exposée en HTTPS automatique via le reverse proxy **Caddy**.

**Tutoriel vidéo complet :** [Lien vers ta vidéo YouTube]  
**Prérequis (Infrastructure de base + Caddy) :** [vps-linux-setup](https://github.com/TON-PSEUDO/vps-linux-setup)

---

## Architecture

* **Ollama** : Moteur d'exécution des modèles de langage (LLM) isolé sur le réseau interne Docker (`vps-linux-setup_web_net`), sans aucun port exposé publiquement.
* **Open WebUI** : Interface web moderne (type ChatGPT) avec gestion d'utilisateurs, historique privé et analyse de documents (RAG).
* **Caddy** : Génération automatique du certificat SSL Let's Encrypt et routage HTTPS vers `ia.votredomaine.fr`.

---

## Prérequis sur le VPS

1. Un serveur VPS Ubuntu 24.04 configuré avec **Docker** et **Caddy** (voir le dépôt `vps-linux-setup`).
2. Un enregistrement DNS de type **A** pointant vers l'IP publique du VPS (ex. `ia.pierresylvain-tech.fr`).
3. **Pour un VPS de 4 Go de RAM :** Ajouter un fichier Swap de 4 Go pour éviter toute saturation mémoire lors du chargement du modèle :

```bash
sudo fallocate -l 4G /swapfile && sudo chmod 600 /swapfile && sudo mkswap /swapfile && sudo swapon /swapfile
echo '/swapfile none swap sw 0 0' | sudo tee -a /etc/fstab
