# Modelo de domínio e catálogo de entidades

## 1. Visão do domínio

O domínio possui dois conjuntos centrais:

- **Inventário físico:** residência, locais, objetos e equipamentos.
- **Manutenção:** tarefas, dependências, custos e execuções.

Arquivos complementam os registros. Regras de recorrência geram ocorrências de manutenção.

## 2. Diagrama de domínio

```mermaid
classDiagram
    class Residence {
      +id
      +name
      +description
    }
    class Location {
      +id
      +name
      +type
      +parent_id
    }
    class InventoryItem {
      +id
      +name
      +description
      +category
      +condition
      +location_id
      +parent_item_id
    }
    class Equipment {
      +id
      +inventory_item_id
      +manufacturer
      +model
      +serial_number
      +warranty_until
    }
    class Task {
      +id
      +title
      +description
      +type
      +status
      +difficulty
      +symbolic_cost
      +priority
      +duration
    }
    class TaskDependency {
      +id
      +predecessor_task_id
      +successor_task_id
      +relation_type
    }
    class FinancialCost {
      +id
      +task_id
      +category
      +estimated_min
      +estimated_max
      +actual_amount
      +status
    }
    class TaskExecution {
      +id
      +task_id
      +started_at
      +completed_at
      +result
    }
    class RecurrenceRule {
      +id
      +task_id
      +interval
      +unit
      +next_due_at
    }
    class Attachment {
      +id
      +storage_key
      +media_type
      +original_name
    }
    Residence "1" --> "1..*" Location
    Location "0..1" --> "0..*" Location : parent
    Location "1" --> "0..*" InventoryItem
    InventoryItem "0..1" --> "0..*" InventoryItem : contains
    InventoryItem "1" --> "0..1" Equipment
    Task "1" --> "0..*" FinancialCost
    Task "1" --> "0..*" TaskExecution
    Task "1" --> "0..1" RecurrenceRule
    Task "1" --> "0..*" TaskDependency : predecessor
    Task "1" --> "0..*" TaskDependency : successor
```

O diagrama é conceitual. As cardinalidades exatas e as tabelas de associação estão detalhadas no modelo ER.

## 3. Catálogo de entidades

### Residence — Residência

Raiz do inventário físico. No primeiro escopo, pode haver uma residência principal, mas a entidade evita espalhar essa premissa pelo modelo.

### Location — Local

Ambiente ou subdivisão física, como cozinha, quarto, armário ou prateleira. Possui relação hierárquica com outro local.

### InventoryItem — Item do inventário

Objeto, bem ou recipiente. Pode estar associado a um local e, quando for recipiente, conter outros itens. A localização atual deve ser inequívoca.

### Equipment — Equipamento

Dados técnicos de um item que exige manutenção: fabricante, modelo, série, garantia e instalação. A proposta inicial é uma extensão um-para-um de InventoryItem.

### Task — Tarefa

Atividade doméstica. Contém tipo, situação, quatro classificações inteiras, datas e descrição.

### TaskDependency — Dependência

Relação dirigida entre uma tarefa predecessora e uma sucessora. Relações bloqueantes determinam a liberação da sucessora.

### FinancialCost — Custo financeiro

Item de estimativa, cotação ou despesa relacionado a uma tarefa. Valores monetários não substituem o custo simbólico.

### TaskExecution — Execução

Registro de uma ocorrência de execução. Preserva datas, resultado, observações e custo efetivo quando aplicável.

### RecurrenceRule — Regra de recorrência

Define a repetição planejada de uma tarefa preventiva. A regra é distinta das execuções realizadas.

### Attachment — Arquivo

Metadados de fotografia ou documento. O arquivo binário fica em armazenamento persistente; o banco guarda sua chave e metadados.

### TaskLocation — Associação tarefa-local

Associação N:N entre tarefas e locais.

### TaskItem — Associação tarefa-item

Associação N:N entre tarefas e itens do inventário.

### ItemMovement — Movimentação de item

Histórico de mudanças de localização ou recipiente de um item.

## 4. Regras de integridade do domínio

1. Dificuldade, custo simbólico, prioridade e duração são inteiros entre 0 e 5.
2. Não aceitar valores decimais nesses quatro campos.
3. Duração não representa horas ou dias.
4. Custo simbólico não representa dinheiro.
5. Uma tarefa não pode depender de si mesma.
6. O grafo de dependências não pode conter ciclos.
7. A hierarquia de locais não pode conter ciclos.
8. Um item não pode conter a si próprio nem a um ancestral.
9. Um equipamento deve estar associado a exatamente um item do inventário.
10. O histórico de execução não deve ser apagado ao editar os dados atuais da tarefa.

## 5. Decisões de modelagem pendentes

- Se uma residência poderá conter mais de uma unidade independente.
- Se itens poderão estar temporariamente sem localização conhecida.
- Se arquivos terão uma tabela de associação genérica ou tabelas associativas específicas.
- Como representar materiais planejados e consumidos.
- Se execução poderá ocorrer em múltiplas sessões antes da conclusão.