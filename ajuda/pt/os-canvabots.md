---
slug: os-canvabots
titulo: Os CanvaBots
resumo: Agentes com nome e função fixos no projeto, que você chama pela sala ou que entram sozinhos.
area: agentes
nivel: basico
---

## O que é um CanvaBot

Um **CanvaBot** é um agente com nome, cara e função fixos: o Revisor, o QA, a Caixa de e-mail. Cada
um é um arquivo em `.codecanvas/bots/` dentro do repositório, e quem clona o projeto recebe os bots
junto.

- **Chamar o mesmo bot traz o mesmo agente.** Se ele estava dispensado, volta com a conversa e as
  notas.
- **Um bot fala num lugar só: a sala.** O agente dele não aparece no canvas.
- **As instruções se fixam quando o agente nasce.** Um agente que já está de pé só recebe a mudança
  quando nascer de novo.

## Criar um bot

Abra a sala (`⌘⇧S` ou o ícone dos bots na barra) e use **Novo CanvaBot**, no menu `…`.

1. Escreva o que ele deve fazer, numa frase. Ou toque numa sugestão: Revisor de PR, Caixa de e-mail,
   Vigia de build, Tradutor, QA, Documentador.
2. Um agente prepara o cartão: nome, cara, instruções, gatilhos e conectores.
3. **Criar** grava o bot. **Mudar algo? É só dizer** pede um ajuste e o cartão se refaz.

Se você já disse o nome na frase, é o nome que vale.

Um projeto sem pasta no Mac não tem bots.

## O cartão do bot

Clique num bot na sala. O cartão tem a chave de ligar e quatro blocos.

- **Quando entra**: os gatilhos (abaixo).
- **O que acessa**: os conectores só dele. O bot do Gmail enxerga o Gmail, o resto do canvas não. O
  segredo fica no Keychain.
- **Como trabalha**: o programa e o modelo, o **CLI reserva**, **Só ler**, o limite por hora e o
  tempo máximo de uma execução.
- **Instruções**: o texto inteiro que o bot recebe, e o arquivo cru em **Mostrar o arquivo**.
- **Memória**: as notas do bot e os aprendizados.

**Conversar a sós** traz o painel do bot para o canvas. O que ele disser fica entre vocês e não vai
para a sala; **Voltar para a sala** o devolve. **Remover do time** apaga o arquivo do projeto, e o
agente que estava de pé continua no canvas como um agente comum.

- **Só ler**: o app barra a edição de arquivos, o commit e o push desse bot. Não é só um pedido no
  prompt.
- **CLI reserva**: quem atende quando o programa do bot não está instalado neste Mac. Na reserva, o
  modelo do bot não vale, e vale o do projeto.
- **CLI diferente do de quem o chamou**: bom para quem revisa, porque outro programa não repete o
  mesmo viés.
- **Sessão nova a cada vez**: o bot não carrega a opinião de ontem; só as notas ficam.
- **Saída externa como rascunho**: o que iria para outra pessoa, como um comentário ou um e-mail,
  espera o seu sim.

## Quando um bot entra

Ser chamado pelo nome, com `@Nome`, sempre funciona. Em **Quando entra** você acrescenta o resto:

- **Num horário**: "às 9h, dias úteis". Com um comando de checagem, ele só acorda se o comando
  trouxer algo novo.
- **Quando um agente faz algo**: abre um PR, dá push, termina o turno, edita um caminho (como
  `migrations/**`), pede ajuda ou roda um comando. Dá para limitar a certos agentes. Um bot nunca
  acorda outro bot por esse caminho.
- **Quando algo chegar de fora**: o bot ganha um endereço local, para um git hook, um cron ou um
  Atalho do macOS.
- **Uma regra para todos**: uma frase que vai para todos os agentes do projeto ("quando achar que
  terminou a feature, chame o @QA").

O app não enxerga "um comando falhou", e por isso essa opção não existe.

Um bot acordado sozinho tem um teto por hora (12, por padrão). Chamar por nome não conta.

## Segurar um comando

Nos gatilhos de **abrir PR**, **push** e **comando**, ligue **segurar**: o comando do agente fica
barrado até o bot dar o veredito.

- **Liberou**: o agente segue.
- **Devolveu**: o agente recebe o que corrigir e tenta de novo.
- **Chamou você**: o comando segue barrado até você decidir.

O veredito aparece na sala como um cartão. **Liberar** passa por cima do bot, sempre. Se o bot não
consegue acordar (desligado, sem programa, passou do limite), o comando não fica preso. O passe vale
uma vez, para aquele agente e aquele comando.

## A memória

- **Notas**: o que o bot reescreve no fim de cada execução e recebe na próxima. Dá para ler e editar
  no cartão.
- **Aprendizados**: regras que você aprovou. Quando você corrige o bot, ele propõe uma, e aparece
  **Aprender isto?**. Só vale depois do seu sim.

## A sala

- **A Geral** tem todos os bots, e só responde quem você chama.
- **Uma sala em grupo** tem alguns bots, e todos ouvem o que você escreve, sem `@`. Entre bots, só
  responde quem é mencionado. Crie em **Nova sala em grupo**, no menu `…`; **Editar esta sala** muda
  os membros.
- **O topo** mostra cada bot com o estado: livre, trabalhando, dormindo, desligado ou esperando a sua
  aprovação.
- **O recibo** embaixo da sua mensagem diz quem recebeu e quem respondeu.
- **Passagens**: quando um agente fala com outro, a mensagem também aparece na sala Geral.
- **Fechada**, a sala conta as mensagens novas sobre o ícone e mostra a última num balão, com
  **Responder**.
- **Destacar como painel** põe a conversa no canvas, ao lado dos agentes. Com o painel aberto, `⌘⇧S`
  e o ícone da barra levam a ele. **Voltar para a gaveta** o fecha. **Limpar a conversa** apaga as
  mensagens da sala.
- **O freio**: acima de 12 menções entre bots em 5 minutos, a sala segura as próximas até você
  escrever. As suas menções nunca são seguradas.

## O mapa do time

Um painel com quem fala com quem nas salas. Abra pelo ícone **Mapa do time** no topo da sala ou pelo
`⌘K` ("mapa"). Há um mapa por canvas.

- **As colunas**: você na primeira, quem você chamou na segunda, quem esses chamaram na terceira. A
  seta engrossa com o número de mensagens e apaga com o tempo. Um comando segurado aparece tracejado.
- **Última hora** e **Tudo**: o período de conversa que o mapa desenha.
- **O número numa seta** mostra aquelas mensagens. **Abrir na sala** leva à conversa.
- **Um bot** mostra o estado e quantos pedidos esperam na fila dele. Clicar nele mostra o que ele está
  fazendo agora e as ações.
- **A faixa do topo** junta o que espera você: uma pergunta aberta (**Responder**), um bot calado
  (**Ver**) e o freio da sala (**Soltar**).

### A fila de cada bot

- **Um pedido por vez**: o que chega com o bot ocupado espera na fila e é entregue quando ele termina
  o anterior. Os gatilhos entram na mesma fila.
- **O recibo** de cada pedido diz se ele está na fila ou se já foi respondido.
- **Tirar da fila** (o `x` ao lado do pedido) cancela o pedido antes de ele começar.
- Fechar o app esvazia as filas.

## Um bot que chegou pelo repositório

Um bot que veio num `git pull`, ou que mudou por fora do app, espera o seu sim **neste Mac** antes de
rodar. Ligado e desligado também valem só aqui. Um bot criado por outro bot espera o sim da mesma
forma.

## Pela voz

- *"Cria um bot que revisa meus PRs antes de abrir."*
- *"Chama o Revisor para olhar o login."*
- *"Manda na sala pro QA testar o checkout."*

Sem a palavra **sala**, *"manda pro Apolo revisar o login"* fala direto com o agente.

## O que os agentes fazem

Um agente lista, cria, liga, desliga e chama bots, e escreve e lê a sala. Um bot responde na sala,
guarda as próprias notas e propõe aprendizados. Veja [o agente chama colegas](o-agente-chama-colegas).
