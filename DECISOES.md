# Decisões do projeto

## Tema e stack

Escolhi um domínio de adoção de animais por permitir demonstrar, com um fluxo compreensível, o catálogo de opções, o formulário público, a persistência com status e a gestão administrativa. Para o frontend, escolhi React com Vite e Material UI, priorizando a construção de uma SPA responsiva com componentes prontos e testados. Para o backend, escolhi AdonisJS com Lucid ORM, que integra validação, migrations e autenticação sem depender de bibliotecas externas adicionais.

Usei SQLite como banco de dados para eliminar a necessidade de configuração de um servidor externo, priorizando a portabilidade do projeto sobre a escalabilidade. Essa decisão é adequada ao escopo atual, mas trocaria o banco por PostgreSQL em um cenário de produção real.

Para autenticação, usei access tokens do AdonisJS em vez de JWT. Essa escolha reduz código próprio de assinatura e validação e mantém os tokens revogáveis diretamente pelo servidor, sem necessidade de uma lista de revogação separada.

O campo de foto do animal aceita apenas URL externa, sem upload de arquivo. Implementar upload exigiria armazenamento, processamento de imagem e uma superfície de segurança adicional que considerei fora do núcleo avaliado neste teste.

## Regras de negócio e casos-limite

- Todo pedido de adoção nasce com status `pendente`; dados inválidos e pedidos para animais inativos são rejeitados antes da persistência, com mensagens de erro específicas.
- Ao confirmar um pedido, o animal correspondente é automaticamente marcado como indisponível, e os demais pedidos pendentes para o mesmo animal são cancelados em cascata — preservando o histórico em vez de simplesmente excluí-los.
- Pedidos confirmados ou cancelados são estados finais e não podem ser reabertos pela interface, evitando inconsistência de status.
- Animais com pedidos vinculados não podem ser removidos fisicamente; a ação disponível nesse caso é a desativação, para preservar a integridade referencial do histórico.
- O painel administrativo trata explicitamente os estados de carregamento, erro de rede e lista vazia, além de validar os parâmetros de filtro e paginação recebidos.
- Na página pública, a lista de animais permanece visível durante a troca de filtro em vez de ser substituída por um estado de carregamento — evita o efeito de piscar a cada clique.
- As tabelas administrativas podem ser roladas horizontalmente em telas estreitas, e os campos de data e horário do formulário se empilham no mobile.
- Imagens externas do catálogo e do hero têm fallback visual quando a fonte não responde.

## Testes automatizados

Priorizo os fluxos que não podem quebrar em produção: criação de pedido válido, rejeição de entrada inválida, rejeição de pedido para animal indisponível, bloqueio de pedido pendente duplicado, bloqueio do painel sem autenticação, login e logout, acesso autorizado com token válido, confirmação de pedido, inativação automática do animal, cancelamento manual e em cascata, bloqueio de alteração de um pedido já finalizado, resumo, exportação CSV, CRUD de animais e proteção contra exclusão com pedidos vinculados. A build de produção do frontend é validada separadamente. Os testes usam um arquivo SQLite próprio (`db.test.sqlite3`), separado do banco de desenvolvimento, para que a reversão das migrations ao final da suíte não apague os dados locais.

## Escopo não implementado

Optei por não implementar envio de e-mail real, upload de arquivos, bloqueio de conta após tentativas de login malsucedidas e deploy em ambiente de produção. Essas funcionalidades exigiriam infraestrutura adicional (SMTP, armazenamento de arquivos e ambiente de hospedagem) e não eram necessárias para validar o núcleo funcional exigido pela especificação.

Como melhorias além do núcleo, implementei contadores de pedidos e animais disponíveis no painel, proteção contra pedidos pendentes duplicados para o mesmo animal e e-mail, e exportação CSV da listagem filtrada. Essas melhorias foram escolhidas por reduzirem trabalho operacional real sem ampliar significativamente a complexidade do sistema.

## Uso de IA

Usei IA como ferramenta de apoio ao desenvolvimento, principalmente para acelerar a criação inicial de estruturas, rascunhos e trechos repetitivos. Esse apoio incluiu:

- sugestões de migrations, modelos, controllers e validadores no backend;
- sugestões de componentes, hooks e páginas no frontend;
- geração inicial de testes funcionais;
- apoio ao diagnóstico de erros de configuração e de ambiente;
- sugestões de documentação e refinamento textual.

A IA não tomou sozinha as decisões de produto ou arquitetura. Eu defini o domínio do projeto, escolhi a stack, revisei o escopo e as regras de negócio, integrei os trechos gerados e alterei o que não atendia ao comportamento esperado. O código resultante foi revisado e validado por meio da execução dos testes e builds do projeto.

### Decisões tomadas por mim

- Defini o tema do projeto como uma ONG fictícia de adoção responsável, com catálogo público, pedido de visita e painel administrativo.
- Escolhi React com Vite e Material UI para o frontend e AdonisJS com Lucid ORM para a API.
- Escolhi SQLite para manter o projeto portátil e simples de executar localmente.
- Decidi manter o frontend como uma SPA separada da API, em vez de usar renderização server-side pelo AdonisJS.
- Defini os estados `pendente`, `confirmado` e `cancelado`, impedindo que pedidos já finalizados fossem reabertos pela interface.
- Decidi que confirmar um pedido inativaria o animal e cancelaria os outros pedidos pendentes concorrentes em uma transação.
- Determinei a proteção contra pedidos pendentes duplicados para o mesmo animal e e-mail.
- Decidi preservar o histórico de pedidos e impedir a exclusão física de animais que possuem pedidos vinculados.
- Incluí contadores administrativos e exportação CSV como melhorias operacionais além do fluxo principal.
- Defini os estados visuais de carregamento, erro e lista vazia no painel.
- Decidi manter a URL externa de foto como formato do cadastro, sem upload de arquivo, por não haver infraestrutura de armazenamento no escopo.
- Optei por não implementar envio real de e-mail, bloqueio de conta após tentativas e deploy em produção.
- Validei o projeto com o build de produção do frontend e os testes funcionais da API.

### Pontos implementados com apoio da IA

Os rascunhos gerados pela IA foram usados em partes do backend e frontend, incluindo migrations, seeders, modelos, controllers, validadores, rotas, testes, componentes, hooks e páginas. Também usei IA para explorar alternativas de implementação e obter sugestões de diagnóstico.

Antes da integração, revisei a coerência das regras, ajustei nomes e estrutura do código, confirmei comportamentos por meio de testes ou execução local e corrigi inconsistências encontradas. Assim, a IA atuou como apoio à implementação; a seleção de decisões, o controle do escopo e a validação final do projeto foram feitos por mim.

### Limitações aprendidas durante a validação

Um exemplo de decisão tomada contra a sugestão da IA foi a arquitetura do frontend. A IA sugeriu um monólito com o AdonisJS servindo páginas via Edge, sem uma SPA separada, argumentando que isso reduziria CORS, processos e configurações. Mantive React e Material UI como uma SPA separada por considerar essa a stack adequada ao projeto.

Outro problema surgiu em teste manual fora da cobertura automatizada: uma foto do seed de animais deixou de carregar porque a imagem original saiu do ar na fonte externa. Substituí essa referência e adicionei fallback visual no card para qualquer imagem que falhe ao carregar.
