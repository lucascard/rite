# The Rite — Roadmap MVP

> Survival roguelite top-down. Swift + SpriteKit. iPhone físico.
> Cultistas em acampamentos. Permadeath. Progressão infinita.

---

## Como usar este roadmap

Cada item é um **prompt de vibe coding** — você cola no Claude, ele implementa.
Siga a ordem. Cada bloco depende do anterior.
Detalhes de design de cada bloco estão em `DESIGN.md`.

---

## Bloco 1 — Fundação ✅ definido

> Objetivo: ver o personagem na tela e conseguir mover.

- [ ] **1.1** Criar projeto Xcode com SpriteKit + estrutura de pastas (`Scenes/`, `Nodes/`, `Systems/`, `UI/`, `Models/`)
- [ ] **1.2** Personagem como silhueta escura com olhos brancos — joystick fixo no canto inferior esquerdo, movimento 360°
- [ ] **1.3** Câmera travada no personagem, respeita bordas do mapa

---

## Bloco 2 — Mapa ✅ definido

> Objetivo: ter um mundo único e perigoso para explorar.

- [ ] **2.1** Geração aleatória do mapa — bioma floresta escura + ruínas do culto misturados
- [ ] **2.2** Obstáculos: árvores, pedras, paredes de ruína, altares — com slide collision
- [ ] **2.3** Escuridão total — só o raio de luz do jogador ilumina, sem mapa revelado
- [ ] **2.4** Acampamentos posicionados aleatoriamente, quantidade escala com dificuldade

---

## Bloco 3 — Tempo ⚠️ parcialmente definido

> Objetivo: sentir o tempo passando e a tensão crescendo.

- [ ] **3.1** Ciclo dia/noite — escurecimento gradual do ambiente
- [ ] **3.2** HUD de dias na tela
- [ ] **3.3** Comportamento noturno dos inimigos (a definir)

---

## Bloco 4 — Itens ⚠️ a definir

> Objetivo: ter algo para fazer no mapa além de andar.

- [ ] **4.1** Itens espalhados aleatoriamente no mapa
- [ ] **4.2** Pickup automático por colisão
- [ ] **4.3** HUD de inventário simples

---

## Bloco 5 — Inimigos ✅ definido

> Objetivo: sentir perigo ao explorar.

- [ ] **5.1** Cultistas em acampamentos com tocha central e símbolos rituais
- [ ] **5.2** Zona de aggro — cultistas atacam se jogador entrar ou atacar primeiro
- [ ] **5.3** Cultista causa dano ao encostar no jogador

---

## Bloco 6 — Vida e Morte ✅ definido

> Objetivo: fechar o loop — o jogo tem começo, meio e fim.

- [ ] **6.1** Barra de vida na HUD (único stat do jogador)
- [ ] **6.2** Jogador morre quando vida zera
- [ ] **6.3** Tela de morte — "Dia X — você morreu" + XP acumulado

---

## Bloco 7 — XP e Polish ✅ definido

> Objetivo: sentir que cada morte valeu alguma coisa.

- [ ] **7.1** XP por dias sobrevividos + itens coletados
- [ ] **7.2** Partículas de fogo nas tochas dos acampamentos
- [ ] **7.3** Unlock simples ao morrer (base da meta-progressão)
- [ ] **7.4** Teste completo no iPhone físico

---

## Próximas versões (pós-MVP)

### V2 — Meta-progressão
- Tela de unlocks entre runs
- Upgrades passivos permanentes
- Múltiplos saves

### V3 — Mundo vivo
- Dificuldade exponencial por dia
- Mais tipos de itens e biomas
- Variações de acampamento

### V4 — Hunt Mode
- Cultistas saem dos acampamentos e caçam o jogador
- Tom de horror — escuridão máxima, sons, tensão

### V5 — Multiplayer
- Coop online
- PvP — invasão de mundo alheio

---

## Stack

| | |
|---|---|
| Linguagem | Swift |
| Framework | SpriteKit |
| Plataforma | iOS (iPhone físico) |
| Testes | Xcode + iPhone via cabo |

---

## Conceito em uma frase

> Você acorda num mundo dominado por um culto canibal. Cada dia é mais difícil que o anterior. Você vai morrer — a questão é quanto tempo vai durar.
