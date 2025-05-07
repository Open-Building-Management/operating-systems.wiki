La sécurité pragmatique d’un serveur, en particulier autour de l’accès root, doit tenir compte de l’usage réel, du risque et de la praticité. Voici un résumé clair, sans dogmatisme, des bonnes pratiques réalistes.

---

## 🔐 1. Connexion SSH root : autorisée avec clé publique uniquement ? ✅ OK
  
Si tu utilises root avec une **clé SSH forte** et **pas de mot de passe SSH**, tu es déjà dans un scénario **raisonnablement sécurisé**.

### ✅ À faire :

Dans `/etc/ssh/sshd_config` :
```bash
PermitRootLogin prohibit-password
```

Cela permet l'accès root uniquement via clé SSH. Cela empêche toute tentative brute force avec un mot de passe.

Activer un pare-feu (ufw, iptables, nftables) et n’autoriser que les IPs ou ports nécessaires.

Utiliser Fail2Ban si le port SSH est ouvert au monde.

## 👤 2. Créer un utilisateur sudoer et désactiver root si tu veux plus de cloisonnement ou mieux tracer les actions (journalisation)

On peut créer un utilisateur avec des droits `sudo`, et désactiver totalement la connexion root (`PermitRootLogin no`). Cela ajoute une couche de protection et évite les erreurs accidentelles en session root.

Pratique en environnement multi-utilisateurs, ou si tu veux séparer les usages.
- Avantage : tu forces une élévation de privilèges (sudo) pour les actions sensibles.
- Inconvénient : un peu plus verbeux, surtout sur un serveur que tu es seul à administrer.

Mais ce modèle est plus conforme à l’approche Unix classique : séparation des privilèges.

## 🐳 3. Dans les conteneurs : le root n’est pas le même que sur l’hôte.

Un conteneur s'exécute souvent en tant que root isolé dans son propre espace utilisateur (namespace). C’est l’utilisateur 0 dans l’espace utilisateur du conteneur.

⚠️ Mais : si mal configuré (ex: --privileged, montages non sécurisés...), cela peut permettre une évasion vers l’hôte.

OK pour utiliser root dans les conteneurs si nécessaire (MariaDB, etc.). Certaines applications (comme MariaDB, PostgreSQL…) requièrent root au démarrage ou à l’installation, mais on peut ensuite abaisser les privilèges. Pour les conteneurs sensibles, on peut envisager d’utiliser un utilisateur non-root dans le `Dockerfile`.

Mais il faut éviter de monter des volumes critiques (/etc, /var/run/docker.sock) sans nécessité.

## 🧱 4. Mesures simples à considérer

- 🔐 Changer le port SSH (efficacité limitée, mais réduit les scans automatiques, surtout utile contre les bots).

- 🚪 Fail2Ban : pour bloquer les tentatives SSH abusives, et bloquer les IP après plusieurs échecs de connexion.

- 🧾 Auditd ou logwatch pour garder un œil sur les accès et modifications système.

- 🔧 Script de sauvegarde + restauration testée : la meilleure sécurité, c’est pouvoir reconstruire.

- Activer un pare-feu de base (`ufw`, `nftables`, `iptables`, ou via la box/routeur).

- Désactiver les services inutiles.

- Mettre à jour régulièrement le système.

- Activer `automatic security updates` si possible.

- Surveiller les logs `/var/log/auth.log` pour détecter les accès suspects.

## 🧠 En résumé

Question | Recommandation pragmatique
-- | --
Laisser root avec clé SSH ? | ✅ OK si sécurisé (clé forte, pas de mot de passe)
Supprimer root ? | 🤔 Pas obligatoire si tu es le seul admin
Conteneurs avec root ? | ✅ OK si usage maîtrisé, sans --privileged
Créer un user admin + sudo ? | ✅ Bonne pratique si tu veux cloisonner proprement
SSH avec mot de passe ? | ❌ À éviter absolument
