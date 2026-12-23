# Roadmap do CHECKMUNCH

Plano baseado na Documentação Técnica e de Produção v0.1.

**Legenda:** 🟢 mais fácil · 🔴 mais difícil · 🟡 precisa da decisão ou aprovação do dono do projeto

- [Decisões aprovadas](#decisões-aprovadas)
- [Decisões pendentes](#decisões-pendentes)
- [Fases](#fases)
- [Triagem das ideias](#triagem-das-ideias)

## Decisões aprovadas

| # | Decisão |
|:-:|:--|
| D1 | O bispo entra no MVP. |
| D2 | O peão que chega à última linha ganha um bônus e volta à linha inicial. |
| D3 | O exército inteiro começa no tabuleiro: 4 peões, 1 cavalo, 1 bispo, 1 torre e 1 rei. |

## Decisões pendentes

Nada nesta tabela está decidido. A coluna "Recomendação" é uma proposta.

| # | Pergunta | Recomendação | Até |
|:-:|:--|:--|:-:|
| D4 | Movimento sem captura vale pontos? | Não. Ele pode preparar um combo para a próxima captura. | Fase 2 |
| D5 | Multiplicadores somam ou multiplicam entre si? | Somam os acréscimos: ×2 e ×3 viram ×4, não ×6. | Fase 2 |
| D6 | A ordem dos modificadores importa? | Não no MVP. Veja o [problema 1](#problemas-encontrados-no-documento). | Fase 2 |
| D7 | Por que continuar ou parar depois de bater a meta? | Parar converte a energia restante em moedas. | Fase 2 |
| D17 | Com o bispo aprovado, a Caçada Diagonal entra no MVP? O documento a deixava para quando o bispo chegasse. | Sim, como sexto combo. | Fase 2 |
| D8 | Quantos fantasmas aparecem, e eles são repostos? | Começar com 6 e repor até haver pelo menos 4. | Fase 3 |
| D9 | **O protótipo é divertido?** | Só o teste responde. Se não for, voltamos às Fases 2 e 3. | Fim da Fase 3 |
| D10 | Fantasmas capturam peças? | Um tipo só bloqueia. O outro captura e avisa um turno antes. | Fase 4 |
| D11 | A peça capturada some para sempre? Perder o rei encerra a run? | A peça volta na rodada seguinte. Só não bater a meta causa derrota. | Fase 4 |
| D12 | Quais são os 4 modificadores que faltam? | Um para torre, um para peão, um para rei e um de moedas. | Fase 5 |
| D13 | Qual será o nome do chefão? "Fantasma Azul" também é um modificador. | O Arquiteto, que bloqueia casas. | Fase 6 |
| D14 | Jogo pago ou gratuito? | Pago, sem anúncios e sem compras. | Fase 7 |
| D15 | Quem produz a arte e o áudio, e com qual orçamento? | Aprovar uma peça e um fantasma antes de produzir o resto. | Fase 7 |
| D16 | Qual é a licença do repositório, que hoje é público? | Definir antes de receber código de terceiros. | Fase 0 |

## Fases

### Fase 0: Inserir ficha

- 🟢 Criar o projeto Godot 4, em retrato, com a estrutura de pastas.
- 🟢 Configurar o GUT com um primeiro teste.
- 🔴 Configurar a exportação para Android (SDK, assinatura e teste em aparelho real).
- 🟡 D16, licença. Também é preciso ter um celular Android para o teste.

**Pronto quando:** o APK abre em um celular real.

### Fase 1: Regras da casa

- 🟢 Tabuleiro 8×8 e movimentos do cavalo e do rei.
- 🟢 Peças definidas em arquivos `.tres`.
- 🟢 Retorno do peão à linha inicial.
- 🔴 Bloqueios da torre e do bispo, bordas e captura diagonal do peão, tudo com testes.
- 🟡 Nada pendente: D1, D2 e D3 foram aprovadas.

**Pronto quando:** todos os movimentos passam nos testes, sem interface.

### Fase 2: Placar

- 🟢 Energia, meta e encerramento antecipado.
- 🟢 Fórmula `(base + bônus) × multiplicador`.
- 🔴 Detecção de 5 combos (ou 6, conforme a D17) a partir do histórico de jogadas.
- 🔴 Registro da origem de cada ponto.
- 🟡 D4, D5, D6, D7 e D17.

**Pronto quando:** o exemplo do cavalo resulta em 150 e cada combo tem um teste.

### Fase 3: Primeira partida

Usa formas simples e fantasmas parados. O documento só traz inimigos na fase seguinte, mas sem alvos não há capturas e não dá para avaliar a diversão.

- 🟢 Desenhar o tabuleiro, as peças e o placar.
- 🟢 Tela de vitória e de derrota.
- 🔴 Toque confortável em telas pequenas, com destaque das casas válidas.
- 🔴 Mostrar a pontuação passo a passo sem atrasar o jogo.
- 🟡 D8 no início e D9 no fim.

**Pronto quando:** uma pessoa de fora joga, entende por que pontuou e quer repetir.

> 🚦 **Parada obrigatória.** Nada de arte final ou conteúdo novo antes do "sim" na D9.

### Fase 4: Fantasmas

- 🟢 Tipo 1, que ocupa casas e bloqueia o caminho.
- 🔴 Tipo 2, que persegue peças com regras previsíveis.
- 🔴 Mostrar a próxima ação de cada fantasma.
- 🟡 D10 e D11.

**Pronto quando:** o jogador consegue prever o que cada fantasma fará.

### Fase 5: A run

- 🟢 Moedas, recompensas e sequência de 3 rodadas.
- 🟢 Loja básica.
- 🔴 8 modificadores que funcionem bem juntos.
- 🔴 Salvamento entre rodadas, com versão, gravação segura e cópia de reserva.
- 🔴 Simulador que joga milhares de rodadas para encontrar combos quebrados.
- 🟡 D12. Aprovar também os preços e as metas ajustadas pelo simulador.

**Pronto quando:** dá para jogar a run, fechar o app e continuar.

### Fase 6: Chefão

- 🟢 Tela de fim de run, com estatísticas.
- 🔴 Chefão que bloqueia casas sem deixar o jogador preso.
- 🟡 D13.

**Pronto quando:** existe um setor completo, com 3 rodadas e um chefão que dá para vencer.

### Fase 7: Neon

- 🟢 Menu, volumes separados e opção de reduzir efeitos.
- 🟢 Efeitos sonoros curtos.
- 🔴 Arte final, animações rápidas e trilha chiptune.
- 🔴 Tutorial curto e 60 FPS em aparelho de entrada.
- 🟡 D14 e D15. Aprovar também o estilo visual.

**Pronto quando:** pelo menos 5 pessoas jogam sem travar e sem ajuda.

### Fase 8: Lançamento

- 🟢 Ícone, capturas de tela e descrição da loja.
- 🟢 Política de privacidade e classificação indicativa.
- 🔴 Testes em pelo menos 3 aparelhos e adequação às exigências atuais da Play Store.
- 🟡 Conta de desenvolvedor, guarda da chave de assinatura, preço, checagem do nome e aprovação para publicar.

**Pronto quando:** o jogo está disponível na Play Store.

### Fase 9: Próximo nível

- 🟢 Rainha, modo infinito e conquistas locais.
- 🔴 Novos chefões, desafio diário, desbloqueios e tradução.
- 🟡 Escolher as prioridades com base no retorno dos jogadores.

## Triagem das ideias

### ✅ Valem a pena

| Ideia | Por quê |
|:--|:--|
| Pontos no lugar do xeque-mate | É o que torna o jogo único. |
| Energia limitada | Dá peso a cada movimento e evita partidas sem fim. |
| Combos e modificadores | Criam a vontade de jogar mais uma run. |
| Origem dos pontos na tela | Sem ela, ninguém entende o placar. |
| Fantasmas previsíveis | Permitem planejar, como no xadrez. |
| Lógica separada da tela e seed | Tornam possíveis os testes e o simulador. |
| Simulador de partidas | Encontra desequilíbrios antes dos jogadores. |

### 🔧 Boas, mas precisam de ajuste

| Ideia | Ajuste proposto |
|:--|:--|
| Combo Salto Fantasma | Exigir 2 capturas seguidas de cavalo. Hoje, toda captura de cavalo ativa. |
| Combo Xeque Arcadiano | Valer só para capturas do rei. "Peça de alto valor" é vago. |
| Marcha dos Peões | O terceiro movimento guarda ×3 para a próxima captura (depende da D4). |
| Coroa Dourada | Adiar até a rainha existir. |
| 5 raridades | Usar 3 no MVP. Com 8 modificadores, 5 níveis ficam vazios. |
| Trilha que acelera | Começar com uma faixa normal e uma de chefão. |

### ⏳ Só depois do lançamento

Rainha, modo infinito, desafio diário, conquistas, desbloqueios permanentes, tradução e os chefões Fantasma Roxo e Rei Fantasma.

### ❌ Cortadas

| Ideia | Motivo |
|:--|:--|
| Multiplayer | Exige servidor e outro equilíbrio. Contradiz a proposta solo e offline. |
| SQLite | Dependência extra para salvar poucos dados. JSON resolve. |
| Anúncios com recompensa | Quebram o ritmo e ameaçam o equilíbrio e o modo offline. |
| Portal arcade | Mexe na movimentação, que o próprio documento trata como regra fundamental. |
| Tabuleiro corrompido | Repete o papel dos chefões. |
| Loja secreta e máquina de prêmios | Repetem a loja sem criar decisões novas. |
| Chefão Fantasma Vermelho | "Capturas mais difíceis" não define uma regra. |
| Desfazer movimento | Permitiria espiar a reação dos fantasmas. Melhor mostrar a prévia dos pontos. |
| Arrastar e soltar | Segundo controle para manter. O toque já resolve. |
| Planilha que exporta `.tres` | O editor do Godot já edita esses arquivos. |
| Telemetria em arquivo | O simulador e os testes com pessoas cobrem essa necessidade. |

### Problemas encontrados no documento

1. **A ordem dos modificadores não faz diferença.** O documento a chama de decisão estratégica. Porém, somar todos os bônus e depois aplicar todos os multiplicadores dá o mesmo resultado em qualquer ordem. Para ela importar, cada slot precisaria ser resolvido por completo antes do próximo.
2. **O tabuleiro não cabe como descrito.** Oito casas de 48 dp ocupam 384 dp, mas a tela-base tem 360. Com 75% da largura, cada casa teria cerca de 34 dp. A proposta é usar quase toda a largura, com casas de 44 dp.
3. **Falta definir de onde vêm os fantasmas.** Sem quantidade nem reposição, não dá para calibrar as metas (D8).
4. **Encerrar cedo não é uma escolha.** Depois da meta, continuar não traz ganho nem risco definidos (D7).
