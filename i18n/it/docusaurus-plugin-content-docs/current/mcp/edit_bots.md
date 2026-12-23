---
sidebar_position: 6
---

# Modificare i bot con un assistente di IA

Con l'accesso ai bot, l'assistente può leggere i tuoi bot e le tue automazioni e preparare delle modifiche. Ad esempio:

- "Quali dei nostri bot sono abilitati, e cosa fa il bot di benvenuto?"
- "Nel bot di benvenuto, chiedi il numero d'ordine prima di assegnare la chat al team Supporto."
- "Aggiungi al bot di benvenuto un messaggio per i clienti che scrivono fuori dal nostro orario di apertura."
- "Perché il bot vendite non si può pubblicare? Correggi quello che puoi."

L'assistente non modifica mai la versione pubblicata di un bot. Salva le sue modifiche in una bozza del bot che vedi solo tu, e sei tu a decidere in Callbell se pubblicarla.

## Prima di iniziare

- Il tuo utente Callbell deve avere accesso ai bot.
- Quando colleghi l'app di IA, seleziona **Consenti a ... di gestire i bot** nella pagina di consenso di Callbell. Funziona anche con l'accesso in sola lettura: l'accesso ai bot non permette all'assistente di inviare messaggi né di modificare i contatti.
- Se l'app è già collegata senza l'accesso ai bot, disconnettila e riconnettila (vedi [Gestire le connessioni](./manage_connections.md)).

## Come funziona {#how-it-works}

1. Chiedi la modifica all'assistente nella tua app di IA. L'assistente legge il bot, poi salva le modifiche nella tua bozza del bot.
2. Apri il bot in Callbell. Una finestra **Nuova versione di questo bot** ti indica che l'app ha creato una versione più recente di quella che vedi:
    - **Visualizza** apre la bozza nell'editor dei bot.
    - **Scarta** elimina la bozza.
    - **Non ora** chiude la finestra e conserva la bozza per dopo.
3. Controlla il bot nell'editor. Per tornare alla tua versione, clicca su **Annulla**.
4. Clicca su **Pubblicare la bozza**. Se il bot non è ancora abilitato, abilitalo come al solito (vedi [Come iniziare](../bot/getting_started.md)).

Quando pubblichi la versione che hai visualizzato, Callbell elimina la bozza dell'assistente. Se nel frattempo l'assistente ha modificato di nuovo la bozza, Callbell ti propone la versione più recente la prossima volta che apri il bot.

Ogni utente Callbell ha le proprie bozze: i tuoi colleghi non vedono le modifiche che l'assistente ha preparato per te, e tu non vedi le loro. Se qualcuno pubblica il bot dopo che l'assistente ha iniziato la tua bozza, la finestra ti avvisa che la bozza è stata creata da una versione precedente e non include ciò che è stato pubblicato da allora.

## Controlli a ogni modifica

L'assistente segue le stesse regole dell'editor dei bot. Una modifica che ne viola una viene rifiutata, e la tua bozza resta com'era. L'assistente vede anche gli errori che impediscono la pubblicazione, gli stessi mostrati dall'editor dei bot, così può correggerli o segnalarteli.

## Credenziali {#credentials}

Callbell nasconde le credenziali che trova in un bot, come le chiavi API e i token delle azioni webhook, prima che l'assistente lo legga. Al loro posto l'assistente vede un segnaposto come `HIDDEN_SECRET_1a2b3c4d`, e Callbell rimette il valore reale quando salva la bozza. L'assistente può mantenere o rimuovere una credenziale nascosta, ma non ne vede mai il valore.

:::tip
Per aggiungere una nuova credenziale a un bot, inseriscila nell'editor dei bot e non nella chat: tutto ciò che scrivi nella chat viene inviato all'app di IA.
:::

## Cosa l'assistente non può fare

- Creare, rinominare o eliminare un bot.
- Pubblicare una bozza, o abilitare o disabilitare un bot.
- Modificare un bot creato in un formato precedente, o un bot più grande di 1 MB.
- Avviare o fermare il bot in una conversazione.

Fallo direttamente in Callbell.
