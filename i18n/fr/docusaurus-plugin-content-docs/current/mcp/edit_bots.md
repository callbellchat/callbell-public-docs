---
sidebar_position: 6
---

# Modifier des bots avec un assistant d'IA

Avec l'accès aux bots, l'assistant peut lire vos bots et vos automatisations et y préparer des modifications. Par exemple :

- « Lesquels de nos bots sont activés, et que fait le bot de bienvenue ? »
- « Dans le bot de bienvenue, demande le numéro de commande avant d'assigner le chat à l'équipe Support. »
- « Ajoute au bot de bienvenue un message pour les clients qui écrivent en dehors de nos horaires d'ouverture. »
- « Pourquoi le bot commercial ne peut-il pas être publié ? Corrige ce que tu peux. »

L'assistant ne modifie jamais la version publiée d'un bot. Il enregistre ses modifications dans un brouillon du bot que vous seul voyez, et c'est vous qui décidez dans Callbell de le publier ou non.

## Avant de commencer

- Votre utilisateur Callbell doit avoir accès aux bots.
- Au moment de connecter l'application d'IA, cochez **Autoriser ... à gérer les bots** sur la page de consentement de Callbell. Cela fonctionne aussi avec un accès en lecture seule : l'accès aux bots ne permet pas à l'assistant d'envoyer des messages ni de modifier des contacts.
- Si l'application est déjà connectée sans l'accès aux bots, déconnectez-la puis reconnectez-la (voir [Gérer les connexions](./manage_connections.md)).

## Comment ça marche {#how-it-works}

1. Demandez la modification à l'assistant dans votre application d'IA. Il lit le bot, puis enregistre ses modifications dans votre brouillon du bot.
2. Ouvrez le bot dans Callbell. Une fenêtre **Nouvelle version de ce bot** vous indique que l'application a créé une version plus récente que celle que vous voyez :
    - **Afficher** ouvre le brouillon dans l'éditeur de bots.
    - **Supprimer** supprime le brouillon.
    - **Pas maintenant** ferme la fenêtre et garde le brouillon pour plus tard.
3. Vérifiez le bot dans l'éditeur. Pour revenir à votre version, cliquez sur **Annuler**.
4. Cliquez sur **Publier cette version**. Si le bot n'est pas encore activé, activez-le comme d'habitude (voir [Commencer](../bot/getting_started.md)).

Quand vous publiez la version que vous avez affichée, Callbell supprime le brouillon de l'assistant. Si l'assistant a de nouveau modifié le brouillon entre-temps, Callbell vous propose la version la plus récente la prochaine fois que vous ouvrez le bot.

Chaque utilisateur Callbell a ses propres brouillons : vos collègues ne voient pas les modifications que l'assistant a préparées pour vous, et vous ne voyez pas les leurs. Si quelqu'un publie le bot après que l'assistant a commencé votre brouillon, la fenêtre vous indique que le brouillon a été créé à partir d'une version plus ancienne et ne contient pas ce qui a été publié depuis.

## Vérifications à chaque modification

L'assistant suit les mêmes règles que l'éditeur de bots. Une modification qui enfreint l'une d'elles est refusée, et votre brouillon reste tel qu'il était. L'assistant voit aussi les erreurs qui empêchent la publication, les mêmes que celles de l'éditeur de bots, pour les corriger ou vous les signaler.

## Identifiants d'accès {#credentials}

Callbell masque les identifiants d'accès qu'il trouve dans un bot, comme les clés d'API et les jetons des actions webhook, avant que l'assistant ne le lise. L'assistant voit à la place un code tel que `HIDDEN_SECRET_1a2b3c4d`, et Callbell remet la vraie valeur quand il enregistre le brouillon. L'assistant peut conserver ou retirer un identifiant masqué, mais il ne voit jamais sa valeur.

:::tip
Pour ajouter un nouvel identifiant d'accès à un bot, saisissez-le dans l'éditeur de bots plutôt que dans le chat : tout ce que vous écrivez dans le chat est envoyé à l'application d'IA.
:::

## Ce que l'assistant ne peut pas faire

- Créer, renommer ou supprimer un bot.
- Publier un brouillon, ou activer ou désactiver un bot.
- Modifier un bot créé dans un ancien format, ou un bot de plus de 1 Mo.
- Démarrer ou arrêter le bot dans une conversation.

Faites-le directement dans Callbell.
