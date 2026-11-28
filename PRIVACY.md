# Politique de confidentialité — MARCUS-OS

**Dernière mise à jour :** 29 novembre 2026.

## Responsable du traitement

MARCUS-OS est un logiciel **personnel, exécuté en local** sur l'ordinateur de son propriétaire.
Il n'y a ni serveur distant, ni compte tiers, ni destinataire autre que l'utilisateur lui-même.

## Données accessibles

- **Messages Gmail (lecture seule)** — finalité : résumé des messages non lus dans le widget
  Mails ; consentement de l'utilisateur ; instantané local, non historisé.
- **Brouillons Gmail** — finalité : création de brouillons à la demande ; consentement ;
  supprimables à tout moment dans Gmail.
- **Événements Google Agenda** — finalité : affichage de l'agenda ; lecture à la demande.

## Données collectées

Aucune. MARCUS-OS ne collecte, ne revend, ne partage et ne transmet aucune donnée à des
annonceurs, analystes ou tiers quelconques. Les identifiants et jetons d'accès restent dans un
fichier `.env` local, hors de tout dépôt public.

## Sécurité

- jetons d'accès stockés en local, jamais journalisés ni affichés ;
- accès API limité aux scopes listés sur la page d'accueil ;
- mots de passe d'application Gmail distincts du mot de passe du compte.

## Droits de l'utilisateur

L'utilisateur peut à tout moment :
- **révoquer l'accès** : https://myaccount.google.com/permissions
- **supprimer les données locales** : fichier `.env` et instantanés du widget.

## Contact

Toute question : via le dépôt GitHub https://github.com/Joeskreen15/marcus-os
