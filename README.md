# MARCUS-OS

MARCUS-OS est un assistant personnel **fonctionnant en local** sur la machine de son propriétaire :
dashboard web (port 18800), agents Discord, widget Mails du launcher et lecture d'agenda.

## Ce que l'application lit

- **Gmail (lecture seule)** — scope `gmail.readonly` : uniquement pour afficher un résumé des
  messages non lus dans le widget Mails. Aucun envoi, aucune suppression, aucune modification.
- **Brouillons Gmail** — scope `gmail.compose` : création de brouillons uniquement, jamais
  d'envoi automatique.
- **Google Agenda** — scopes `calendar.events` et `calendar.calendarlist.readonly` : lecture
  des événements.

Les jetons d'accès sont conservés **uniquement sur la machine locale**, dans un fichier `.env`
jamais publié. Aucune donnée n'est transmise à des tiers.

## Autoriser l'accès

Depuis le dashboard local : **Applications → Google (Gmail & Calendar) → Connecter**.
L'accès peut être révoqué à tout moment depuis le compte Google :
[myaccount.google.com/permissions](https://myaccount.google.com/permissions).

## Confidentialité

Voir [PRIVACY.md](./blob/main/PRIVACY.md).
