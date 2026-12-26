# ⚽ Clube de Origem — Monte. Jogue. Vença.

Futebol roguelike de cartas para **Android**, em pixel art e **offline na
partida** — internet só para verificar e baixar atualização, se você quiser.

**Versão atual: v0.10.4.55**

⬇️ **[Baixar a versão mais recente](https://github.com/Mfelipy9/clube-de-origem-releases/releases/latest)**
— instale por cima da anterior, o progresso é mantido.

📖 **[Wiki do jogo](https://fc-tourney-hub.lovable.app/wiki)** — modos,
builds, cartas, clubes e troféus explicados.

![Tela de abertura do Clube de Origem](imagens/abertura.png)

## Novidades da v0.10.4.55

**Modo Técnico sem escolha de dificuldade — agora ela é crescente.**
Em Carreira, Copa, Brasileirão, Amistoso e Expedição, no 5×5 e no 11×11,
acabou o seletor Fácil/Normal/Elite do técnico: começa leve e o técnico
adversário monta cada vez melhor a build dele conforme você avança
(rodada, fase, parada da Expedição ou progresso da conta e sequência de
vitórias no amistoso), com a recompensa subindo de ×0,85 para ×1,30.
O modo jogador mantém Fácil/Normal/Elite.

Correções de tela:

- Faixa de elemento (▲ FOGO, ❄ GELO, ⚡ RAIO, 🌬 VENTO) e faixa EVENTO
  inteiras na carta grande do draft e na coleção, sem o custo por cima.
- Coleção fora de partida acesa e legível — cinza é só carta bloqueada —
  e tocar numa carta abre o detalhe dela.
- Escolha de relíquia com as 3 opções lado a lado, sem rolar a tela.

![Amistoso do técnico: dificuldade crescente, sem seletor](imagens/tecnico-progressivo.png)

![Escolha de relíquia com as 3 opções](imagens/reliquias.png)

## O que é o jogo

Não ganha quem tem o dedo mais rápido: ganha quem **montou a build certa**.
Os atletas se movimentam sozinhos e você decide com as cartas do baralho que
montou — energia, custo, tags, sinergias e combos. Entre partidas tem draft
1 de 3, oficina para fundir e melhorar cartas, desbloqueios e mercado: a
build cresce de um jeito diferente a cada temporada.

Build bagunçada sofre, build boa voa e goleia — e existem builds absurdas
escondidas para descobrir jogando, sem receita pronta.

![Tela inicial do jogo](imagens/home.png)

## Dois jeitos de jogar

### 🧑 Modo Jogador — 5×5

Você é o protagonista em campo. Dois tempos, juiz na lateral, faltas,
impedimento, cartões, lesões e substituições. Sem analógico: toque, gesto e
cartas decidem o lance.

![Partida do Modo Jogador](imagens/modo-jogador.png)

### 🧠 Modo Técnico — 5×5 ou 11×11

Duelo de builds por turnos, em aba própria. O jogo para para você montar a
jogada em leque — até 3 cartas, na ordem certa, dentro da energia — você
lança e os pontinhos jogam. O técnico adversário responde com a build dele:
counter no meio do lance, domínio que sobe e desce, carta da virada e draft
entre partidas. São **30 builds de técnico** para desbloquear e dominar.

![Partida do Modo Técnico 11×11](imagens/modo-tecnico.png)

## Modos

- **Amistoso** — partida rápida contra qualquer clube, casa ou fora. No
  jogador, dificuldade Fácil/Normal/Elite; no técnico, dificuldade
  crescente pelo progresso da conta. Critério de empate configurável.
- **Carreira** — liga com **17 clubes fictícios** e 17 rodadas (uma folga para cada clube), mercado,
  contratos, patrocínios e eventos. Terminou? A temporada recomeça mais
  difícil, até +10.
- **Copa** — mata-mata com chaveamento visual; empate se resolve na
  prorrogação e nos pênaltis, cobrança a cobrança.
- **Brasileirão** — pontos corridos avulso, com tabela e premiação.
- **🗺️ Expedição** — run roguelike só do Modo Técnico: seed copiável para
  repetir ou compartilhar a mesma run, prancheta que zera a cada expedição,
  mapa ramificado, 3 corações e uma lenda fictícia esperando no fim.

Cada modo e cada papel têm seu save, sua prancheta e suas cartas separados —
nada vaza de um para o outro.

## Seu clube, do seu jeito

- **Meu Time** com formações, banco e fotinha de cada jogador — são **132
  rostos em pixel art** entre elenco, mercado, atletas e técnicos/técnicas.
- **Mercado** com 72 jogadores fictícios para contratar, vender e montar o
  elenco que combina com a sua build.
- **14 builds de jogador** e **186 cartas**, todas com arte própria — incluindo
  cartas de elemento (Fogo, Gelo, Raio e Vento, sem fraqueza entre eles),
  cartas de evento com regra ATIVA/BASE e **27 cartas de comando** do técnico.
- **18 relíquias da temporada** para escolher 1 de 3 nas rodadas 5, 10 e 15
  da Carreira (máximo de 3), valendo só dentro da temporada.
- **Meu Estádio** para melhorar por fases, escudos para colecionar e um
  editor para desenhar o seu.
- **Sala de Troféus** com vitrine em deslize infinito: troféu bloqueado fica
  apagado, conquistado acende colorido.
- Pênaltis jogáveis, clima por partida, torcida com ritmo próprio em cada
  estádio e músicas originais.
- Save no aparelho, com exportar/importar e backup automático.

![Meu Time com as fotinhas dos jogadores](imagens/meu-time.png)

![Mercado de jogadores](imagens/mercado.png)

## Sobre

Clubes, jogadores e técnicos são **fictícios**, sem nome, escudo ou marca
real, e **sem dinheiro real** — tudo se ganha jogando.

**Responsável pelo jogo: Felipy.**
Desenvolvido com Viet - Felipy, programação, sistemas de build/cartas, arte em pixel art, sons, testes e versões.

Este repositório é o canal público de downloads: aqui ficam o APK de cada
versão oficial e o `version.json`, que o jogo consulta para avisar de versão
nova. O código fica em repositório privado.
