---
sidebar_position: 6
---

# Editar bots com um assistente de IA

Com o acesso aos bots, o assistente pode ler seus bots e automações e preparar alterações neles. Por exemplo:

- "Quais dos nossos bots estão ativados e o que o bot de boas-vindas faz?"
- "No bot de boas-vindas, peça o número do pedido antes de atribuir o chat à equipe de Suporte."
- "Adicione ao bot de boas-vindas uma mensagem para os clientes que escrevem fora do nosso horário de atendimento."
- "Por que o bot de vendas não pode ser publicado? Corrija o que puder."

O assistente nunca altera a versão publicada de um bot. Ele salva as alterações em um rascunho do bot que só você vê, e você decide no Callbell se vai publicá-lo.

## Antes de começar

- Seu usuário do Callbell precisa ter acesso aos bots.
- Ao conectar o aplicativo de IA, marque **Permitir que ... gerencie bots** na página de consentimento do Callbell. Também funciona com o acesso somente leitura: o acesso aos bots não permite que o assistente envie mensagens nem altere contatos.
- Se o aplicativo já estiver conectado sem acesso aos bots, desconecte-o e conecte-o novamente (consulte [Gerenciar as conexões](./manage_connections.md)).

## Como funciona {#how-it-works}

1. Peça a alteração ao assistente no seu aplicativo de IA. Ele lê o bot e salva as alterações no seu rascunho do bot.
2. Abra o bot no Callbell. Uma janela **Nova versão deste bot** avisa que o aplicativo criou uma versão mais recente do que a que você vê:
    - **Exibir** abre o rascunho no editor de bots.
    - **Descartar** exclui o rascunho.
    - **Agora não** fecha a janela e guarda o rascunho para depois.
3. Revise o bot no editor. Para voltar à sua versão, clique em **Desfazer**.
4. Clique em **Publicar projeto**. Se o bot ainda não estiver ativado, ative-o como de costume (consulte [Iniciando](../bot/getting_started.md)).

Quando você publica a versão que exibiu, o Callbell exclui o rascunho do assistente. Se o assistente tiver alterado o rascunho de novo nesse meio-tempo, o Callbell oferece a versão mais recente na próxima vez que você abrir o bot.

Cada usuário do Callbell tem os seus próprios rascunhos: seus colegas não veem as alterações que o assistente preparou para você, e você não vê as deles. Se alguém publicar o bot depois que o assistente começou o seu rascunho, a janela avisa que o rascunho foi criado a partir de uma versão anterior e não inclui o que foi publicado desde então.

## Verificações a cada alteração

O assistente segue as mesmas regras do editor de bots. Uma alteração que viola alguma delas é recusada, e o seu rascunho continua como estava. O assistente também vê os erros que impedem a publicação, os mesmos que o editor de bots mostra, para corrigi-los ou avisar você.

## Credenciais {#credentials}

O Callbell oculta as credenciais que encontra em um bot, como chaves de API e tokens das ações de webhook, antes de o assistente lê-lo. No lugar delas, o assistente vê um marcador como `HIDDEN_SECRET_1a2b3c4d`, e o Callbell coloca o valor real de volta ao salvar o rascunho. O assistente pode manter ou remover uma credencial oculta, mas nunca vê o seu valor.

:::tip
Para adicionar uma nova credencial a um bot, digite-a no editor de bots e não no chat: tudo o que você escreve no chat é enviado ao aplicativo de IA.
:::

## O que o assistente não pode fazer

- Criar, renomear ou excluir um bot.
- Publicar um rascunho, ou ativar ou desativar um bot.
- Editar um bot criado em um formato antigo, ou um bot com mais de 1 MB.
- Iniciar ou parar o bot em uma conversa.

Faça isso diretamente no Callbell.
