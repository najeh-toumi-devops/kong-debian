# Kong API Gateway — Exécution en tant que service systemd (Debian)

Ce dépôt explique comment **exécuter Kong API Gateway en tant que service systemd sur Debian**,  
dans le cas où **Kong est déjà installé et fonctionnel**, mais lancé manuellement (`kong start`).

L’objectif est de :
- gérer Kong avec `systemctl`
- démarrer Kong automatiquement au boot
- corriger définitivement l’avertissement `ulimit (nofile) = 1024`

---

## 🎯 Objectif

Avant :
```bash
kong start
Apres:

systemctl start kong
systemctl stop kong
systemctl restart kong
systemctl status kong


🛠️ Création du service systemd

Créer le fichier suivant :

sudo nano /etc/systemd/system/kong.service

Contenu du fichier kong.service
[Unit]
Description=Kong API Gateway
Documentation=https://docs.konghq.com/
After=network.target
Wants=network.target

[Service]
Type=forking
User=root
Group=root

ExecStart=/usr/local/bin/kong start
ExecReload=/usr/local/bin/kong reload
ExecStop=/usr/local/bin/kong stop

# Limite de fichiers ouverts (obligatoire pour la production)
LimitNOFILE=65535

Restart=on-failure
RestartSec=5s

[Install]
WantedBy=multi-user.target


📌 Important :
Si which kong retourne un autre chemin, remplacer /usr/local/bin/kong par le bon.

🔄 Rechargement de systemd

Appliquer la nouvelle configuration :

sudo systemctl daemon-reexec
sudo systemctl daemon-reload

▶️ Activation et démarrage de Kong

Activer le service au démarrage du système et lancer Kong :

sudo systemctl enable kong
sudo systemctl start kong

✅ Vérification du service

Vérifier que Kong fonctionne correctement :

systemctl status kong


Résultat attendu :

Active: active (running)

🔐 Vérification de la limite ulimit

Kong affichait auparavant l’avertissement suivant :

ulimit is currently set to "1024"


Vérifier que la limite est maintenant correcte :

cat /proc/$(pidof kong)/limits | grep "Max open files"


Résultat attendu :

Max open files    65535    65535    files

📜 Consultation des logs

Les logs de Kong sont désormais accessibles via systemd :

journalctl -u kong -f

🚨 Problèmes courants
Kong était déjà lancé manuellement
kong stop
systemctl start kong

systemctl ne trouve pas Kong

Vérifier le chemin :

which kong


Corriger les chemins ExecStart, ExecStop, ExecReload si nécessaire

📝 Notes importantes

La directive LimitNOFILE ne fonctionne que via systemd

La commande ulimit -n dans un shell n’affecte pas les services système

Valeur recommandée en production : 65535
