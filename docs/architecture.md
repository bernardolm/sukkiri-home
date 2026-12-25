# Arquitetura proposta

## 1. Direção geral

A aplicação será desenvolvida em Python e executada por Docker Compose no servidor doméstico.

Manutenção e inventário serão módulos distintos, conectados por entidades e relacionamentos compartilhados.

Os diagramas detalhados estão em [Diagramas de arquitetura](architecture/diagrams.md). A arquitetura abaixo é uma proposta lógica, não uma descrição de implementação existente.

## 2. Arquitetura em camadas

1. **Apresentação:** interface web, páginas, formulários e componentes.
2. **Aplicação:** serviços que orquestram operações e consultas.
3. **Domínio:** entidades e regras de negócio, incluindo validações e dependências.
4. **Infraestrutura:** persistência relacional e armazenamento de arquivos.

A interface não deve concentrar regras de negócio. As validações precisam ser executadas na camada de aplicação e reforçadas no banco quando possível.

## 3. Componentes

### Interface web

NiceGUI é o principal candidato para a interface, por permitir desenvolvimento em Python e oferecer componentes reutilizáveis, formulários, tabelas, diálogos, árvores, uploads, temas e integração com FastAPI.

A escolha deverá ser confirmada com um protótipo técnico.

### Camada de aplicação

Responsável pelas regras e operações:

- Cadastro e atualização de tarefas.
- Validação das escalas inteiras de 0 a 5.
- Resolução de dependências e bloqueios.
- Relacionamento entre tarefas, locais e objetos.
- Registro de histórico.
- Controle de recorrências.
- Operações de movimentação de itens.
- Registro de custos e anexos.

### Domínio

Módulos centrais:

- Residência e locais.
- Inventário e equipamentos.
- Tarefas e dependências.
- Custos.
- Arquivos.
- Histórico e recorrência.

### Persistência

Um banco relacional é adequado para tarefas, locais, objetos, dependências e histórico. A escolha deverá considerar implantação simples, integridade referencial, migrações, backup e restauração.

### Arquivos

Fotografias e documentos serão armazenados em volume persistente, separados dos registros relacionais. O banco guardará metadados e referências aos arquivos.

### Serviços complementares

Pesquisa visual, OCR e reconhecimento poderão ser avaliados futuramente. Immich é uma referência possível para fotografias, mas não há integração definida.

## 4. Relacionamentos principais

- Uma residência contém locais.
- Um local pode conter outros locais e recipientes.
- Um objeto possui localização atual.
- Um equipamento complementa o cadastro de um objeto.
- Uma tarefa pode associar-se a vários locais e objetos.
- Uma tarefa pode possuir fotografias, documentos, custos e registros de execução.
- Uma tarefa pode depender de outras tarefas.

O detalhamento das entidades, cardinalidades e tabelas associativas está em [Modelo de domínio](modeling/domain-model.md) e [Modelo ER](modeling/entity-relationship.md).

## 5. Dependências

As dependências serão registros próprios, não texto livre. O sistema deverá validar referências, impedir autorrelacionamento e ciclos, identificar tarefas com predecessoras pendentes e exibir tarefas liberadas após uma conclusão.

A interface poderá começar com visualização em lista. Grafo ou cronograma podem ser avaliados posteriormente.

## 6. Implantação

Docker Compose deverá gerenciar a aplicação e, se necessário, o serviço de banco de dados. Volumes persistentes serão usados para banco e arquivos. A configuração concreta será definida na implementação.

Ver [Implantação e operação](deployment.md).

## 7. Segurança e operação

- Não expor o serviço diretamente à internet sem decisão explícita de segurança.
- Manter credenciais fora do repositório.
- Persistir banco e arquivos em volumes.
- Documentar backup e restauração.
- Evitar registrar segredos em logs.
- Planejar atualizações sem perda de dados.

Ver [Segurança e privacidade](security.md).

## 8. Decisões em aberto

- Banco de dados.
- ORM ou camada de acesso.
- Autenticação e número de usuários.
- Organização física dos arquivos.
- Estratégia de backup.
- Necessidade de API externa.
- Integração ou não com Immich.
- Biblioteca e convenções do design system.
- Exposição externa e proxy reverso.