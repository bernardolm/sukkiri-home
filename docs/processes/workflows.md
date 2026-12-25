# Fluxos de processos e diagramas

## 1. Criar tarefa com dependência

```mermaid
flowchart TD
    A([Início]) --> B[Usuário inicia cadastro]
    B --> C[Preenche dados da tarefa]
    C --> D[Informa classificações]
    D --> E{Classificações são inteiros de 0 a 5?}
    E -- Não --> F[Apresentar erros de validação]
    F --> C
    E -- Sim --> G[Seleciona predecessoras]
    G --> H{Dependência cria ciclo?}
    H -- Sim --> I[Rejeitar dependência e explicar conflito]
    I --> G
    H -- Não --> J[Salvar tarefa e dependências]
    J --> K[Calcular bloqueios]
    K --> L([Fim])
```

## 2. Liberar tarefas após conclusão

```mermaid
flowchart TD
    A([Conclusão solicitada]) --> B[Validar tarefa]
    B --> C[Registrar conclusão]
    C --> D[Consultar tarefas sucessoras]
    D --> E{Há predecessoras pendentes?}
    E -- Sim --> F[Manter sucessora bloqueada]
    E -- Não --> G[Marcar sucessora como liberada]
    F --> H[Atualizar painel]
    G --> H
    H --> I([Fim])
```

A liberação não conclui automaticamente tarefas sucessoras.

## 3. Movimentar objeto

```mermaid
flowchart TD
    A([Início]) --> B[Selecionar objeto]
    B --> C[Selecionar novo local ou recipiente]
    C --> D{Destino é o próprio objeto ou descendente?}
    D -- Sim --> E[Rejeitar movimentação]
    E --> C
    D -- Não --> F[Registrar localização anterior e destino]
    F --> G[Atualizar localização atual]
    G --> H([Fim])
```

## 4. Registrar custo

```mermaid
flowchart TD
    A([Início]) --> B[Selecionar tarefa]
    B --> C[Informar categoria e descrição]
    C --> D[Informar valor e situação]
    D --> E{Valores válidos?}
    E -- Não --> F[Exibir validação]
    F --> C
    E -- Sim --> G[Salvar item de custo]
    G --> H[Atualizar resumo financeiro da tarefa]
    H --> I([Fim])
```

## 5. Sequência: concluir tarefa

```mermaid
sequenceDiagram
    actor U as Usuário
    participant UI as Interface
    participant TS as Serviço de tarefas
    participant DS as Serviço de dependências
    participant DB as Banco de dados

    U->>UI: Concluir tarefa
    UI->>TS: complete(task_id, result)
    TS->>DB: Atualizar tarefa e registrar execução
    DB-->>TS: Confirma persistência
    TS->>DS: Recalcular sucessoras
    DS->>DB: Consultar dependências e estados
    DB-->>DS: Relações e tarefas
    DS-->>TS: Situação de bloqueio atualizada
    TS-->>UI: Resultado
    UI-->>U: Exibir confirmação e tarefas liberadas
```

## 6. Sequência: anexar fotografia

```mermaid
sequenceDiagram
    actor U as Usuário
    participant UI as Interface
    participant AS as Serviço de arquivos
    participant FS as Armazenamento
    participant DB as Banco de dados

    U->>UI: Seleciona arquivo e registro
    UI->>AS: Envia arquivo e destino
    AS->>AS: Validar formato e tamanho
    AS->>FS: Gravar arquivo
    FS-->>AS: Retornar chave de armazenamento
    AS->>DB: Criar metadados e associação
    DB-->>AS: Confirmar persistência
    AS-->>UI: Retornar anexo
    UI-->>U: Exibir fotografia/documento
```

Se a persistência dos metadados falhar após gravar o arquivo, a implementação deverá remover o arquivo órfão ou registrar uma rotina de reconciliação.

## 7. Recorrência

A regra de recorrência define quando uma nova ocorrência deve ficar disponível. A política de geração automática versus criação sob demanda ainda não foi decidida. O histórico deve preservar cada execução independentemente da regra atual.