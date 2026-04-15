# The Rite — Design Document

> Decisões de design confirmadas em sessão de descoberta.
> Cada seção representa um bloco do roadmap com detalhes técnicos e visuais.

---

## Conceito

Survival roguelite top-down. Você acorda num mundo controlado por um culto canibal ritualístico.
Cada dia que passa o mundo fica mais perigoso. Você vai morrer — a questão é quanto tempo vai durar.

**Referências:** Don't Starve + Project Zomboid + 9 Kings
**Tom:** perturbador, assustador, único. Pode dar medo.
**Plataforma:** iOS — iPhone físico
**Stack:** Swift + SpriteKit

---

## Identidade Visual

- Estética escura com detalhes dourados — tochas, sombras longas, símbolos antigos
- Vibe: Elden Ring meets Don't Starve
- Personagem: silhueta escura com olhos brancos, figura sombria sem rosto definido
- Cultistas: figuras com capuz, tochas, acampamentos com símbolos rituais
- Iluminação: mundo em escuridão total — só o raio de luz do jogador ilumina

---

## Bloco 1 — Fundação

### Controles
- **Joystick virtual fixo** no canto inferior esquerdo
  - Fixo (não flutuante) — essencial para combate intenso, polegar sabe onde está
  - Direção 360°

### Personagem
- Silhueta escura com olhos brancos brilhantes
- Figura sombria — sem detalhes no MVP, só forma humana
- Animação simples: idle + caminhada (pode ser placeholder)

### Câmera
- Travada no personagem — sem delay, sem lag
- Respeita os limites do mapa — não mostra além da borda

### Estrutura de pastas (otimizada para vibe coding com IA)
```
TheRite/
├── Scenes/          # GameScene, MenuScene, DeathScene
├── Nodes/           # PlayerNode, EnemyNode, ItemNode, CampNode
├── Systems/         # TimeSystem, CombatSystem, XPSystem, MapSystem
├── UI/              # HUD, Joystick, InventoryBar, DayCounter
└── Models/          # GameState, PlayerData, ItemData, EnemyData
```

---

## Bloco 2 — Mapa

### Visual do terreno
- **Mistura de biomas:** floresta densa escura + ruínas e templos do culto
- Áreas de grama/terra escura alternando com pedra/altares/paredes de ruína
- Gerado aleatoriamente a cada run — layout único sempre

### Obstáculos
- Natureza: árvores densas, pedras, raízes
- Culto: paredes de pedra, altares, estacas rituais, cercas de osso
- Mistura orgânica — o culto contaminou a natureza

### Visibilidade
- **Escuridão total** fora do raio de luz do personagem
- Jogador só vê o que seus "olhos alcançam" — círculo de luz ao redor
- Sem mapa revelado — cada área é descoberta em tempo real
- Tensão: cultistas podem estar a 2 passos sem você saber

### Tamanho do mapa (MVP)
- Pequeno — mas gerado aleatoriamente
- Suficiente para 1-2 minutos de exploração antes de encontrar perigo
- Escala com dificuldade nas versões futuras

### Acampamentos
- Quantidade aleatória, escala com dificuldade do dia atual
- Posicionados em pontos do mapa, não adjacentes ao spawn do jogador
- Cada acampamento tem: cultistas, tocha central, símbolos rituais ao redor

### Colisão
- **Slide collision** — personagem desliza pela borda dos obstáculos
- Fluido para combate — não trava em cantos

---

## Bloco 3 — Tempo
> Detalhes a confirmar

- Ciclo dia/noite com escurecimento gradual do céu
- Contador de dias na HUD
- Duração de um dia: a definir
- Comportamento noturno dos inimigos: a definir

---

## Bloco 4 — Itens
> Detalhes a confirmar

- Itens no chão espalhados aleatoriamente
- Pickup automático por colisão
- Tipos: a definir
- Sistema de uso: a definir

---

## Bloco 5 — Inimigos

### Comportamento padrão
- Cultistas ficam **dentro dos acampamentos** — não saem por padrão
- Só atacam se o jogador **entrar na zona de aggro** ou **atacar primeiro**
- Tensão passiva: chegar perto é arriscado mesmo sem ser visto

### IA dos inimigos
- Irracional por design — sem estratégia, puramente reativa
- Base para integração de IA real futuramente (comportamentos mais complexos)

### Modo futuro — Hunt Mode
- Cultistas saem dos acampamentos e caçam o jogador ativamente
- Tom de horror — escuridão aumentada, tensão máxima

---

## Bloco 6 — Vida e Morte

### Stats do jogador
- Só **vida (health)** — sem fome, sem sanidade no MVP
- Simples por design — foco no combate e exploração

### Morte
- Permadeath — morreu, perdeu tudo da run
- Tela de morte: "Dia X — você morreu" + XP acumulado
- Desbloqueia algo para a próxima run (meta-progressão)

---

## Bloco 7 — XP e Meta-progressão

### XP
- Ganho por: dias sobrevividos + itens coletados
- Exibido na tela de morte

### Meta-progressão entre runs
- **Unlocks:** novas classes ou personagens jogáveis
- **Upgrades passivos:** fica levemente mais forte a cada morte
- Persiste entre runs — cada morte tem valor

---

## Versões Futuras

### V2 — Meta-progressão completa
- Tela de unlocks entre runs
- Múltiplos saves

### V3 — Mundo vivo
- Dificuldade exponencial por dia
- Mais tipos de itens e biomas
- Variações de acampamento

### V4 — Hunt Mode
- Cultistas caçam o jogador
- Horror real — escuridão máxima, sons, tensão

### V5 — Multiplayer
- Coop online
- PvP — invasão de mundo alheio

---

## Decisões em aberto

- Duração real de 1 dia de jogo
- O que muda à noite (só visual ou mecânica?)
- Tipos de itens no MVP
- Sistema de uso dos itens
- Como funciona o combate (botões, direção)
- HUD de dias (contador, barra, ícone?)
