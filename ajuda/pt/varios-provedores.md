---
slug: varios-provedores
titulo: Vários CLIs de agente
resumo: Claude Code, Codex, Grok, opencode, Cursor e omp no mesmo canvas: como ligá-los, o que funciona igual em todos e o que é de um só.
area: agentes
nivel: basico
---

Em **Configurações → Provedores**, **CLIs de agente** tem uma linha por CLI: Claude Code, Codex, Grok,
opencode, Cursor e omp (oh-my-pi).

- **O estado da linha**: **instalado**, com o nome do executável ao lado, ou **não encontrado no
  PATH**. O app procura cada um no `PATH` do seu shell.
- **O interruptor**: liga o CLI. Um CLI que não está instalado e não está ligado não pode ser
  ligado, e desligar o último ligado não tem efeito.
- **O comando de instalação**: aparece na linha de quem não foi encontrado, com um botão que o copia.
  O app não instala nem atualiza CLI de terceiro. A exceção é o Claude Code, que o painel de um
  agente oferece instalar em um clique quando ele falta.
- **Mostrar estado e uso no rodapé**: aparece em cada CLI ligado, e controla a cápsula dele no rodapé
  — o mascote que acende com o estado do serviço e a porcentagem de consumo. Desligada, o CLI
  continua criando agentes normalmente; só sai do rodapé. Todos vêm ligados.

Um CLI ligado passa a aparecer nos três lugares onde um agente nasce: no `⌘K` (**Novo agente ·
Codex**, **· Grok**, **· opencode**, **· Cursor**, **· omp**), na barra de comando e na voz, que aceita as
grafias que a transcrição produz para os nomes deles.

## O que é igual em todos

- O painel com o terminal do CLI, e o nome dele no cabeçalho, ao lado do nome do agente.
- Os estados de cada painel e os avisos: trabalhando, esperando você, pronto, caiu, encerrado.
- O verso do painel, com o assunto que o agente escreve sobre si e o histórico de entregas.
- A autoria por arquivo, antes do commit. Veja [o painel do Git](painel-git).
- Dispensar e chamar de volta com a conversa. Veja [criar e fechar](criar-e-fechar).
- As ferramentas do canvas: o navegador próprio, abrir painéis, ler o que outro agente está fazendo e
  trazer colegas.

## O que é de um CLI só

- **Escolher a opção de uma pergunta falando** vale para as perguntas de múltipla escolha do Claude
  Code. Nos outros, a pergunta é lida do mesmo jeito e a resposta vai como texto, digitado ou ditado.
- **Instalar e fixar a versão** é do Claude Code. O menu **Versão do Claude Code**, em
  **Configurações → Agentes**, fixa uma das versões presentes na máquina e, enquanto estiver fixada,
  desliga a atualização automática.
- **Cadastrar instalações** pede uma pasta `.claude`, em **Instalações do Claude**, na mesma tela. Um
  agente escolhe entre elas na criação e no menu de contexto do painel. Ver
  [contas e perfis](contas-e-perfis).
- **O modelo do opencode e o do omp se escolhem dentro deles**: os modelos que eles rodam dependem
  das contas em que você fez login, e o canvas não passa modelo nenhum para eles. O omp pede esse
  login uma vez, rodando `omp` num terminal. Nos outros, o modelo padrão do canvas
  se escolhe em [ajustes do projeto](ajustes-projeto).
- **O Cursor também roda modelos de várias casas** — Composer, Claude, GPT, Grok, Kimi —, mas a conta
  é uma só e a lista é dele, então o modelo padrão do canvas vale para ele como para os outros.
- **Enquanto ele trabalha** aparece na linha do Claude Code e vale só para ele, porque só ele deixa
  trocar aquele texto. O menu tem três opções:
  - **Dicas do canvas**, que vem de fábrica: no lugar da palavra que ele mostrava enquanto pensa
    ("Cogitating…"), um atalho do app ou algo que ele faz. As teclas são as suas, inclusive as que
    você trocou em **Configurações → Atalhos**.
  - **Palavras do Claude**: as de fábrica dele, sem nada do canvas.
  - **Minhas frases**, que abre **Escrever…** ao lado: uma frase por linha, e **Trazer as do canvas**
    acrescenta as de fábrica ao que você já escreveu. Sem nenhuma frase, ele volta às palavras dele.

  A frase curta aparece na linha do relógio, junto do contador de tokens; a longa, na linha de baixo,
  a partir do segundo pedido da conversa.

## Trocar o CLI de um agente

O menu de contexto do painel não troca o CLI de um agente existente: cada agente vive no CLI em que
nasceu, inclusive quando é chamado de volta depois de dispensado. O que o menu oferece é trocar a
**conta** dele, dentro do mesmo CLI.
