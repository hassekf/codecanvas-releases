---
slug: worktrees-e-isolamento
titulo: Cada agente na sua cópia
resumo: O isolamento por worktree, o texto que instrui os agentes, a barra de trabalhos e a entrega do que ficou pronto.
area: agentes
nivel: avancado
---

## O isolamento

Em **Configurações → Agentes → Isolamento por worktree**, ligado por padrão.

- **Isolamento por worktree**: instrui cada agente a criar a própria worktree do repositório e a
  commitar na branch dele antes de escrever qualquer arquivo. Desligado, todos os agentes escrevem no
  mesmo diretório.
- **A instrução vale para os próximos agentes.** Ela entra no prompt de sistema no nascimento do
  processo, e nenhum agente que já está de pé muda de comportamento quando você salva.
- **É instrução, e não trava do app.** Um agente decide segui-la, e o protocolo dispensa a worktree
  em tarefa que só lê e em projeto sem repositório Git.

## O texto que os agentes leem

- **Personalizar instruções…**: abre o editor do protocolo, logo abaixo do interruptor. Depois de
  editado, o botão passa a dizer **Editar instruções…**.
- **{nome}**: o marcador que vira o identificador de cada agente, e portanto a branch e a pasta dele.
  Sem ele, o editor alerta e permite salvar assim mesmo, e os agentes disputam a mesma
  branch.
- **Restaurar padrão**: repõe o texto de fábrica no editor, e fica indisponível quando o que está
  ali já é o padrão.
- **Concluir** com o texto vazio, ou idêntico ao padrão, desfaz a personalização: o projeto volta a
  acompanhar o texto padrão em vez de guardar uma cópia dele.

Cada projeto pode discordar do ajuste do app, em **Editar o projeto → Agentes → Isolamento por
worktree**:

- **Seguir o ajuste global**, **Ligado neste projeto** ou **Desligado neste projeto**.
- **Instruções próprias deste projeto**: aparece com o isolamento ligado e substitui o texto global
  só neste canvas.

## A barra de trabalhos

`⌘⇧F` abre e fecha a barra da esquerda. A tecla se troca em Configurações → Atalhos.

- **No topo da lista** fica o que precisa de você: uma pergunta do agente, uma permissão, uma PR pronta
  ou um problema que ele não resolveu. O botão de cada cartão é o próximo passo.
- **Abaixo do fio** fica o que anda sozinho, com uma palavra sobre o momento: *trabalhando*, *espera os
  testes*, *checagens 5 de 8*, *espera o time*.
- **Espera os testes**, **espera o build** e parecidos: o agente encerrou o turno, mas deixou algo
  rodando e volta quando acabar. Enquanto isso o trabalho dele não é mergeado. Só o Claude Code informa
  o que ficou rodando.
- **Clicar num trabalho** abre o detalhe dele.
- **O botão ao lado dos três pontos** alterna entre uma lista só e um bloco por área de trabalho.
- **O menu dos três pontos** encaixa a barra na lateral, relê o repositório do zero e limpa as pastas
  dos trabalhos já entregues.
- **O menu de contexto de um trabalho** leva até o agente ou chama um, copia o nome da branch e o
  caminho da worktree, e abre a pasta no Finder.

No fim da lista, recolhidos: **Mesmo arquivo em dois trabalhos**, **Suas PRs sem agente**, **Parados** e
**Entregues hoje**. Num repositório grande entram as branches com worktree e as mais recentes; a barra
diz quantas ficaram de fora.

## O que o detalhe mostra

- **O que foi conferido**, item por item: o agente, as checagens, a revisão, os comentários e os
  conflitos, com o tempo desde a última consulta ao GitHub.
- **Mergear**: só aparece quando todos os itens estão certos. Uma checagem opcional que falhou aparece na
  lista e não impede. No clique, o app consulta o GitHub de novo; se entrou outro commit, ele não mergeia
  e pede que você confira.
- **Ver o que mudou** abre a revisão dos arquivos, e **Abrir a PR** abre a página dela no canvas.

## PRs sem agente

**Suas PRs sem agente** lista as PRs que você abriu neste projeto e em que ninguém está trabalhando,
mesmo que a branch não exista neste computador.

**Chamar agente** abre um agente responsável por aquela PR. Ele lê em que pé ela está, segue com o que
falta e pergunta quando a decisão é sua. A seta ao lado entrega a
PR a um agente que já está aberto.

Ao abrir uma PR na barra, o começo da descrição aparece abaixo do título. **Ler a descrição** mostra o
texto inteiro.


## O que a barra lista

Em **Configurações → Interface → Barra de trabalhos**.

- **Separar por área de trabalho**: o mesmo que o botão no alto da barra.
- **Mostrar as minhas PRs sem agente**, ligado.
- **Mostrar branches sem worktree**, ligado: em Parados, aparecem também as branches cuja pasta já foi
  removida.
- **Mostrar todos os entregues**, desligado: só ficam na lista os de hoje.
- **Esconder as abas de área quando ela estiver encaixada**, desligado: as abas do topo somem e a
  barra passa a trocar de área, renomear e criar. Só vale com a barra encaixada e separada por área.
- **Agrupar os agentes em abas**: numa área com mais de um agente, eles dividem um painel com abas no
  alto. O menu de contexto de cada área decide por conta própria.

## Entregar um trabalho sem PR

Quando o agente terminou e ainda não há PR, o cartão diz *Terminou, falta entregar*.

- **O botão não integra nada**: ele manda um recado ao agente que está dentro daquela worktree.
- **O detalhe** diz o destino e deixa trocar o modo: merge, pull request ou só avisar. A escolha vale
  para aquele destino e fica gravada.

Em **Configurações → Interface**:

- **Como entregar um trabalho pronto**: o modo padrão de todos os destinos de todos os projetos. Deduzir
  de cada destino olha como o trabalho entrou naquele branch antes e sugere o mesmo.
- **Editar o recado…**: reescreve o texto que o botão envia. Os três marcadores viram o nome da
  branch, o destino e o verbo do modo escolhido, e sem o marcador da ação o recado não diz o que
  fazer.

## Limpar o que já acabou

A pasta de um trabalho entregue continua no disco. **Limpar a pasta e a branch…**, no menu de contexto,
apaga as duas e antes diz o que se perde. O menu dos três pontos limpa de uma vez as que não perdem nada.

O canvas nunca força: um trabalho com arquivo fora de commit ou que não chegou à base não é apagado, e o
motivo aparece na tela.

## A limpeza de tempos em tempos

Em **Configurações → Agentes → Limpar worktrees paradas**, ligado por padrão, perguntando antes. O app
procura em todos os projetos as worktrees que os agentes deixaram para trás, e só mostra a lista quando
há o que limpar.

- **Frequência**: todo dia, a cada 3, 7, 14 ou 30 dias. Vem em 7, e a primeira busca acontece logo
  depois de ligar.
- **Como limpar**: **Perguntar antes** mostra a lista e só limpa o que você confirmar. **Sem
  perguntar, só as seguras** limpa sozinho as seguras e avisa quantas saíram.
- **Análise manual → Procurar agora**: procura na hora e mostra a lista, mesmo com a limpeza desligada.

Nunca entram na lista a worktree principal, as travadas, as que você criou à mão (só as de branch
`agente/…` entram), as que têm painel de agente aberto em qualquer projeto e as que alguém mexeu nas
últimas 24 horas.

Na lista:

- **Seguras** vêm marcadas: não há arquivo fora de commit, e os commits estão em outra branch, num
  remoto ou numa tag.
- **Com trabalho não integrado** vêm desmarcadas, cada uma dizendo o que tem: os commits que só
  existem ali, o último deles, os arquivos fora de commit e o assunto do agente. Antes de apagar uma
  delas, o app guarda uma cópia de tudo no próprio repositório, em `refs/codecanvas/guardadas/`. Para
  trazer de volta: `git branch recuperada <cópia>`.
- **O tamanho** de cada uma aparece à direita, somando a pasta de compilação do Xcode dela, e o pé
  da lista diz quanto o que está marcado libera.
- **Limpar** apaga a pasta, a branch e a pasta de compilação do Xcode daquela worktree, quando há
  uma. O que o git recusar fica como está, e o motivo aparece no fim.
- **Configurar a limpeza**, no pé da lista, abre este ajuste.

## Quando vários terminam ao mesmo tempo

Um agente que acabou de integrar pode passar a vez ao próximo da fila, e o próximo recebe no painel
dele o aviso de que chegou a vez. Isso só alcança agentes vivos deste canvas: quem foi dispensado ou
está noutro canvas não é acordado.

## Configurado em outra tela

- As áreas de trabalho que viram seções da barra: [áreas de trabalho](areas-de-trabalho).
- O estado de cada agente: [saber o que fazem](saber-o-que-fazem).
- O repositório no canvas: [o agente e o git](o-agente-e-o-git).
