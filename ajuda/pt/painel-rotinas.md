---
slug: painel-rotinas
titulo: Rotinas e a caixa
resumo: Ordens com hora marcada que o app entrega a um agente, a um comando ou como lembrete, e a caixa do que elas acharam.
area: paineis
nivel: basico
---

Abra pelo `⌘K` com `rotinas`. O painel mostra as rotinas de todos os projetos abertos e a caixa com o
que elas acharam. Uma rotina é uma ordem sua com hora marcada: na hora, o CanvasCode a entrega a um
agente, roda um comando ou mostra um lembrete.

O topo tem duas abas. **Caixa** mostra o número do que pede você; **Rotinas** mostra o número das que
esperam a sua aprovação.

## Criar uma rotina

Peça a qualquer agente ("cria uma rotina que todo dia útil às 8h30 monta o plano do dia") ou à Nina.
**Nova rotina** abre a escolha do agente, que pergunta o que a rotina faz e quando e a cria.

O arquivo de cada rotina fica em `.codecanvas/rotinas/` dentro do projeto, e pode entrar no git.

- **Quando**: em linguagem comum, como "dias úteis às 8h30", "a cada 15 minutos, dias úteis das 9h
  às 19h", "toda segunda às 10h", "todo dia 5 às 9h" ou "amanhã às 15h". Sem quando, a rotina roda
  apenas quando alguém pede.
- **Checagem**: um comando que roda antes do agente. O agente só é chamado quando a checagem encontra
  algo novo. Se o comando imprime uma lista em JSON, cada item é entregue ao agente uma única vez.
- **Sempre o mesmo agente**: a rotina pode usar um agente novo a cada execução ou manter o mesmo
  agente entre as execuções.
- **Memória**: o agente guarda o que a próxima execução precisa saber, e ela recebe isso ao começar.

A rotina de data fixa ("amanhã às 15h") sai do projeto depois de rodar.

## A caixa

Os cartões ficam em três grupos: **Pede você** (rascunhos, perguntas, rotinas novas), **Não lidos**
(resumos, lembretes e falhas ainda não lidos) e **Resolvidos**, recolhido no fim. Uma execução sem
nada a dizer não cria cartão: ela vira uma linha no histórico da rotina.

- **O nome da rotina, no cartão**: abre a rotina.
- **Rascunho**: algo que iria para outra pessoa (uma mensagem, um comentário), com o destinatário em
  cima. **Aprovar e enviar** devolve o texto ao agente da rotina, que faz o envio; **Editar** permite
  mudar o texto antes; **Descartar** o encerra sem enviar. Nada sai para outra pessoa sem a sua
  aprovação, a não ser na rotina escrita para enviar direto.
- **Pergunta**: as opções do agente viram botões, e o campo abaixo aceita uma resposta escrita.
- **Rotina nova**: o resumo do que ela faz e quando. Ver [Aprovação](#aprovação).
- **Falha**: a execução passou do limite de tempo, o agente parou sem concluir, ou a checagem ou o
  comando deram erro. **Rodar de novo** repete a execução.
- **Ver agente**: traz o agente daquela execução para a área em que você está.
- **Marcar como lido** e **Marcar tudo como lido**: tiram os cartões da contagem.

## As rotinas

A lista agrupa as rotinas por projeto. Cada linha mostra o quando, o resultado da última execução e, à
direita, a próxima execução ou o estado: rodando, na fila, espera seu sim, desligada, pausada, já rodou
ou arquivo com problema. Clicar na linha abre o detalhe. Com o painel largo, o detalhe abre ao lado da
lista.

No detalhe:

- **Rodar agora**: roda fora da hora, com a checagem. É também o jeito de testar. Enquanto a rotina
  roda, o botão vira **Ver o agente trabalhando**.
- **Editar**: muda o nome, o quando e a instrução. O quando é conferido enquanto você digita.
- **A chave**: liga ou desliga a rotina neste Mac. O arquivo no projeto não muda.
- **O que ela faz**: a instrução e o agente, o modo, o limite de tempo e os avisos.
- **Antes de rodar**: a checagem, quando há uma.
- **O que ela lembra**: a memória da rotina. **Ver tudo** a abre num painel; **Esquecer** a apaga,
  junto do que a checagem já tinha visto.
- **Histórico**: as execuções, com a hora, o resultado e o resumo do agente.
- **O menu `⋯`**: **Editar…**, **Copiar o comando que a dispara de fora**, **Abrir o arquivo** e
  **Apagar…**. Apagar remove o arquivo; o histórico e a memória continuam neste Mac.

## Aprovação

Uma rotina que chega ao projeto por fora do app (um `git pull`, um arquivo escrito à mão), ou que
muda no disco, só roda depois de **Ativar neste Mac**. As rotinas criadas pela Nina, pelo painel ou
por um agente seu já nascem ativas. As criadas pelo agente de outra rotina esperam a aprovação.

## Com o app fechado

As rotinas rodam em todos os projetos abertos, visíveis ou não. Com o app fechado ou o Mac dormindo,
a execução daquela hora conta como perdida. A rotina marcada para rodar ao abrir executa uma única
vez, a da hora mais recente.

## O rodapé e os limites

O rodapé mostra o que está rodando agora, ou a próxima execução.

- **Pausar todas**: nenhuma rotina dispara sozinha. **Rodar agora** continua funcionando. **Retomar
  todas** desfaz a pausa.
- **"2 por vez · 20 por hora"**: abre os dois limites. **Ao mesmo tempo** é quantas rotinas com
  agente rodam juntas, somando todos os projetos (padrão 2); a que passa do limite espera a vez.
  **Agentes por hora** é quantos agentes as rotinas chamam sozinhas numa hora (padrão 20); a que passa
  do limite é pulada.

Cada execução tem um limite de tempo, de 30 minutos por padrão. A mesma rotina nunca roda duas vezes
ao mesmo tempo: a segunda vira "pulada" no histórico.

## Os avisos

Quando um cartão chega, o CanvasCode mostra uma notificação. A rotina também pode avisar pelo Telegram
(nas suas Mensagens Salvas) ou em voz alta. A saudação da Nina conta o que as rotinas trouxeram desde
a noite anterior.

## Disparar de fora

**Copiar o comando que a dispara de fora** copia um comando `curl` que roda a rotina a partir de um
`cron`, de um hook do git ou de um Atalho do macOS. O texto enviado ao comando chega ao agente como
informação para tratar, e nunca como ordem.
