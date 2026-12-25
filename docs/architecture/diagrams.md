# Diagramas de arquitetura

Os diagramas representam a arquitetura lógica pretendida. Não descrevem serviços já implantados.

## 1. Contexto do sistema

```mermaid
flowchart TB
    User[Usuário doméstico]
    Browser[Navegador]
    System[Sukkiri Home]
    DB[(Banco relacional)]
    Files[(Volume de fotografias e documentos)]
    FutureAI[Serviço externo de pesquisa visual / IA]

    User --> Browser
    Browser --> System
    System --> DB
    System --> Files
    System -. integração futura e opcional .-> FutureAI
```

## 2. Arquitetura lógica em camadas

```mermaid
flowchart TB
    subgraph Presentation["Apresentação"]
        UI[Interface web - NiceGUI, candidato]
        Views[Páginas, formulários e componentes]
    end

    subgraph Application["Aplicação"]
        Services[Serviços de aplicação]
        Validation[Validação e regras de negócio]
        Queries[Consultas e filtros]
    end

    subgraph Domain["Domínio"]
        Tasks[Manutenção e tarefas]
        Inventory[Inventário e locais]
        Costs[Custos e estimativas]
        History[Histórico e recorrência]
    end

    subgraph Infrastructure["Infraestrutura"]
        Repositories[Repositórios / persistência]
        RelDB[(Banco relacional)]
        FileStore[(Armazenamento de arquivos)]
    end

    UI --> Views --> Services
    Services --> Validation
    Services --> Queries
    Validation --> Tasks
    Validation --> Inventory
    Validation --> Costs
    Validation --> History
    Queries --> Repositories
    Tasks --> Repositories
    Inventory --> Repositories
    Costs --> Repositories
    History --> Repositories
    Repositories --> RelDB
    Services --> FileStore
```

## 3. Componentes de implantação

```mermaid
flowchart TB
    Client[Dispositivo na rede doméstica]
    subgraph Host["Servidor doméstico"]
        subgraph Compose["Docker Compose"]
            App[Contêiner da aplicação Python]
            DB[Contêiner do banco, se escolhido]
        end
        Data[(Volume persistente do banco)]
        Media[(Volume persistente de arquivos)]
        Backup[(Destino de backup)]
    end

    Client -->|HTTP/HTTPS na rede local| App
    App --> DB
    DB --> Data
    App --> Media
    Data -. backup .-> Backup
    Media -. backup .-> Backup
```

## 4. Responsabilidades dos módulos

| Módulo | Responsabilidade |
|---|---|
| Interface | Apresentar informações e capturar ações |
| Tarefas | Cadastro, situação, classificação e execução |
| Dependências | Validar relações e calcular bloqueios |
| Inventário | Objetos, recipientes e localização |
| Locais | Hierarquia física da residência |
| Custos | Estimativas, cotações e valores efetivos |
| Arquivos | Metadados e armazenamento de fotografias/documentos |
| Histórico | Eventos, movimentações e execuções |
| Recorrência | Regras e geração de ocorrências |

## 5. Fluxo de uma operação

```mermaid
sequenceDiagram
    actor User as Usuário
    participant UI as Interface
    participant App as Serviço de aplicação
    participant Domain as Regras de domínio
    participant DB as Banco de dados

    User->>UI: Solicita criação/alteração
    UI->>App: Envia dados
    App->>Domain: Valida regras
    Domain-->>App: Resultado da validação
    alt Dados válidos
        App->>DB: Persiste alteração
        DB-->>App: Confirmação
        App-->>UI: Resultado
        UI-->>User: Atualiza visualização
    else Dados inválidos
        App-->>UI: Erros de validação
        UI-->>User: Apresenta campos e motivos
    end
```

## 6. Decisões ainda não fechadas

- NiceGUI é candidato, não decisão técnica definitiva.
- Banco relacional ainda não escolhido.
- Banco em contêiner separado é uma opção, não requisito.
- Não está definido se haverá proxy reverso.
- Não está definido se o acesso será exclusivamente local ou por VPN.
- IA e pesquisa visual são integrações futuras e opcionais.