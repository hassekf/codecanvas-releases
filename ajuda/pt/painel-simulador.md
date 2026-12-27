---
slug: painel-simulador
titulo: O simulador de iPhone
resumo: Um iPhone rodando dentro do canvas, com toque e teclado, ao lado do agente que está escrevendo o app.
area: paineis
nivel: basico
---

Abre pelo `⌘K` (digite "simulador" ou "iphone"). Precisa do **Xcode** instalado: o simulador vem com
ele.

O painel abre mostrando a lista de aparelhos deste Mac, com um ponto verde nos que já estão ligados.
Escolher um aparelho desligado leva alguns segundos (ele liga por inteiro, como ligaria pelo Xcode);
um já ligado aparece na hora.

## Mexer no aparelho

- **Tocar**: clique na tela.
- **Arrastar e deslizar**: clique e arraste. Os gestos do sistema funcionam: arrastar de baixo para
  cima volta à tela inicial, do topo para baixo abre a Central de Notificações, da borda lateral
  volta uma tela.
- **Escrever**: clique na tela uma vez e digite. O que você digitar vai para o aparelho, e não para o
  canvas. Atalhos com `⌘` continuam sendo do app.
- **Mover o painel**: arraste pela **moldura preta** em volta da tela. A tela é do aparelho; a
  moldura é a alça.

No menu de clique direito ficam os botões físicos (**Início**, **Travar a tela**), a troca de
aparelho, **Abrir no Simulador do Xcode** e **Desligar o aparelho**.

## O aparelho continua ligado depois

Fechar o painel não desliga nada — o aparelho segue de pé, como seguiria se você o tivesse aberto
pelo Xcode. Quem desliga é você, pelo menu do painel.

O mesmo vale ao contrário: um aparelho que você já tinha ligado pelo Xcode aparece aqui com o ponto
verde e abre na hora.

## Dentro ou fora

**Abrir no Simulador do Xcode** entrega aquele aparelho para a janela de sempre. As duas coisas
mostram o mesmo aparelho, então não é uma cópia: é o mesmo telefone, visto de outro lugar.

### Onde um agente abre um app iOS

Peça a um agente para rodar um app iOS e ele usa o **Simulador do Xcode**, fora do canvas. Este
painel entra quando você pede o simulador **aqui dentro**.

Para inverter: **Configurações › Simulador › O aparelho abre**, com as opções *No Simulador do
Xcode* (o padrão) e *No painel do canvas*. A escolha decide só o que o agente faz quando você não
disse — pedir o outro funciona sempre, nos dois modos.

## Solto da grade, sobra o celular

Com o canvas em arranjo automático, o cabeçalho tem o botão **Soltar da grade**. Fora da grade e sem
seleção, o painel perde o cabeçalho e a borda, e fica só o aparelho pousado no canvas, com o fundo
aparecendo em volta dele.

## Quem está mexendo

Ao lado do nome do aparelho, no alto do painel, aparece o nome de quem mexeu nele por último. Os
agentes deste canvas podem ver a tela e tocar nela sozinhos — é assim que você sabe de quem é a mão
quando o aparelho se move enquanto você olha. Veja
[o agente mexe no canvas](o-agente-mexe-no-canvas).

## Quando não aparece nada

- **O Xcode não está instalado**: só as ferramentas de linha de comando não bastam; o simulador vem
  no Xcode completo.
- **Nenhum simulador encontrado**: crie um aparelho no Xcode, em Window › Devices and Simulators.
- **Não foi possível falar com o motor de simuladores**: acontece quando uma versão nova do Xcode
  muda alguma peça por dentro. O botão **Abrir no Simulador do Xcode** continua funcionando.
