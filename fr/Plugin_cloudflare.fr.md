# Plugin _cloudflare

## Description

Ce plugin permet de franchir la protection DDOS de Cloudflare.
Il depend de python et du module cfscrape. Le plugin se charge uniquement si python est present et que le module cfscrape peut etre importe.

Il a ete teste uniquement avec Python3, partagez si cous avez pu tester python2

Techniquement, le module cfscrape passe le test Cloudflare et recupere 2 cookies. Ces cookies sont alors ajoutes a la session et les requetes arrivent a charger les donnees.
Le plugin a ete ajoute pour la page de recherche YggTorrent initialement.
