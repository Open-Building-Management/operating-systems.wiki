🔍 Voir les processus qui accèdent au disque

alternative à iotop, qui nécessite python :
```
ps + cat /proc/$PID/io
```

🔍 Voir les fichiers en cours d'accès

```
lsof | grep -i '/var' 
```

surveillance des logs en ligne de commande :

```
du -sh /var/log
du -sh /var/log/journal
du -sh /var/lib/docker/containers/*/*log*
```