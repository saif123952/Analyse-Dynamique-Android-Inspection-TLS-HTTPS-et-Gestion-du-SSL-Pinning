# Analyse-Dynamique-Android-Inspection-TLS-HTTPS-et-Gestion-du-SSL-Pinning

Introduction

Dans ce laboratoire, nous avons étudié les techniques d’interception du trafic HTTPS sur Android en utilisant Frida et Burp Suite.
L’objectif principal était de contourner le mécanisme de SSL Pinning implémenté dans l’application cible afin d’analyser les communications sécurisées entre l’application et le serveur.
Pour cela, nous avons configuré un proxy HTTP/HTTPS, installé un certificat CA sur l’émulateur Android, puis injecté des hooks Frida permettant de neutraliser les vérifications SSL effectuées par l’application.
Configuration du proxy Android


Cette capture montre la configuration manuelle du proxy HTTP sur l’émulateur Android.
L’adresse IP 10.0.2.2 correspond à la machine hôte depuis l’émulateur Android, tandis que le port 8080 est utilisé par Burp Suite pour intercepter le trafic réseau.
Cette configuration permet de rediriger toutes les requêtes HTTP/HTTPS de l’application vers le proxy afin d’analyser les communications réseau.

![](https://github.com/user-attachments/assets/828e811a-f5a5-4c2a-b35d-2d18284c71ab)

Vérification du proxy Burp Suite


Cette étape confirme que le proxy Burp Suite fonctionne correctement sur l’émulateur Android.
L’accès à l’adresse 10.0.2.2:8080 affiche la page d’accueil de Burp Suite Community Edition, ce qui valide la communication entre l’émulateur et le proxy installé sur la machine hôte.

![](https://github.com/user-attachments/assets/13a75bdd-9201-4da7-bc8f-80056e054b90)

Téléchargement du certificat CA


Cette capture montre le téléchargement du certificat CA généré par Burp Suite (cacert.der).
Ce certificat est nécessaire pour permettre à l’appareil Android de faire confiance au proxy HTTPS et d’éviter les erreurs de certificat lors de l’interception du trafic sécurisé.
![](https://github.com/user-attachments/assets/767ca90c-96b8-4abf-9b4d-d318dc67d160)
Lancement de Frida avec le script SSL Pinning Bypass


Cette commande lance l’application Android cible sous Frida avec un script de bypass SSL Pinning.
Le mode spawn (-f) permet d’injecter les hooks Frida avant le démarrage complet de l’application afin d’intercepter les mécanismes de sécurité exécutés très tôt dans le processus.

Commande utilisée :

frida -U -f com.android.insecurebankv2 -l sslpin_bypass

![](https://github.com/user-attachments/assets/807dbca8-4d0a-4f0c-9ec6-4fc5549b1bb2)

Confirmation du SSL Pinning Bypass


Cette capture confirme que le script Frida a été injecté avec succès dans l’application com.android.insecurebankv2.
Le message :

[+] SSL Pinning Bypass Loaded

indique que les hooks responsables du contournement du SSL Pinning sont actifs.
À partir de ce moment, le trafic HTTPS de l’application peut être intercepté et analysé en clair via Burp Suite.

![](https://github.com/user-attachments/assets/90bd6d07-b6e5-4a74-9ef7-0b72b5990834)

Conclusion

Ce laboratoire nous a permis de comprendre le fonctionnement du SSL Pinning ainsi que les méthodes utilisées pour le contourner dans un environnement Android.
Grâce à Frida et Burp Suite, nous avons réussi à intercepter et analyser le trafic HTTPS de l’application cible après avoir désactivé dynamiquement les mécanismes de validation des certificats.
Cette expérience met en évidence l’importance des techniques de dynamic instrumentation dans le domaine du pentesting mobile et de l’analyse de sécurité des applications Android.
