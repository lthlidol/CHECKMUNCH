<p align="center">
  <img src="docs/img/banner.svg" alt="CHECKMUNCH em letras pixeladas amarelas sobre um tabuleiro neon, com peças de xadrez ciano de um lado e fantasmas rosa do outro" width="100%">
</p>

<p align="center">
  <b>Esqueça o xeque-mate. Aqui você joga pelo placar.</b><br>
  Um roguelike de xadrez com alma de fliperama, para Android.
</p>

<p align="center">
  <img src="https://img.shields.io/badge/status-pr%C3%A9--produ%C3%A7%C3%A3o-FF3CAC?style=flat-square&labelColor=050509" alt="Status: pré-produção">
  <img src="https://img.shields.io/badge/motor-Godot%204-00E5FF?style=flat-square&labelColor=050509" alt="Motor: Godot 4">
  <img src="https://img.shields.io/badge/plataforma-Android-39FF14?style=flat-square&labelColor=050509" alt="Plataforma: Android">
  <img src="https://img.shields.io/badge/joga-offline-FFE600?style=flat-square&labelColor=050509" alt="Joga offline">
</p>

> **Ainda não há versão jogável.** O projeto está em planejamento. O próximo passo é a Fase 0 do [roadmap](docs/ROADMAP.md).

## 🕹️ O jogo

Os fantasmas invadiram o **Gridverse**, um universo de tabuleiros digitais. Você comanda um pequeno exército de peças de xadrez e tem poucos movimentos para bater a meta de pontos de cada rodada.

As peças andam como no xadrez que você já conhece. O que muda é o objetivo: capturar na ordem certa, encadear combos e montar um conjunto de modificadores que faça o placar explodir.

- **Xadrez para pensar:** cada movimento custa energia, e ela acaba rápido.
- **Combos para construir:** peças, combos e modificadores se somam em cada jogada.
- **Fliperama para sentir:** pixel art, neon sobre preto e trilha chiptune.

Uma partida dura de 5 a 15 minutos, com o celular em pé e sem internet.

## 👾 Como se joga

```mermaid
flowchart LR
    A([Início da rodada]) --> B[Mova uma peça<br/>-1 energia]
    B --> C[Capture e pontue]
    C --> D[Fantasmas agem]
    D --> E{Energia acabou<br/>ou você encerrou?}
    E -- Não --> B
    E -- Sim --> F{Bateu a meta?}
    F -- Sim --> G[Moedas e loja]
    G --> A
    F -- Não --> H([Game over])
```

Um **setor** tem três rodadas e um chefão, que muda as regras do tabuleiro.

### O placar

```text
PONTOS = (BASE + BÔNUS) × MULTIPLICADOR
```

Um cavalo (25) captura um fantasma (+15), ganha 10 de bônus e está com multiplicador ×3:

```text
(25 + 15 + 10) × 3 = 150
```

O jogo mostra de onde veio cada ponto, para você entender a jogada e tentar uma melhor.

## ♟️ Seu exército

| Peça | Base | Movimento | Especialidade |
|:--|--:|:--|:--|
| ♟ Peão | 10 | 1 casa à frente, captura na diagonal | Força em sequência |
| ♞ Cavalo | 25 | Em L, salta peças | Capturas consecutivas |
| ♝ Bispo | 20 | Diagonais | Capturas na diagonal |
| ♜ Torre | 30 | Linhas e colunas | Capturas no mesmo eixo |
| ♚ Rei | 40 | 1 casa em qualquer direção | Fortalece quem está ao lado |

Você começa com 4 peões, 1 cavalo, 1 bispo, 1 torre e 1 rei, todos no tabuleiro. Um peão que chega à última linha ganha um bônus e volta à linha inicial.

A rainha (50) fica para depois do lançamento. Todos os valores são iniciais e vão mudar com os testes.

## 🗺️ Roadmap

| Fase | Nome | O que entrega | Status |
|:-:|:--|:--|:-:|
| 0 | Inserir ficha | Projeto Godot abrindo em um celular | ⬜ |
| 1 | Regras da casa | Movimentos de xadrez corretos | ⬜ |
| 2 | Placar | Pontuação, energia e combos | ⬜ |
| 3 | Primeira partida | Uma rodada jogável com formas simples | ⬜ |
| 🚦 | **É divertido?** | **Só avançamos se a resposta for sim** | ⬜ |
| 4 | Fantasmas | Dois tipos de inimigo | ⬜ |
| 5 | A run | Loja, modificadores e salvamento | ⬜ |
| 6 | Chefão | Um setor completo, do início ao fim | ⬜ |
| 7 | Neon | Arte, som, tutorial e polimento | ⬜ |
| 8 | Lançamento | Publicação na Play Store | ⬜ |
| 9 | Próximo nível | Rainha, chefões e modos novos | ⬜ |

O [roadmap completo](docs/ROADMAP.md) detalha o que é fácil, o que é difícil e o que falta decidir em cada fase, além das ideias que ficaram de fora.

## 🔧 Por dentro da máquina

- **Godot 4 e GDScript**, com testes em GUT.
- **Regras separadas da tela:** a lógica roda e é testada sem interface.
- **Conteúdo em dados:** peças, combos e modificadores ficam em arquivos `.tres`.
- **Aleatoriedade com seed:** a mesma seed reproduz a mesma situação.
- **Salvamento local em JSON**, sem conta e sem servidor.

## 🎨 Paleta

| Cor | Hex | Uso |
|:--|:--|:--|
| Preto profundo | `#050509` | Fundo |
| Amarelo arcade | `#FFE600` | Destaque |
| Ciano neon | `#00E5FF` | Peças |
| Rosa neon | `#FF3CAC` | Inimigos e alertas |
| Roxo elétrico | `#A855F7` | Modificadores |
| Verde digital | `#39FF14` | Energia e sucesso |
| Branco pixel | `#F5F5F5` | Texto |

Ícones e formas acompanham as cores, para que ninguém dependa só delas para jogar.

## 📜 Créditos

Inspirado no xadrez, em *Balatro* e em *Pac-Man*. CHECKMUNCH é um projeto independente, sem vínculo com os donos dessas marcas, e usa nomes, arte e sons próprios.
