<!--
PARA O CLAUDE QUE FOR ADAPTAR ESTE ARQUIVO:
Este arquivo é a memória de erros caros do projeto. A parte 1 explica o formato. A parte 2 tem lições genéricas destiladas de um projeto real (stack web: frontend SPA, API, Postgres, Docker, GitHub). Mantenha só as que se aplicam à stack do usuário, ajuste o vocabulário, e deixe a parte 3 vazia pra ele preencher. Entregue o arquivo inteiro, sem este comentário.
-->

# LIÇÕES DE MÉTODO — [ADAPTAR: nome do projeto]

## Parte 1 — Como este arquivo funciona

- **Uma fonte só.** Toda lição aprendida mora aqui. Nada de arquivos paralelos de "adição" ou backlog que só o agente conhece: nota em arquivo esquecido é nota perdida.
- **Só entra o que vai se repetir.** Erro bobo e único não entra. Entra a armadilha que custou caro e tem cara de que volta.
- **Formato:** uma seção nova por sessão, `## Lições (data — assunto)`, a mais recente por último. Cada lição em uma linha ou duas: **a armadilha em negrito**, depois o porquê e a regra.
- **O Claude lê este arquivo** antes de escrever spec ou runbook que toque a área, e propõe a lição nova no fim de toda sessão em que algo mordeu.

## Parte 2 — Lições genéricas (valem pra quase qualquer stack)

### Testes que mentem (falso-verde)
- **Teste sequencial não prova corrida.** "Faz, depois faz de novo" morre na validação que já existia antes do fix. Prova de corrida = duas chamadas em paralelo que passam juntas pela validação antes de qualquer escrita.
- **Mock que ignora o WHERE passa verde até com código que joga o resultado fora.** Mock de banco tem que avaliar o predicado de verdade (inclusive OR e janelas >=/<=) ou recusar o que não entende. Construção desconhecida = erro, não "passa".
- **Mock com o formato errado concorda com o bug.** O mock espelha o formato de produção, sempre.
- **Teste de ausência passa no vácuo.** Toda asserção "X não aparece" precisa de uma âncora de presença ("Y aparece") no mesmo teste.
- **Mutação é o cinto.** Pra provar que o teste protege algo, reintroduza o bug: o teste tem que FALHAR. Se continua verde, o teste não vale.
- **Teste da função pura não prova que a tela a chama.** Feature nova = teste no ponto de uso, além do teste da função.
- **Teste que se esquiva de um caso (`if caso_x: return`) denuncia exatamente o buraco.**
- **Spec de teste não enxerga produção.** Proteção contra dado futuro do banco é guarda em runtime ou processo, nunca teste sobre fixture.
- **Fixture com "N horas atrás" cruza a meia-noite** e quebra em certos horários. Congelar o relógio no teste.

### Testes de ponta a ponta (E2E)
- **"Testei e passou" sem artefato não é prova.** E2E grava vídeo, tira print de cada etapa e gera relatório; o artefato vai junto com o PR.
- **E2E acha o que teste unitário não acha:** a tela que não chama a função, o botão que manda o request errado, o login que cai.
- **Confira pra onde o E2E aponta.** Se a configuração mira produção, um teste que escreve (cria, edita, apaga) mexe em dado real. Teste que escreve só em staging, com conta própria.
- **Vídeo e trace de E2E gravam token e corpo de login.** Trate os artefatos como segredo: fora do git, apague depois de auditar.
- **Corrida no teste se resolve esperando o evento** (a URL mudar, o elemento aparecer), nunca com espera por tempo fixo.

### Compila, passa nos testes, quebra no ar
- **`mergeable` / sem conflito ≠ compila junto.** PRs que mexem em arquivos diferentes mas dependem um do outro (assinatura de função, parâmetro novo) entram limpos e quebram o build. Rodar build e testes na main já mergeada, entre um merge e outro.
- **Testes verdes ≠ boot verde.** Import no meio do arquivo, ordem de inicialização, env faltando: só aparece subindo o serviço de verdade. PR que toca schema ou dinheiro exige subir o container e ver o log de boot.
- **Typecheck que checa zero arquivos é verificação vazia.** Conferir que o comando de typecheck realmente olha o código (listar os arquivos que ele lê).

### Verificar em produção, não acreditar em premissa
- **Premissa de DADOS exige consulta real antes de agir.** "Tem 142 registros pra corrigir" citado em conversa ≠ número medido. Medir antes.
- **Premissa de configuração exige ler no container, não no arquivo.** O `.env` do disco pode estar diferente do que o processo carregou. Prova = imprimir a variável dentro do container (sem imprimir o valor de segredo, só tamanho/hash).
- **Premissa de fuso horário exige sonda no ambiente.** Servidor, container e banco podem estar em fusos diferentes. E no Postgres, `'UTC-3'` em formato POSIX vira UTC+3 (sinal invertido).
- **Convenções de data/hora podem ser mistas no mesmo banco** (com fuso, sem fuso, hora local). Conferir o tipo da coluna antes de formatar.
- **"200 OK" numa SPA não é smoke de rota:** o servidor devolve o index pra qualquer caminho. Smoke de verdade é na API, com par de controle.
- **Par de controle:** testar a rota real E uma inventada (e uma sem autenticação). Se a inventada dá a mesma resposta, o teste não provou nada.
- **Frontend vivo não prova backend vivo.** Serviço novo só está de pé quando uma rota de API responde e a porta está ouvindo.
- **Alarme "falso há meses" pode ser o único sensor certo.** Antes de desligar um alarme, provar que ele está errado.
- **Estimativa de levantamento envelhece.** Número com mais de um dia é hipótese.

### Deploy e infraestrutura
- **Subir só o serviço alterado.** Subir todos sem filtro pode derrubar outro sistema que roda junto.
- **Reiniciar ≠ recriar.** Restart não recarrega variáveis de ambiente nem imagem nova; só recriar o container.
- **Variável com `$` no arquivo de env pode virar vazia** (o Docker Compose interpreta). Escapar, e provar dentro do container.
- **Arquivo de env: a última definição vence.** Checar duplicatas.
- **Deploy encadeado que esquece a migration** quebra em produção. Se o PR traz migration, ela entra no bloco de deploy ANTES de subir o serviço.
- **Ordem do deploy: pull → build → up.** Build antes do pull empacota o código velho.
- **Rollback em produção é revert + deploy, nunca `reset --hard`** no servidor. A história anda pra frente.
- **Nunca `sed -i` em arquivo de log vivo:** troca o arquivo e o processo continua escrevendo no apagado.
- **`grep -r` não segue link simbólico** (`grep -R` segue). Configs de servidor web costumam ser links.
- **Segredo que apareceu em log ou conversa morre antes de usar:** gerar outro.

### Git e PRs empilhados
- **Em pilha de PRs, apagar a branch base pode FECHAR o PR seguinte** em vez de reapontar. Reapontar todos pra main antes de mergear o primeiro, e conferir o base antes de cada merge.
- **Alguns comandos de editar PR falham em silêncio.** Depois de mudar algo, consultar de novo e conferir.
- **`mergeable: UNKNOWN` na primeira consulta é "ainda não calculei", não conflito.** Consultar de novo.
- **Atribuir merge pelo ID do commit, nunca pelo texto da mensagem.**
- **Limpeza de worktrees/branches em lote: conferir o alcance antes** (quantos são, se têm mudança não salva).

### Scripts e travas
- **`echo "se X, segue"` não é condição.** Trava de verdade aborta: `test ... || exit 1`.
- **Trava que nunca passa é tão ruim quanto trava que sempre passa.** Filtro por padrão de texto: pensar na variante que escapa (alias, aspas diferentes, sufixo).
- **Verificação que detecta mas não impede é pior que nenhuma.**
- **Operação de escrita em produção = transação única com as travas dentro, e rollback por ID gerado ANTES** (depois do UPDATE, o certo e o consertado ficam indistinguíveis).
- **Lista de bloqueio protege só do conhecido;** sempre uma segunda defesa por conteúdo.

### Dinheiro e regras de negócio
- **Regra de dinheiro = função pura, testável, consumida por todos os lugares** (relatório e tela usam a mesma). Predicado de SQL copiado em dois lugares diverge.
- **Discriminador em dinheiro tem que ser causal, nunca heurística de valor** ("valor diferente do total" não serve).
- **Quando a 2ª tela precisar da mesma regra, extrair pra um lugar só.**
- **Valor "que não bate com nada" tem uma 3ª hipótese além de erro e golpe:** reconstruir a conta que o cliente viu (carrinho, cupom).
- **Registro do sistema é evidência; quem estava lá é a fonte da verdade** do que aconteceu com o cliente.

### Trabalhando com IA
- **O runbook do Claude também erra.** O executor confere a premissa no primeiro passo de uma cadeia irreversível antes de seguir.
- **Merge e deploy são comandos do humano, não tarefa de agente autônomo.**
- **Validação visual é do humano.** O agente não fica tentando abrir navegador pra "ver".
- **Vários revisores pegam o que cada um perde:** um agente acha, outro verifica por mutação, o Claude confere o diff final.
- **Pilha de correções pequenas e em sequência rende mais numa sessão interativa;** execução autônoma compensa quando o trabalho é grande ou paralelo.
- **Necessidade puxa ferramenta, nunca o contrário.**

## Parte 3 — Lições deste projeto

<!-- Comece aqui. Uma seção por sessão: ## Lições (data — assunto) -->
