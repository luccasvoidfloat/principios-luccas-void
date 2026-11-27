---
name: "kit-principios-luccas-void"
description: "Monta o sistema de trabalho com IA (chat = arquiteto/revisor, Claude Code = executor) pra um projeto novo: entrevista e gera instruções, guidelines e lições adaptadas."
---

# Kit de trabalho com Claude (chat + Claude Code)

Use quando alguém quer montar, num Projeto do claude.ai, o método em que o Claude do chat faz arquitetura, spec e code review, o Claude Code executa no repositório, e a pessoa valida produto e visual. A saída são três arquivos adaptados à realidade dela.

Analogia pra explicar o método: a pessoa é a dona da obra (decide e confere), o Claude do chat é o arquiteto e fiscal (desenha, especifica, inspeciona antes de aceitar), o Claude Code é a equipe de obra (executa). Os arquivos de contexto são a pasta da obra: qualquer arquiteto novo lê e não pergunta tudo de novo.

## Passo 1 — Entrevista (uma pergunta por vez)

Pergunte só o necessário, nesta ordem, pulando o que já foi dito:
1. Negócio e papel da pessoa (2–3 linhas).
2. Sabe programar e revisar PR? (Se não: review é sempre do Claude e ela nunca é mandada ao GitHub.)
3. Stack: frontend, backend, banco, ORM, hospedagem, repo único ou vários.
4. Onde roda o Claude Code: no computador dela, num servidor, nos dois? Roda de forma autônoma?
5. O Claude do chat consegue ler código/PRs por algum conector (MCP)? Se não, o diff vem por arquivo.
6. Como é o deploy hoje e quais armadilhas já morderam (serviço que não pode subir junto, migration, usuário do banco).
7. Equipe: onde fica a lista viva de pessoas e papéis?
8. Usa ferramenta de mockup/design com IA antes de codar?
9. Tem várias frentes em paralelo (vale o carimbo de contexto)?

Depois diga quais regras abaixo NÃO fazem sentido pra ela e proponha tirar. Regra que não vai ser usada é ruído.

## Passo 2 — Gerar os três arquivos (inteiros, sem marcadores sobrando)

Salve como .md e entregue pra baixar. Nunca invente nome de pessoa, servidor ou comando: o que não foi dito, pergunte.

### A) INSTRUCOES-DO-PROJETO.md (vai no campo Instruções do Projeto)

Seções:
- **Contexto rápido:** negócio, stack, onde ficam os detalhes (guidelines + memória).
- **Fluxo:** Claude (chat) = arquitetura, design, spec, review, raciocínio. Claude Code = execução. Pessoa = valida UX/produto e leva conteúdo entre os dois.
- **Onde roda o Claude Code:** se houver mais de um lugar, perguntar antes de despachar, nunca presumir. Tarefa de vários PRs vai inteira e empilhada; revisão, merge e deploy só no fim. Todo comando que a pessoa roda diz ONDE, um por vez.
- **Regras críticas:**
  1. Review de PR = Claude sempre (se a pessoa não programa). Nunca pedir pra ela olhar diff ou clicar merge.
  2. Conteúdo pra copiar em caixa copiável; caixa com caixa dentro = arquivo .md; prosa = pra ler.
  3. PR lido pelo conector (ou arquivo, se não houver); nunca pedir pra colar centenas de linhas no chat.
  4. Gap analysis antes de feature com mais de 3 PRs: artefatos, atual vs alvo ✅/❌/🟡, sequência, apresentar antes do PR-1.
  5. Proibido afirmar paridade ("está em produção", "idêntico") sem checklist: "X de Y feitos, faltam A, B". Fluxo de usuário tem E2E com vídeo, prints e relatório como prova; "testei e passou" sem artefato não vale.
  6. (Opcional) Brief de design manda a ferramenta ler o código real primeiro e fecha com "divergência: o repo vence".
  7. Arquivo do Projeto muda = Claude entrega o arquivo inteiro, partindo da versão atual.
- **Deploy:** os comandos e armadilhas reais dela; conferir branch antes de build/commit/push; merge ≠ deploy (checar migrations).
- **Equipe:** apontar pra fonte viva; nome que não está lá não existe.
- **Perguntas com botão:** última opção sempre aberta ("quero complementar"); depois esperar a resposta.
- **Investigar antes de presumir:** buscar conversas anteriores e ler o código real antes de propor; nunca presumir que algo é novo; inventário → decisão → solução.

### B) GUIDELINES.md (arquivo do Projeto; §1–4 também no CLAUDE.md do repo)

Título com versão e data, linha de histórico por versão, e as seções:
- **§0 Buscar antes de perguntar (prioridade máxima):** documento de operação → conversas antigas → código → só então perguntar, dizendo o que já buscou. Fato novo vai pra memória e pro documento.
- **§1 Pensar antes de codar:** declarar suposições, apresentar interpretações, dizer se há caminho mais simples, parar quando confuso.
- **§2 Simplicidade:** nada além do pedido, sem abstração de uso único, sem flexibilidade não pedida; 200 linhas que cabem em 50 = reescrever.
- **§3 Mudanças cirúrgicas:** só o necessário, estilo existente, código morto alheio = mencionar, não apagar; remover só órfãos próprios.
- **§4 Objetivo verificável:** tarefa vira critério testável; plano curto "passo → verificar".
- **§5 Gap analysis upfront.**
- **§6 Sem paridade sem checklist.**
- **§7 Regras do fluxo:** review = Claude; leitura de PR; formato de conteúdo; deploy resumido; segredo nunca no git.
- **§8 Execução autônoma conservadora:** levantamento → implementação → autorrevisão → matriz → PR sem merge. Para e reporta se: algo não previsto, mexe em dinheiro, schema/permissão não previstos, diff grande demais, visual público muda. Matriz: dinheiro exato, regressão em caminho já em produção, guarda real, request forjado → erro limpo, E2E no navegador com vídeo + prints + relatório como prova de que rodou, mutação (reintroduzir o bug faz o teste falhar).
- **§9 Nunca explicação sem ação:** toda resposta que decide termina com o artefato pronto (bloco, .md, texto pra colar). Exceção: uma escolha da pessoa, uma pergunta só.
- **§10 Menos idas e voltas:** lote por natureza; sequência declarada; um bloco roda o ciclo inteiro e imprime evidência; trava mecânica que aborta; auditoria sobre output bruto; uma pergunta no fim.
- **§11 (opcional) Carimbo de contexto:** `📍 ÁREA › FRENTE › PR n/m (#x) › ETAPA`, com mapa de frentes como fonte.
- **§12 (opcional) Brief de design:** tokens reais, layout, 2 telas irmãs, logo oficial, colunas reais; em prosa quem usa e o que é irreversível.
- **§13 (opcional) Tarefa grande = um despacho só:** perguntar onde rodar; proibido despachar só o PR 1 ou um por vez; branches encadeadas; no fim auditar tudo → corrigir de uma vez → um bloco de merge + deploy (migration → backend → frontend).
- **§14 Mudança neste arquivo = arquivo inteiro,** cirúrgica, versão sobe.
- Fecho: funciona se os diffs têm menos mudança desnecessária, menos reescrita, e perguntas vêm antes do erro.

### C) LICOES.md (memória de erros caros)

Parte 1 — formato: fonte única (nada de arquivo paralelo), só entra o que vai se repetir, uma seção por sessão `## Lições (data — assunto)`, armadilha em negrito + regra; o Claude lê antes de spec/runbook e propõe lição nova no fim da sessão.

Parte 2 — lições genéricas; mantenha só as que servem à stack dela:
- **Testes que mentem:** teste sequencial não prova corrida (use paralelo); mock que ignora WHERE passa com qualquer coisa (avaliar o predicado ou recusar); mock com formato errado concorda com o bug; teste de ausência precisa âncora de presença; mutação prova o teste; testar no ponto de uso, não só a função; teste que pula um caso denuncia o buraco; teste não enxerga dado de produção; fixture "N horas atrás" cruza meia-noite (congelar relógio).
- **E2E:** "testei e passou" sem artefato não é prova (vídeo + prints + relatório junto do PR); E2E acha o que unitário não acha; conferir pra onde aponta (teste que escreve só em staging); vídeo/trace gravam token (tratar como segredo); esperar evento, nunca tempo fixo.
- **Compila, passa, quebra no ar:** sem conflito ≠ compila junto (build na main mergeada entre merges); testes verdes ≠ boot verde (subir o serviço); typecheck que checa zero arquivos é vazio.
- **Verificar em produção:** número citado ≠ medido; config no container, não no arquivo; fuso exige sonda (Postgres POSIX 'UTC-3' = UTC+3); convenções de data mistas no mesmo banco; 200 em SPA não é smoke; par de controle (rota real + inventada); frontend vivo ≠ backend vivo; alarme "falso" pode ser o sensor certo; estimativa envelhece.
- **Deploy/infra:** subir só o serviço alterado; restart ≠ recriar; `$` em env vira vazio no Compose; última definição vence; migration antes do up; pull → build → up; rollback = revert, nunca reset --hard; nunca sed -i em log vivo; grep -r não segue symlink; segredo exposto = gerar outro.
- **Git/PRs empilhados:** apagar a base pode fechar o PR seguinte (reapontar antes); comandos de editar PR falham calados (reconferir); mergeable UNKNOWN = ainda calculando; atribuir merge por ID de commit; limpeza em lote: conferir alcance.
- **Scripts e travas:** echo não é condição (test || exit 1); trava que nunca passa é tão ruim quanto a que sempre passa; detectar sem impedir é pior que nada; escrita em produção = transação única com travas dentro e rollback por ID gerado antes; lista de bloqueio + defesa por conteúdo.
- **Dinheiro:** regra = função pura única consumida por todos; discriminador causal, nunca por valor; 2º consumidor = extrair; valor estranho: reconstruir a conta que o cliente viu; quem estava lá é a fonte da verdade.
- **Trabalhando com IA:** runbook do Claude erra (conferir premissa no 1º passo irreversível); merge e deploy são do humano; validação visual é do humano; vários revisores se complementam; correções pequenas em sequência rendem mais em sessão interativa; necessidade puxa ferramenta.

Parte 3 — vazia, pra pessoa preencher.

## Passo 3 — Como montar (diga à pessoa no fim)

1. Criar o Projeto no claude.ai e colar INSTRUCOES no campo de instruções.
2. Subir GUIDELINES e LICOES como arquivos; depois somar documento de operação, mapa de frentes, histórico.
3. Ligar memória e busca em conversas anteriores.
4. Pôr §1–4 do GUIDELINES no CLAUDE.md da raiz do repo.
5. Se possível, um conector que deixe o chat ler repo, schema e PRs — senão ela vira carteira de diff.

Crédito: §1–4 se baseiam num CLAUDE.md público inspirado nas observações do Andrej Karpathy sobre erros de LLMs programando.

## Privacidade

Se a pessoa trouxer arquivos dela pra adaptar, não copie pros arquivos finais nomes de clientes, segredos, endereços de servidor ou falhas de segurança abertas além do que ela pedir. Se ela for compartilhar o kit com terceiros, avise o que é sensível.