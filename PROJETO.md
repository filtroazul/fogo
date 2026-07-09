# a travessia — coragem

joguinho-presente pra ela, sobre **coragem**. feito pra emocionar por sutileza, nunca pelo
óbvio. arquivo único: `index.html` (canvas 2D, mobile-first, mesmo motor do `aquarela`).

## a ideia

o mundo é o escuro. ela é uma **pessoinha de fogo** que atravessa o breu andando pra direita e
ilumina o chão por onde passa (a luz é do tamanho de uma pessoa, e mesmo assim decide até onde o
mundo existe). no caminho, **monstros de sombra** (espectros de fumaça encapuzados, com olhos
frios e tentáculos) sobem e tentam apagá-la, encolhendo a luz. mas ela não corre: **encara e
dizima** cada um num golpe de luz (clarão + onda de choque + o monstro se desfaz em brasas). no
fim, as brasas dos monstros viraram **estrelas**: cada medo que ela enfrentou é um ponto de luz
no céu. coragem = olhar o medo no olho e acender.

símbolo central = a **heroína de fogo** (não repete girassol/espelho/chagall/heliotropismo).

## fluxo (fases)

`start → intro (ela acende) → [abertura] → anda → monstro1 sobe → toque p/ acender → dizima →
[monstro1] → anda → monstro2 (chega mais perto, quase apaga) → dizima → [monstro2] → anda →
monstro3 (o maior/mais fundo) → dizima → [monstro3] → anda → amanhecer + estrelas → [fecho]`

- **monstro1** = um capítulo que ninguém viu, só ela; o medo tenta te fazer desistir antes de olhar de frente.
- **monstro2** = o que chegou mais perto, quase apagou (luz vira um fiapo); de perto ele descobre do que ela é feita.
- **monstro3** = o mais pesado/fundo; alude ao "e agora, josé?" do drummond (ela respondeu acendendo).
- **fecho** = olha pra trás: os monstros viraram constelação; o fogo que ela achou pequeno dava pra iluminar o mundo.

textos completos ficam no objeto `TEXTS` no topo do `index.html`. tom dela: minúsculo,
informal, sem travessão, alusão amarrada nela.

## arte / cenário

tudo procedural, sem assets: fundo em gradiente noite→amanhecer, **montanhas em parallax** (2
camadas), névoa à deriva, brilho de horizonte, poeira/brasas. heroína = corpo de fogo com
labaredas fluindo (cabelo de fogo), passada animada e rastro de brasas. monstro = fumaça em
camadas + tentáculos + garras + olhos frios; ao dizimar, racha de luz e explode em brasas.

## controles

andar: botões na tela (esq/dir) ou setas/A-D. **acender/dizimar o monstro**: tocar na tela
(ou espaço/enter) quando aparece "toque para acender". prosseguir texto: seta "prosseguir" /
enter / toque. mute no canto.

## pendências / notas

- 🎵 `musica.mp3` é **opcional**: se existir na pasta, toca em loop; se faltar, cai num pad
  sintetizado (web audio). pode largar uma trilha depois (algo baixo, quente, que cresce no fim).
- ritmo do texto ~20 caracteres/s (`S.text.shown+=dt*20` no `update`); dá pra acelerar/frear ali.
- ajuste fino possível: distâncias `D1..D4`, tamanho dos monstros em `spawnMonster`, força do
  golpe (`S.flash` / `S.shock` / `spawnEmbers`).

fonte de verdade = este arquivo. ler antes de mexer.
