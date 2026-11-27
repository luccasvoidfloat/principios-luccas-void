# princípios-luccas-void
kit-trabalho-ia

Um método pra construir e manter software com o Claude: o **Claude do chat** é o arquiteto e revisor, o **Claude Code** é o executor, e **você** decide e confere.

Analogia: você é o dono da obra, o chat é o arquiteto e fiscal, o Claude Code é a equipe de obra. Os arquivos deste repo são a pasta da obra: qualquer Claude novo lê e não precisa te perguntar tudo de novo.

## O que tem aqui

```
docs/
  00-LEIA-PRIMEIRO.md          guia do método + prompt pra adaptar
  01-INSTRUCOES-DO-PROJETO.md  modelo de instruções do Projeto no claude.ai
  02-GUIDELINES.md             manual de comportamento técnico
  03-LICOES.md                 formato + lições genéricas de erros caros
skill/
  kit-trabalho-ia/SKILL.md     a mesma coisa empacotada como skill
```

Os modelos têm marcadores `[ADAPTAR: ...]` onde entra a sua realidade.

## Jeito 1 — com a skill

1. Compacte a pasta `skill/kit-trabalho-ia` num .zip (a pasta inteira, não só o arquivo).
2. No claude.ai, em Configurações → Skills, faça upload do .zip e ative.
3. Numa conversa nova: "monta o kit de trabalho com IA pro meu projeto".
4. O Claude te entrevista e entrega os 3 arquivos adaptados.

## Jeito 2 — sem skill

1. Leia `docs/00-LEIA-PRIMEIRO.md`.
2. Crie um Projeto no claude.ai, anexe os arquivos 01, 02 e 03.
3. Cole o prompt que está no final do 00.

## Depois de adaptar

- `INSTRUCOES` → campo de instruções do Projeto
- `GUIDELINES` e `LICOES` → arquivos do Projeto
- Seções 1–4 do `GUIDELINES` → `CLAUDE.md` na raiz do seu repo
- Ligue memória e busca em conversas anteriores

## Crédito

As seções 1–4 do `GUIDELINES` se baseiam num `CLAUDE.md` público inspirado nas observações do Andrej Karpathy sobre erros típicos de LLMs programando. O resto nasceu de erro real em produção.
