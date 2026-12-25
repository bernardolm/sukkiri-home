# Sukkiri Home

Aplicação doméstica para organizar a manutenção da residência e o inventário de objetos, ambientes e equipamentos.

O problema central é duplo: uma casa grande concentra tarefas de manutenção e organização com custos, dificuldades, durações e dependências diferentes; ao mesmo tempo, a dificuldade de localizar objetos torna necessário um inventário visual organizado por espaços.

A proposta é reunir tarefas, ambientes, objetos, fotografias, documentos, materiais, custos e histórico em um único sistema.

## Objetivos

- Registrar manutenção, reparos, melhorias e organização.
- Representar dependências entre tarefas e identificar bloqueios.
- Classificar tarefas por prioridade, dificuldade, custo simbólico e duração.
- Registrar estimativas financeiras em reais, separadas das classificações simbólicas.
- Manter inventário de objetos e equipamentos com localização hierárquica.
- Usar fotografias para facilitar a identificação de objetos e locais.
- Consultar histórico de tarefas e intervenções.
- Permitir cadastro progressivo da residência.

## Escopo

O sistema terá dois eixos integrados:

1. **Manutenção e planejamento:** tarefas, dependências, prioridades, estimativas, materiais, execução e histórico.
2. **Inventário e organização:** ambientes, locais, recipientes, objetos, equipamentos, fotografias e documentos.

Uma tarefa poderá relacionar-se a um ambiente, objeto ou equipamento, fotografias, materiais necessários, estimativas e outras tarefas.

## Regras de classificação

Os quatro campos abaixo aceitam exclusivamente números inteiros de 0 a 5:

| Campo | Significado |
|---|---|
| Dificuldade | Esforço ou complexidade para executar a tarefa |
| Custo simbólico | Classificação relativa do custo, sem representar dinheiro |
| Prioridade | Importância ou urgência relativa |
| Duração | Classificação relativa do tempo necessário |

Não aceitar decimais nesses campos. Duração é uma escala relativa, não horas. Datas e tempo estimado em horas ou dias, se necessários, serão atributos separados.

O custo simbólico não substitui o custo financeiro. Valores monetários serão registrados em reais, com discriminação e premissas próprias.

## Documentação do sistema

### Visão e requisitos
- [Visão do sistema e escopo](docs/system-overview.md)
- [Requisitos e regras de negócio](docs/requirements.md)
- [Casos de uso](docs/use-cases.md)

### Arquitetura e projeto
- [Arquitetura proposta](docs/architecture.md)
- [Diagramas de arquitetura](docs/architecture/diagrams.md)
- [Decisões de arquitetura (ADRs)](docs/adr/0001-documentation-and-architecture-status.md)

### Modelagem
- [Modelo de dados conceitual](docs/data-model.md)
- [Modelo de domínio e catálogo de entidades](docs/modeling/domain-model.md)
- [Modelo entidade-relacionamento (ER)](docs/modeling/entity-relationship.md)
- [Dicionário de dados](docs/modeling/data-dictionary.md)

### Processos e interfaces
- [Fluxos de processos e diagramas de sequência](docs/processes/workflows.md)
- [Contrato preliminar da API](docs/api.md)

### Operação
- [Implantação e operação](docs/deployment.md)
- [Segurança e privacidade](docs/security.md)

### Pesquisa e planejamento
- [Benchmark de referências](docs/benchmark.md)
- [Roadmap](docs/roadmap.md)

## Tecnologias consideradas

- Python.
- NiceGUI como principal candidato para a interface.
- Docker Compose para execução no servidor doméstico.
- Banco de dados relacional.
- Armazenamento persistente de fotografias e documentos.

As escolhas técnicas ainda precisam ser validadas. Este repositório contém documentação e planejamento, não a implementação da aplicação.

## Princípios

- Interface simples e funcional.
- Cadastro progressivo, sem burocracia.
- Relações explícitas entre tarefas, locais e objetos.
- Fotografias como apoio aos dados estruturados.
- Separação entre classificações simbólicas e valores financeiros.
- Evitar a complexidade de ferramentas empresariais.
- Diferenciar decisões confirmadas, propostas e questões pendentes.

## Estado atual

Fase de definição e documentação. A documentação descreve o sistema pretendido; diagramas, modelo ER e API são propostas de projeto, não evidência de implementação.