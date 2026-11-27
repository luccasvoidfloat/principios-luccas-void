# Princípios do Luccas: como eu trabalho com o Claude (chat + Claude Code)

Este kit é a versão genérica do sistema que eu uso pra construir e manter o software da minha empresa sozinho, com o Claude como arquiteto/revisor e o Claude Code como executor. Tirei tudo que é da minha empresa (nomes, servidores, caminhos, domínios, clientes, detalhes de segurança). Onde havia algo específico, ficou um marcador `[ADAPTAR: ...]` dizendo o que vai ali.

## O que tem no kit

| Arquivo | Pra que serve | Onde vai |
|---|---|---|
| `00-LEIA-PRIMEIRO.md` | Este guia | Só pra você ler |
| `01-INSTRUCOES-DO-PROJETO.md` | As regras que o Claude segue em toda conversa do projeto | Campo "Instruções" do Projeto no claude.ai |
| `02-GUIDELINES.md` | O manual de comportamento técnico (pensar antes de codar, simplicidade, mudanças cirúrgicas, etc.) | Arquivo do Projeto + as seções 1–4 no `CLAUDE.md` do seu repositório |
| `03-LICOES.md` | Formato do arquivo de lições aprendidas + lições genéricas que valem pra qualquer stack | Arquivo do Projeto (e cresce com o tempo) |

## A ideia em uma analogia

Pensa numa obra. Você é o dono da obra: decide o que quer e confere se ficou bom. O Claude no chat é o arquiteto e o fiscal: desenha, escreve a especificação e inspeciona o que foi feito antes de aceitar. O Claude Code é a equipe de obra: executa a especificação no repositório. O fiscal nunca deixa você assinar o recebimento sem ter inspecionado ele mesmo.

Os arquivos de contexto são a pasta da obra que fica no canteiro: qualquer arquiteto que chegar amanhã lê a pasta e não precisa te perguntar tudo de novo.

## Como montar (passo a passo)

1. **Crie um Projeto no claude.ai** pro seu sistema.
2. **Instruções:** cole o conteúdo de `01-INSTRUCOES-DO-PROJETO.md` (já adaptado) no campo de instruções do Projeto.
3. **Arquivos:** suba `02-GUIDELINES.md` e `03-LICOES.md` (adaptados) como arquivos do Projeto. Com o tempo, adicione outros: um documento de operação (equipe, regras de negócio, preços), um mapa das frentes em andamento, um histórico.
4. **Memória:** ligue a memória e a busca em conversas anteriores nas configurações. Metade do método é o Claude buscar o que você já disse em vez de perguntar de novo.
5. **Repositório:** no `CLAUDE.md` da raiz do seu repo, coloque as seções 1–4 do `02-GUIDELINES.md`. É o que o Claude Code lê sozinho.
6. **Acesso ao código pelo chat (opcional, mas é o que faz a diferença):** um conector (MCP) que deixe o Claude do chat ler o repo, o schema do banco e os PRs. Sem isso, você vira o carteiro entre chat e Claude Code, colando diff pra lá e pra cá. Se você não tiver, o método funciona igual, só com mais copia-e-cola.

## O ciclo de trabalho

1. **Inventário:** antes de propor qualquer coisa, o Claude busca nas conversas antigas e lê o código real. Muita coisa "óbvia" já existe.
2. **Spec:** o Claude escreve a especificação com critérios verificáveis. Feature grande (>3 PRs) começa com um mapa do que existe vs. o que falta.
3. **Execução em lote:** você cola a spec no Claude Code (ou despacha pra onde ele roda). Ele faz todos os PRs empilhados de uma vez, sem mergear.
4. **Auditoria:** o Claude do chat lê os diffs e audita. Você não revisa código (se não for programador, nem tente: vai aprovar sem achar os erros).
5. **Merge e deploy:** só no fim, num bloco único, depois da auditoria.
6. **Lição:** o que deu errado de um jeito que vai se repetir vira uma linha no `03-LICOES.md`.

## Adaptar com o seu próprio Claude

Abra uma conversa nova no seu Projeto (com os 3 arquivos anexados) e cole isto:

```
Anexei 3 arquivos dos Princípios do Luccas, um kit de trabalho com Claude que um colega me passou: 01-INSTRUCOES-DO-PROJETO.md, 02-GUIDELINES.md e 03-LICOES.md. Eles têm marcadores [ADAPTAR: ...] onde entra informação minha.

Quero adaptar o kit pra minha realidade. Faça assim:
1. Leia os 3 arquivos inteiros.
2. Me entreviste, uma pergunta por vez, só sobre o que for necessário pra preencher os marcadores: meu negócio, minha stack, onde roda o meu código, como faço deploy, quem é a equipe, que ferramentas e conectores eu uso, se sei programar ou não.
3. Me diga quais regras do kit NÃO fazem sentido pra mim e sugira tirar (não quero regra que eu não vou usar).
4. No fim, me entregue os 3 arquivos INTEIROS já adaptados, prontos pra eu salvar, sem nenhum marcador [ADAPTAR] sobrando.
5. No 03-LICOES.md, mantenha só as lições genéricas que se aplicam à minha stack e deixe o resto da seção pronta pra eu ir preenchendo.
```

## O que eu tirei e por quê

Os originais tinham nomes da equipe e de sócios, nomes de clientes, endereço e nome de servidor, domínios e subdomínios, nome de banco e de usuário do banco, onde ficam os arquivos de segredo, como o meu provedor de pagamento valida webhooks e falhas de segurança que eu ainda não corrigi. Somado, isso é um mapa de como atacar o meu sistema, mesmo sem nenhuma senha. Por isso não troquei só os nomes por "DADO SENSÍVEL": reescrevi as regras e as lições no formato genérico, que é o que serve pra você de qualquer jeito.

As seções 1–4 do `02-GUIDELINES.md` são baseadas num `CLAUDE.md` público que circula na internet, inspirado nas observações do Andrej Karpathy sobre os erros típicos de LLMs programando. O resto é método meu, nascido de erro real.
