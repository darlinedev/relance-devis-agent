# Relance Devis

Agent qui relance les devis en attente et les factures impayées des artisans et des TPE, **avec validation humaine avant chaque envoi**.

## Problème

Les artisans et les TPE envoient des devis qui restent sans réponse et des factures qui ne sont pas payées à temps. Relancer prend du temps, se fait souvent dans l'urgence ou pas du tout, et le ton peut abîmer la relation client. Résultat : du chiffre d'affaires perdu et de la trésorerie bloquée.

## Promesse

Chaque semaine, l'agent repère les devis et les impayés à relancer, rédige une relance dans le ton et selon les conditions de l'artisan, puis la lui soumet. **Rien ne part sans son accord.** L'artisan valide, corrige ou refuse en un clic.

## Démo

_À venir._

## Stack

- **Copilot Studio** : l'agent qui rédige les relances
- **Power Automate** : les flux (détection, validation, envoi, journal)
- **Excel** : la liste des devis et des factures
- **Outlook** : l'envoi des relances validées

## Notions du livre appliquées

Livre : *Building No-Code AI Agents*, Huntingford et Rice, Packt, 2026.
À compléter chapitre par chapitre (voir [ROADMAP.md](ROADMAP.md)).

### Ch.1

### Ch.2

### Ch.3

### Ch.4

### Ch.5

### Ch.6

### Ch.7

### Ch.8

### Ch.9

### Ch.10

## RGPD

- **Rôle** : je suis sous-traitante au sens du RGPD ; l'artisan ou la TPE reste responsable de traitement de ses données clients. Un contrat de sous-traitance (article 28) encadre la relation.
- **Données minimales** : nom du client, email, numéro et montant du devis ou de la facture, date d'émission, statut. Rien d'autre.
- **Journal des envois** : chaque relance est tracée (date, destinataire, document concerné, validée par qui, envoyée ou refusée).
- **Lien de désinscription** : chaque relance contient un lien permettant au client de ne plus recevoir de relances automatisées.
- Aucune donnée réelle dans ce dépôt : les données de `data/` sont 100 % fictives.
