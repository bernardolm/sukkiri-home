# Modelo entidade-relacionamento

## 1. Convenções

- PK: chave primária.
- FK: chave estrangeira.
- UQ: restrição de unicidade.
- 1:N: um para muitos.
- N:N: muitos para muitos, resolvido por tabela associativa.
- Os nomes de tabela e coluna são propostas lógicas, não migrações implementadas.
- Tipos SQL definitivos dependem do banco escolhido.

## 2. Diagrama ER

```mermaid
erDiagram
    RESIDENCE ||--o{ LOCATION : contains
    LOCATION o|--o{ LOCATION : parent_of
    LOCATION ||--o{ INVENTORY_ITEM : locates
    INVENTORY_ITEM o|--o{ INVENTORY_ITEM : contains
    INVENTORY_ITEM ||--o| EQUIPMENT : specializes

    TASK ||--o{ TASK_LOCATION : relates
    LOCATION ||--o{ TASK_LOCATION : referenced_by
    TASK ||--o{ TASK_ITEM : relates
    INVENTORY_ITEM ||--o{ TASK_ITEM : referenced_by

    TASK ||--o{ TASK_DEPENDENCY : predecessor
    TASK ||--o{ TASK_DEPENDENCY : successor
    TASK ||--o{ FINANCIAL_COST : has_cost
    TASK ||--o{ TASK_EXECUTION : has_execution
    TASK ||--o| RECURRENCE_RULE : repeats
    TASK ||--o{ TASK_ATTACHMENT : has_file
    ATTACHMENT ||--o{ TASK_ATTACHMENT : attached_as
    INVENTORY_ITEM ||--o{ ITEM_ATTACHMENT : has_file
    ATTACHMENT ||--o{ ITEM_ATTACHMENT : attached_as
    LOCATION ||--o{ LOCATION_ATTACHMENT : has_file
    ATTACHMENT ||--o{ LOCATION_ATTACHMENT : attached_as
    INVENTORY_ITEM ||--o{ ITEM_MOVEMENT : movement_history
    LOCATION o|--o{ ITEM_MOVEMENT : from_or_to

    RESIDENCE {
        uuid id PK
        string name
        text description
        datetime created_at
    }
    LOCATION {
        uuid id PK
        uuid residence_id FK
        uuid parent_location_id FK
        string name
        string location_type
        text description
    }
    INVENTORY_ITEM {
        uuid id PK
        uuid location_id FK
        uuid parent_item_id FK
        string name
        string category
        string condition
        text description
    }
    EQUIPMENT {
        uuid id PK
        uuid inventory_item_id FK
        string manufacturer
        string model
        string serial_number
        date acquired_on
        date warranty_until
    }
    TASK {
        uuid id PK
        string title
        text description
        string task_type
        string status
        int difficulty
        int symbolic_cost
        int priority
        int duration
        datetime planned_at
        datetime started_at
        datetime completed_at
    }
    TASK_LOCATION {
        uuid task_id FK
        uuid location_id FK
    }
    TASK_ITEM {
        uuid task_id FK
        uuid inventory_item_id FK
    }
    TASK_DEPENDENCY {
        uuid id PK
        uuid predecessor_task_id FK
        uuid successor_task_id FK
        string relation_type
    }
    FINANCIAL_COST {
        uuid id PK
        uuid task_id FK
        string category
        decimal estimated_min
        decimal estimated_max
        decimal actual_amount
        string status
        string currency
        date reference_date
    }
    TASK_EXECUTION {
        uuid id PK
        uuid task_id FK
        datetime started_at
        datetime completed_at
        text result
        text notes
    }
    RECURRENCE_RULE {
        uuid id PK
        uuid task_id FK
        int interval_value
        string interval_unit
        date next_due_on
    }
    ATTACHMENT {
        uuid id PK
        string storage_key
        string original_name
        string media_type
        bigint size_bytes
        datetime created_at
    }
    TASK_ATTACHMENT {
        uuid task_id FK
        uuid attachment_id FK
        string caption
    }
    ITEM_ATTACHMENT {
        uuid inventory_item_id FK
        uuid attachment_id FK
        string caption
    }
    LOCATION_ATTACHMENT {
        uuid location_id FK
        uuid attachment_id FK
        string caption
    }
    ITEM_MOVEMENT {
        uuid id PK
        uuid inventory_item_id FK
        uuid from_location_id FK
        uuid to_location_id FK
        uuid from_parent_item_id
        uuid to_parent_item_id
        datetime moved_at
        text notes
    }
```

## 3. Cardinalidades e justificativas

| Relação | Cardinalidade | Justificativa |
|---|---|---|
| Residência–Local | 1:N | Uma residência possui vários locais |
| Local–Local | 1:N recursiva | Um local pode conter subdivisões |
| Local–Item | 1:N | Um local contém vários itens |
| Item–Item | 1:N recursiva | Um recipiente pode conter itens |
| Item–Equipamento | 1:0..1 | Nem todo item é equipamento |
| Tarefa–Local | N:N | Uma tarefa pode afetar vários locais |
| Tarefa–Item | N:N | Uma tarefa pode afetar vários itens |
| Tarefa–Dependência | 1:N em cada papel | Uma tarefa pode bloquear e depender de várias tarefas |
| Tarefa–Custo | 1:N | Uma tarefa pode ter diversos componentes de custo |
| Tarefa–Execução | 1:N | Uma tarefa pode ter mais de um registro de execução |
| Tarefa–Recorrência | 1:0..1 | Uma tarefa pode ter uma regra de repetição |
| Item–Movimentação | 1:N | O item mantém histórico de movimentação |

## 4. Restrições e índices recomendados

- CHECK para os quatro campos de classificação: inteiro entre 0 e 5.
- UNIQUE em `equipment.inventory_item_id`.
- UNIQUE composto em `task_location(task_id, location_id)`.
- UNIQUE composto em `task_item(task_id, inventory_item_id)`.
- CHECK para impedir `predecessor_task_id = successor_task_id`.
- UNIQUE composto para impedir duplicação da mesma dependência.
- Índices nas FKs e nos campos usados em filtros, como situação, prioridade e nome.
- Validação transacional para impedir ciclos em dependências e hierarquias.

A validação de ciclos exige lógica na aplicação ou mecanismo específico do banco; um CHECK simples não é suficiente.

## 5. Arquivos

O modelo usa tabelas associativas específicas para tarefa, item e local. Isso mantém integridade referencial por FK e evita uma associação polimórfica sem FK real.

Se outros tipos de registro precisarem de anexos, uma nova tabela associativa deverá ser criada ou a estratégia revista explicitamente.

## 6. Questões a decidir antes do esquema físico

- Tipo definitivo das chaves: UUID ou inteiro.
- Banco de dados.
- Precisão e escala dos valores monetários.
- Política de exclusão lógica e retenção.
- Se a localização atual do item será derivada do último movimento ou mantida em FK.
- Se a tarefa terá uma situação de bloqueio persistida ou calculada em consulta.
- Se a residência será obrigatória em todas as relações ou haverá suporte a múltiplas residências.