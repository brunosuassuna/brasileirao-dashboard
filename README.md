# ⚽ Brasileirão em dados

**E se o Brasileirão coubesse num modelo que se atualiza sozinho?**

Três temporadas da Série A (2024, 2025 e 2026) num dashboard que busca os dados direto da API toda vez que a página é aberta.

### 👉 [Ver o dashboard no ar](https://brunosuassuna.github.io/brasileirao-dashboard/)

![Mapa da temporada 2026: resultado de cada clube em cada rodada](docs/preview.jpg)

## 📋 Cinco perguntas, cinco abas

| Aba | Pergunta | O que mostra |
|---|---|---|
| **Campeonato** | Como está o campeonato? | Destaques, mapa da temporada e classificação |
| **Clube** | Como está a campanha de um clube? | Números do time, vizinhança na tabela e jogo a jogo |
| **Trajetória** | Que caminho cada time percorreu? | Posição rodada a rodada |
| **Mando de campo** | O quanto o mando pesa? | Aproveitamento em casa contra fora |
| **Quem faz gol** | Quem produz gol? | Ataque contra defesa e artilharia |

## ✨ Os visuais que mais gostei de construir

- 🗺️ **Mapa da temporada:** 20 clubes por 38 rodadas, cada célula colorida pelo resultado e as linhas ordenadas por classificação.
- 📈 **Trajetória na tabela:** eixo invertido e destaque por faixa: título, meio de tabela ou rebaixamento.
- 🎯 **Vizinhança:** na aba do clube, os dois acima e os dois abaixo dele.
- 🔍 **Dispersões:** casa contra fora e ataque contra defesa, comparando os 20 clubes em dois eixos ao mesmo tempo.

## 🛠️ Como funciona

```
API da ESPN  →  JavaScript no navegador  →  tabelas e gráficos em SVG
```

- HTML, CSS e JavaScript puros, num único arquivo. Sem bibliotecas, sem build, sem servidor.
- Os 12 meses de cada temporada são buscados em paralelo.
- Classificação, posição por rodada e artilharia são calculadas a partir dos jogos.
- Temporada, aba e clube ficam no endereço, então dá para compartilhar o link de um time.
- Tema claro e escuro conforme o sistema, e layout para celular.

## ▶️ Rodando na sua máquina

Baixe o repositório e abra o `index.html` no navegador. Só precisa de internet.

## ⚠️ Limitações

- **Rodada** é o n-ésimo jogo disputado por cada clube. A API não informa a rodada oficial, então jogos adiados deslocam a contagem.
- **Desempate:** pontos, vitórias, saldo e gols pró. Confronto direto e cartões não entram.
- **Artilharia** vem dos lances de cada partida, que em casos raros não batem com o placar.
- Punições e decisões de tribunal não são consideradas.
- A **API da ESPN** é pública, mas não é documentada: pode mudar sem aviso.

---

Projeto pessoal, sem vínculo com a CBF, a ESPN ou os clubes.
