# Princípios do Luccas

**Como eu construo e mantenho a tecnologia da minha empresa com o Claude, sem ser programador de formação.**

Sou o Luccas, fundador da [Void Float](https://voidfloat.com.br). Há 11 anos a Void fabrica banheiras de flutuação: foi a pioneira no Brasil e a primeira a produzir aqui cápsulas de flutuação tecnológicas. Também temos um spa de flutuação em Curitiba.

Com o Claude eu cuido de tudo isso: o sistema de gestão do spa (agenda, checkout, financeiro, comunicação com cliente, painel da equipe) e a parte técnica das banheiras, da automação à tela de controle do equipamento. Este repositório é o método que me fez chegar até aqui, escrito de um jeito que você consiga adaptar pro seu projeto.

---

## O problema

No começo, trabalhar com IA era uma sucessão de recomeços.

Cada conversa nova com o Claude começava do zero. Eu explicava o sistema, a equipe e as regras do negócio, e na semana seguinte explicava tudo de novo. O Claude Code era pior: abria uma sessão, fazia um bom trabalho e, quando a sessão acabava, levava o contexto junto. Eu vivia tentando salvar resumos em algum lugar pra não perder o fio.

E eu me perdia. Tinha várias frentes abertas ao mesmo tempo, não lembrava o que já tinha sido decidido, o que estava em produção, o que estava pela metade. Quando o Claude me pedia pra revisar um código, eu aprovava sem conseguir achar os erros, porque não sei programar a fundo.

## A virada: dar um cérebro pro Claude

A solução foi tirar a memória da conversa e colocar num lugar fixo.

Criei um **Projeto no claude.ai** chamado Void Float. Dentro dele ficam:

- **as instruções**, que dizem como o Claude deve trabalhar comigo em toda conversa;
- **os arquivos de contexto**, que vão sendo alimentados ao longo do tempo: como a operação funciona, quem é a equipe, as decisões já tomadas, o mapa do que está em andamento, as lições aprendidas;
- **a memória e a busca em conversas antigas**, ligadas, pra que o que eu disse uma vez nunca mais precise ser dito.

Pensa numa obra. Os arquivos são a pasta que fica no canteiro: qualquer arquiteto que chegar amanhã abre a pasta e já sabe onde está cada coisa, sem precisar te perguntar tudo de novo.

## Quem faz o quê

- **Claude no chat = arquiteto e fiscal.** Pensa comigo, desenha a solução, escreve a especificação e, no fim, revisa todo o código antes de aceitar.
- **Claude Code = equipe de obra.** Recebe a especificação e executa no repositório. Cada sessão resolve um projeto e depois é arquivada. O contexto que importa não se perde, porque mora no Projeto do chat.
- **Eu = dono da obra.** Decido o que quero, valido se a tela ficou boa e se resolve o problema da operação. Não reviso código: isso é sempre do Claude.

Essa separação mudou tudo. O Claude Code deixou de ser o lugar onde o conhecimento morava (e morria) e virou uma ferramenta descartável de execução.

## Os princípios

**1. Buscar antes de perguntar.**
Comecei usando as diretrizes do Andrej Karpathy para LLMs programando: pensar antes de codar, simplicidade, mudanças cirúrgicas, critérios verificáveis. Elas ajudaram muito, mas uma delas me atrapalhava: *"se tiver dúvida, pergunte"*. O Claude me perguntava coisas que já estavam respondidas no contexto, em algum arquivo ou numa conversa da semana anterior. Então a regra virou: antes de qualquer pergunta, consultar os arquivos do Projeto, buscar nas conversas antigas e ler o código real. Só pergunta se nada disso responder, e dizendo onde já procurou.

**2. Inventário antes de solução.**
Muita coisa que parece nova já existe pela metade no sistema. Antes de propor qualquer coisa, o Claude levanta o que existe. Feature grande começa com um mapa: o que está feito, o que falta, o que está parcial, e em quantas etapas vamos chegar lá.

**3. Nada de "tá pronto" sem prova.**
Proibido dizer "está em produção" ou "ficou idêntico ao mockup" sem evidência. O formato é "8 de 10 feitos, faltam A e B".

E evidência não é o agente dizer que testou. Todo fluxo importante tem teste de ponta a ponta (E2E) que clica no sistema de verdade, como um usuário faria, e deixa prova de que rodou: gravação em vídeo, prints de cada etapa e o relatório do teste. Assim eu vejo com os meus olhos que a coisa foi feita do jeito certo, e não pela metade. E pra saber se um teste protege mesmo, o Claude recoloca o bug de propósito: se o teste continuar verde, ele não vale nada.

**4. Mockup antes de código.**
Toda tela nova passa por design antes de virar código. Hoje faço isso com o Claude Design dentro do próprio chat, e ele consulta o código real (cores, componentes, telas parecidas) em vez de inventar. Se o design e o código divergirem, o código vence.

**5. Perguntar onde rodar.**
O Claude Code pode rodar no meu Mac ou num servidor. Antes de mandar qualquer trabalho, o Claude pergunta onde eu quero, porque isso muda conforme o meu dia.

**6. Todo erro caro vira uma lição.**
Existe um arquivo só de lições aprendidas. Cada armadilha que mordeu e tem cara de que volta vira uma linha ali, e o Claude lê antes de escrever a próxima especificação.

## Trens e vagões

Uma feature grande raramente cabe num pull request só. Por isso chamamos o conjunto de **trem**, e cada pull request dele de **vagão**.

O trem é planejado inteiro antes de sair: quantos vagões, o que cada um entrega, como cada um vai ser verificado. Depois ele vai **inteiro e empilhado** pro Claude Code: cada vagão nasce do anterior e nenhum é mergeado no meio do caminho. Só quando o trem chega o Claude revisa todos os vagões, manda as correções de uma vez e libera um único bloco de merge e deploy.

Antes eu mandava um vagão, esperava, revisava, mandava o próximo. Cada ida e volta passava por mim. Com o trem inteiro, eu deixo de ser o gargalo.

## Um dia de trabalho

1. **Penso em voz alta.** Uso muito a voz no chat pra organizar a ideia, discutir alternativas e chegar numa conclusão.
2. **O Claude investiga** o que já existe e o que já foi decidido.
3. **Planejamos o trem:** etapas, critérios de pronto, riscos.
4. **Design**, se tiver tela nova.
5. **O trem sai** pro Claude Code, inteiro.
6. **O Claude audita** todos os pull requests.
7. **Merge e deploy**, num bloco só.
8. **O que deu errado vira lição.**

---

## O que tem neste repositório

```
kit-principios-luccas-void.zip     a skill pronta pra subir no claude.ai
docs/
  00-LEIA-PRIMEIRO.md              guia do método + prompt pra adaptar
  01-INSTRUCOES-DO-PROJETO.md      modelo das instruções do Projeto no claude.ai
  02-GUIDELINES.md                 as diretrizes de comportamento técnico
  03-LICOES.md                     formato + lições genéricas de erros caros
skill/
  kit-principios-luccas-void/      o código-fonte da skill (o mesmo do .zip)
```

Os modelos têm marcadores `[ADAPTAR: ...]` onde entra a sua realidade. Tirei tudo que era específico da Void: nomes, servidores, dados de clientes.

## Como usar

**Com a skill (mais fácil)**
1. Baixe o arquivo `kit-principios-luccas-void.zip` deste repositório.
2. No claude.ai, em Configurações → Skills, faça upload do .zip e ative.
3. Numa conversa nova, peça: *"monta esse método de trabalho pro meu projeto"*.
4. O Claude te entrevista e entrega os três arquivos adaptados.

**Sem a skill**
1. Leia `docs/00-LEIA-PRIMEIRO.md`.
2. Crie um Projeto no claude.ai e anexe os arquivos 01, 02 e 03.
3. Cole o prompt que está no final do 00.

**Depois de adaptar**
- O conteúdo das instruções vai no campo de instruções do Projeto.
- As diretrizes e as lições sobem como arquivos do Projeto.
- As seções 1 a 4 das diretrizes vão no `CLAUDE.md` do seu repositório.
- Ligue a memória e a busca em conversas antigas.

## Crédito

As seções 1 a 4 das diretrizes se baseiam num `CLAUDE.md` público inspirado nas observações do Andrej Karpathy sobre os erros típicos de LLMs programando. O resto nasceu de erro real, em produção, entre o sistema de um spa e o firmware de uma banheira de flutuação.
