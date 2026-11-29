# Fuga do Laboratório do Dr. Fatorial

Jogo digital no estilo Escape Room com problemas de Análise Combinatória do Ensino Médio. Projeto 2 da disciplina.

**Link do jogo:** `https://compariniluis.github.io/escape-room-combinatoria/`

**Equipe:** `Luis Fernando Comparini de Abreu`

## Como funciona

Você está preso no laboratório do Dr. Fatorial e precisa atravessar 5 salas. Cada sala tem um banco próprio de questões, sorteadas sem repetição. Para vencer, é preciso acumular 12 acertos.

| Fase | Sala | Nível | Acertos para avançar |
|---|---|---|---|
| 1 | Recepção | Fácil | 1 |
| 2 | Biblioteca | Básico | 2 |
| 3 | Sala de Máquinas | Intermediário | 2 |
| 4 | Cofre | Avançado | 3 |
| 5 | Portão Final | Difícil | 4 |

- Ao errar, aparece outra questão do mesmo nível e os acertos anteriores são mantidos.
- Derrota: 5 erros ou 20 minutos de tempo.
- Depois de cada resposta, a resolução da questão é mostrada.
- É possível iniciar uma nova partida ao final.
- Música de fundo e efeitos sonoros são gerados no navegador (Web Audio API), com botão para silenciar.

## Conteúdos matemáticos

Princípio Fundamental da Contagem, permutação simples e com repetição, permutação circular, arranjo simples, combinação simples e problemas com restrições. O banco completo, com respostas e resoluções, está em [BANCO_QUESTOES.md](BANCO_QUESTOES.md).

## Tecnologias

HTML, CSS e JavaScript puro, em um único arquivo (`index.html`), sem dependências além da fonte Bricolage Grotesque (Google Fonts, com fonte alternativa do sistema).

## Como rodar

Baixe o repositório e abra o `index.html` no navegador. Não precisa instalar nada.

## Como adicionar ou editar questões

No `index.html`, o banco é a constante `Q`: uma lista de 5 listas (uma por fase). Cada questão tem o formato:

```js
[`enunciado`, respostaCorreta, [errada1, errada2, errada3], `resolução`]
```

As alternativas são embaralhadas a cada exibição.

## Uso de Inteligência Artificial

O jogo foi desenvolvido com apoio de uma ferramenta de IA (Claude). As questões e resoluções foram verificadas pela equipe e conferidas por contagem direta em computador.
