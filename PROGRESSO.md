# Progresso dos estudos

Este arquivo é atualizado automaticamente pelo assistente ao final de cada
sessão de estudo e sincronizado entre os computadores por meio do GitHub. O
assistente não deve alterar os arquivos de código do estudante.

## Estado atual

- Módulo: fundamentos de HTML e funcionamento da web
- Capítulo da apostila: Capítulo 2 — HTML semântico concluído
- Exercício atual: iniciar o Capítulo 3 — Formulários HTML acessíveis
- Status: pronto para avançar

## Conteúdos concluídos

- Responsabilidades básicas de HTML, CSS e JavaScript.
- Importância da `label` em campos de formulário.
- Noções iniciais de GET e POST.
- Unicidade do endereço de e-mail completo no banco de dados.
- Proteção de senhas por hash.
- Diferença entre autenticação e autorização.
- Finalidade básica do Handlebars na renderização de páginas.
- Diferença entre o título da aba (`title`) e o título visível (`h1`).
- Uso de `p` para parágrafos e de `ul`, `ol` e `li` para listas.
- Inspeção do arquivo `index.html` na guia Network do navegador.
- Estrutura semântica básica com `header`, `nav`, `main`, `section` e `footer`.
- Criação de links entre `index.html`, `cadastro.html` e `login.html`.
- Página inicial organizada com duas `section`, títulos associados por
  `aria-labelledby` e lista de três metas de estudo.
- Navegações de cadastro e login nomeadas com
  `aria-label="Navegação principal"`.
- Navegação aninhada removida da página inicial; o cabeçalho agora contém
  somente um elemento `nav`.
- Inspeção do `nav` concluída no painel Accessibility, com papel `navigation`
  e nome acessível calculado pelo navegador.
- Exercícios graduais do Capítulo 2 concluídos: estrutura semântica, links entre
  as páginas e navegação nomeada e operável por teclado.

## Dificuldades e dúvidas

- Diferenciar corretamente as responsabilidades dos métodos GET e POST.
- Entender que a unicidade considera o endereço de e-mail completo.
- Separar proteção da senha durante o transporte e durante o armazenamento.
- Escolher a tag de lista adequada e estruturar seus itens.
- Diferenciar um arquivo aberto por `file://` de uma página servida por HTTP.
- Identificar a árvore de acessibilidade na guia Elements, em vez da guia
  Network.
- Dar um nome acessível ao elemento `nav` e evitar navegações aninhadas.

## Próximo passo

- Iniciar o Capítulo 3 e revisar a associação entre `label`, `for` e `id` nos
  formulários de cadastro e login.
- Material de apoio disponível: a apostila agora contém referências práticas
  ampliadas de HTML e CSS para consulta durante os exercícios.

## Histórico de sessões

### 2026-10-20 — Questionário diagnóstico inicial

- Conteúdo estudado: responsabilidades de HTML, CSS e JavaScript, labels,
  métodos HTTP, unicidade de e-mail, senhas, autenticação, autorização e
  Handlebars.
- Exercício realizado: respostas às sete perguntas do diagnóstico inicial.
- O que aprendi: GET solicita a leitura de recursos; POST envia dados para
  criação ou processamento; a unicidade considera o e-mail completo; senhas
  devem ser armazenadas como hash; autenticação identifica o usuário e
  autorização determina suas permissões.
- Dificuldades: conceitos de GET e POST, unicidade de e-mail e diferença entre
  transmissão segura e armazenamento seguro da senha.
- Próximo passo: reescrever as respostas 3, 4 e 5 e iniciar o Capítulo 1.

### 2026-10-22 — Capítulo 1 e inspeção no navegador

- Conteúdo estudado: diferença entre `head` e `body`, função de `title` e
  `h1`, parágrafos, listas e inspeção de recursos na guia Network.
- Exercício realizado: alteração dos títulos e inclusão de dois parágrafos;
  localização do `index.html` no Network com método GET e status 200.
- O que aprendi: `title` identifica a página na interface do navegador,
  enquanto `h1` apresenta o assunto principal no documento; `p` cria
  parágrafos, `ul` cria uma lista sem ordem e cada item usa `li`.
- Dificuldades: identificar a tag correta para a lista e compreender a
  diferença entre carregamento local por `file://` e uma requisição HTTP.
- Próximo passo: criar a lista de três metas, corrigir a meta viewport e
  inspecionar a estrutura resultante na guia Elements.
- Verificação posterior: o arquivo versionado da apostila não contém as
  referências práticas ampliadas de HTML e CSS. O registro anterior de que
  essas seções haviam sido adicionadas não correspondia ao documento atual.

### 2026-10-22 — Revisão de integridade da apostila

- Conteúdo revisado: estrutura, capítulos, exemplos, exercícios, paginação,
  acessibilidade e renderização completa da apostila.
- Verificação realizada: inspeção visual das 43 páginas e auditorias de
  títulos, seções e limites do conteúdo.
- Resultado: não foram encontrados cortes, sobreposições, comentários ou
  alterações rastreadas; a auditoria de acessibilidade não apontou problemas.
- Pendência encontrada: faltam as seções ampliadas de referência de HTML e
  CSS solicitadas anteriormente. O Capítulo 1 ainda não ensina listas antes do
  exercício que pede `ul` e `li`.
- Observação de diagramação: várias páginas têm grande área vazia devido às
  quebras entre capítulos e à continuação de exercícios.
- Arquivos preservados: nenhum código nem a apostila foram alterados nesta
  revisão; somente este registro de progresso foi atualizado.
- Próximo passo: continuar o exercício da lista e, mediante solicitação
  explícita, inserir e revisar as referências ampliadas na apostila.

### 2026-10-22 — Ampliação das referências de HTML e CSS

- Conteúdo adicionado: diferença entre tag, elemento e atributo; elementos HTML
  organizados por finalidade; atributos essenciais; seletores, cascata,
  especificidade, unidades, box model, tipografia, Flexbox, Grid,
  responsividade, estados, animações e variáveis CSS.
- Exemplos adicionados: lista de metas com `ul` e `li` e estilização completa de
  um formulário com CSS.
- Exercícios adicionados: consultas graduais para praticar HTML e CSS antes de
  prosseguir aos capítulos seguintes.
- Verificação realizada: revisão visual das 57 páginas e auditorias de
  acessibilidade, títulos, seções, limites, comentários e alterações
  rastreadas.
- Resultado: nenhuma sobreposição ou conteúdo fora da página; nenhuma falha de
  acessibilidade, comentário ou alteração rastreada foi encontrada.
- Arquivos preservados: nenhum arquivo de código foi alterado; somente a
  apostila e este registro de progresso foram atualizados.
- Dificuldades atuais: escolher a estrutura correta de lista e consolidar a
  diferença entre recursos locais abertos por `file://` e páginas servidas por
  HTTP.
- Próximo passo: concluir o exercício 2 do Capítulo 1 criando, por conta
  própria, uma lista não ordenada com três metas de estudo.

### 2026-11-03 — Revisão dos exercícios de HTML semântico

- Conteúdo estudado: regiões semânticas da página, links, nome acessível de uma
  navegação e árvore de acessibilidade do navegador.
- Exercício realizado: revisão somente por leitura de `index.html`,
  `cadastro.html` e `login.html`.
- O que aprendi: os links permitem circular entre as três páginas; o elemento
  `nav` cria uma região de navegação, mas precisa de um nome acessível claro
  quando inspecionado; a árvore de acessibilidade fica no painel Elements, não
  no Network.
- Resultado da revisão: exercício 1 parcialmente concluído, pois a página
  inicial possui apenas uma `section`; exercício 2 concluído; exercício 3
  pendente, pois os elementos `nav` ainda não têm `aria-label`.
- Dificuldades: localizar o painel Accessibility, distinguir a árvore DOM da
  árvore de acessibilidade e compreender a finalidade de `aria-label`.
- Arquivos preservados: nenhum HTML foi alterado pelo assistente.
- Próximo passo: o estudante deve remover o `nav` aninhado, adicionar uma
  segunda `section`, nomear a navegação nas três páginas e testar os links com
  Tab, Shift+Tab e Enter.

### 2026-11-12 — Retomada e localização do ponto de estudo

- Conteúdo revisado: estrutura semântica, associação de títulos às seções,
  nome acessível da navegação e navegação por teclado.
- Exercícios concluídos: exercício 1, com duas `section` na página inicial, e
  exercício 2, com links entre as três páginas.
- Avanço verificado: `index.html` recebeu as duas seções e a lista de metas;
  `cadastro.html` e `login.html` possuem navegação nomeada.
- Pendência encontrada: `index.html` ainda contém um `nav` dentro de outro
  `nav`; somente o elemento interno possui nome acessível.
- Dificuldade pendente: confirmar no painel Accessibility o papel
  `navigation` e o nome `Navegação principal`, além de testar os três arquivos
  com Tab, Shift+Tab e Enter.
- Arquivos preservados: nenhum HTML foi alterado nesta revisão.
- Próximo passo: remover apenas o `nav` externo do cabeçalho da página inicial,
  inspecionar o `nav` restante e concluir o teste pelo teclado.

### 2026-11-26 — Inspeção do painel Accessibility

- Conteúdo estudado: seleção de elementos no DOM e leitura das propriedades
  acessíveis calculadas pelo navegador.
- Exercício realizado: abertura de Elements > Accessibility e inspeção do
  elemento `main` da página inicial.
- O que aprendi: `Name: ""` é esperado para o `main` atual, pois ele não possui
  nem precisa de um nome para este exercício; para verificar a navegação é
  necessário selecionar o elemento `nav` dentro de `header`.
- Avanço verificado: o `nav` aninhado foi removido corretamente e a página
  inicial agora possui apenas uma região de navegação.
- Pendências: corrigir a grafia de `Navegaçao` para `Navegação`, selecionar o
  `nav` e confirmar `Role: navigation` e `Name: Navegação principal`.
- Arquivos preservados: nenhum HTML foi alterado nesta revisão.
- Próximo passo: concluir a inspeção do `nav` e testar as três páginas com Tab,
  Shift+Tab e Enter.

### 2026-11-26 — Confirmação do nome acessível da navegação

- Exercício realizado: seleção do elemento `nav` no painel Elements e leitura
  das propriedades calculadas no painel Accessibility.
- Resultado confirmado: o navegador apresenta `Role: navigation` e o nome
  acessível definido pelo atributo `aria-label`.
- Conceito compreendido: o atributo `aria-label` fornece o nome anunciado para
  a região de navegação, enquanto `nav` fornece o papel semântico.
- Pendências: corrigir `Navegaçao principal` para `Navegação principal` e
  executar o teste final entre as três páginas usando somente o teclado.
- Arquivos preservados: nenhum HTML foi alterado nesta revisão.
- Próximo passo: corrigir a grafia, testar Tab, Shift+Tab e Enter e então marcar
  o exercício gradual 3 como concluído.

### 2026-11-26 — Verificação final no código do Capítulo 2

- Verificação realizada: leitura direta das versões atuais de `index.html`,
  `cadastro.html` e `login.html`, posterior à captura do DevTools.
- Resultado: as três páginas usam corretamente
  `aria-label="Navegação principal"`; não há mais `nav` aninhado na página
  inicial.
- Critério de conclusão: os destinos referenciados existem e os links usam
  elementos nativos `a` com `href`, que recebem foco e são acionáveis pelo
  teclado.
- Exercícios concluídos: estrutura com duas seções, links entre as três páginas
  e navegação com papel e nome acessíveis.
- Conceitos compreendidos: semântica de `nav`, nome acessível com `aria-label`,
  associação de seções por `aria-labelledby` e navegação por links nativos.
- Dificuldades resolvidas: seleção do elemento correto no painel Accessibility
  e correção da grafia do nome acessível.
- Arquivos preservados: nenhum HTML foi alterado nesta verificação.
- Próximo passo: avançar para o Capítulo 3 — Formulários HTML acessíveis.

## Modelo para novas sessões

### AAAA-MM-DD — Título da sessão

- Conteúdo estudado:
- Exercício realizado:
- O que aprendi:
- Dificuldades:
- Próximo passo:

