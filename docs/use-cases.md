# Casos de uso

## 1. Atores

- **Usuário doméstico:** ator principal. Mantém o inventário, planeja tarefas e registra execuções.
- **Armazenamento de arquivos:** serviço técnico utilizado para guardar e recuperar fotografias e documentos.
- **Serviço de IA/pesquisa visual:** ator externo opcional, considerado apenas para uma evolução futura.

## 2. Diagrama geral de casos de uso

```mermaid
flowchart LR
    U[Usuário doméstico]
    S[(Sukkiri Home)]
    F[Armazenamento de arquivos]
    AI[Serviço de IA / pesquisa visual]

    U --> UC1([Consultar painel e tarefas])
    U --> UC2([Gerenciar tarefas])
    U --> UC3([Gerenciar dependências])
    U --> UC4([Gerenciar locais])
    U --> UC5([Gerenciar inventário])
    U --> UC6([Anexar fotos e documentos])
    U --> UC7([Registrar custos])
    U --> UC8([Registrar execução])
    U --> UC9([Consultar histórico])
    U --> UC10([Gerenciar manutenção recorrente])

    UC1 --- S
    UC2 --- S
    UC3 --- S
    UC4 --- S
    UC5 --- S
    UC6 --- S
    UC7 --- S
    UC8 --- S
    UC9 --- S
    UC10 --- S
    UC6 --> F
    UC5 -. evolução opcional .-> AI
```

## 3. Catálogo de casos de uso

| ID | Caso de uso | Ator principal | Prioridade |
|---|---|---|---|
| UC-01 | Consultar painel de tarefas | Usuário doméstico | Alta |
| UC-02 | Cadastrar e editar tarefa | Usuário doméstico | Alta |
| UC-03 | Classificar tarefa | Usuário doméstico | Alta |
| UC-04 | Definir dependência entre tarefas | Usuário doméstico | Alta |
| UC-05 | Consultar tarefas bloqueadas e liberadas | Usuário doméstico | Alta |
| UC-06 | Cadastrar local | Usuário doméstico | Alta |
| UC-07 | Cadastrar objeto ou recipiente | Usuário doméstico | Alta |
| UC-08 | Movimentar objeto | Usuário doméstico | Média |
| UC-09 | Anexar fotografia ou documento | Usuário doméstico | Alta |
| UC-10 | Registrar estimativa ou despesa | Usuário doméstico | Média |
| UC-11 | Iniciar e concluir tarefa | Usuário doméstico | Alta |
| UC-12 | Consultar histórico | Usuário doméstico | Média |
| UC-13 | Configurar manutenção recorrente | Usuário doméstico | Média |

## 4. Especificação dos casos de uso

### UC-01 — Consultar painel de tarefas

**Objetivo:** apresentar uma visão resumida do trabalho pendente.

**Pré-condições:** existem tarefas cadastradas; se não houver, o painel apresenta estado vazio.

**Fluxo principal:**
1. Usuário abre o painel.
2. Sistema consulta tarefas e dependências.
3. Sistema separa tarefas abertas, bloqueadas, liberadas e concluídas.
4. Sistema apresenta prioridades e próximos vencimentos, quando houver.

**Alternativas:**
- Sem tarefas cadastradas: apresentar orientação para criar a primeira tarefa.
- Falha de consulta: informar erro sem descartar dados.

**Pós-condição:** nenhuma alteração de dados.

### UC-02 — Cadastrar e editar tarefa

**Objetivo:** registrar uma atividade da residência.

**Pré-condições:** usuário acessa o módulo de tarefas.

**Fluxo principal:**
1. Usuário seleciona nova tarefa.
2. Informa título, descrição, tipo e situação inicial.
3. Informa classificações, se conhecidas.
4. Relaciona locais, objetos ou equipamentos, se aplicável.
5. Salva.
6. Sistema valida os dados e persiste a tarefa.

**Alternativas:**
- Campo obrigatório ausente: destacar o campo.
- Classificação decimal ou fora de 0–5: rejeitar e informar o intervalo aceito.
- Local ou objeto não cadastrado: permitir salvar sem relação ou interromper para cadastrar, conforme decisão de interface.

**Pós-condição:** tarefa registrada e disponível para consulta.

### UC-03 — Classificar tarefa

**Objetivo:** atribuir as quatro classificações padronizadas.

**Fluxo principal:**
1. Usuário informa dificuldade, custo simbólico, prioridade e duração.
2. Sistema valida cada valor como inteiro entre 0 e 5.
3. Sistema salva as classificações.

**Regra:** os campos não aceitam decimais. Duração é classificação relativa, não unidade de tempo. Custo simbólico não é valor monetário.

### UC-04 — Definir dependência entre tarefas

**Objetivo:** indicar que uma tarefa precisa aguardar outra.

**Pré-condições:** as duas tarefas existem.

**Fluxo principal:**
1. Usuário abre a tarefa sucessora.
2. Seleciona a tarefa predecessora.
3. Define a relação como dependência bloqueante.
4. Sistema verifica autorrelacionamento e ciclos.
5. Sistema salva a relação.
6. Sistema recalcula o estado de bloqueio.

**Alternativas:**
- Tarefa igual à predecessora: rejeitar.
- Dependência criaria ciclo: rejeitar e explicar a cadeia conflitante.
- Uma das tarefas não existe ou foi arquivada: impedir a associação.

**Pós-condição:** a dependência aparece nas duas tarefas, com direção consistente.

### UC-05 — Consultar tarefas bloqueadas e liberadas

**Objetivo:** identificar o que pode ser executado.

**Fluxo principal:**
1. Usuário abre o painel ou lista de tarefas.
2. Sistema identifica predecessoras pendentes.
3. Sistema apresenta tarefas bloqueadas e respectivas causas.
4. Sistema apresenta tarefas abertas sem bloqueios pendentes como liberadas.

**Regra:** uma tarefa concluída não conclui automaticamente suas sucessoras.

### UC-06 — Cadastrar local

**Objetivo:** representar um espaço da residência.

**Fluxo principal:**
1. Usuário seleciona novo local.
2. Informa nome e tipo.
3. Opcionalmente seleciona um local pai.
4. Sistema valida a hierarquia.
5. Sistema salva.

**Alternativas:** impedir que o local seja seu próprio ancestral e impedir ciclos na hierarquia.

### UC-07 — Cadastrar objeto ou recipiente

**Objetivo:** registrar um bem e sua localização.

**Fluxo principal:**
1. Usuário informa nome e descrição.
2. Seleciona categoria.
3. Define localização ou recipiente pai.
4. Opcionalmente adiciona fotografia.
5. Salva o registro.

**Pós-condição:** objeto aparece no inventário e pode ser pesquisado.

### UC-08 — Movimentar objeto

**Objetivo:** atualizar a localização física de um item.

**Fluxo principal:**
1. Usuário abre o objeto.
2. Seleciona nova localização ou recipiente.
3. Informa a data da movimentação, se necessário.
4. Sistema registra a mudança no histórico.
5. Sistema atualiza a localização atual.

**Alternativas:** impedir que um objeto seja colocado dentro de si mesmo ou de um descendente.

### UC-09 — Anexar fotografia ou documento

**Objetivo:** complementar um registro com arquivo.

**Fluxo principal:**
1. Usuário seleciona um registro.
2. Escolhe arquivo.
3. Sistema valida formato e tamanho.
4. Sistema armazena o arquivo.
5. Sistema registra metadados e vínculo.
6. Sistema apresenta o arquivo no registro.

**Alternativas:** falha no armazenamento não deve deixar vínculo quebrado; formato não permitido deve ser rejeitado.

### UC-10 — Registrar estimativa ou despesa

**Objetivo:** registrar custo financeiro de uma tarefa.

**Fluxo principal:**
1. Usuário abre a área de custos da tarefa.
2. Informa categoria, descrição e valores.
3. Informa fonte, data e premissas, quando disponíveis.
4. Seleciona situação do valor.
5. Sistema valida e salva.

**Regra:** valores monetários são independentes do custo simbólico. Estimativas não podem ser apresentadas como valores pagos.

### UC-11 — Iniciar e concluir tarefa

**Objetivo:** registrar a execução de uma atividade.

**Fluxo principal:**
1. Usuário abre tarefa liberada.
2. Inicia a execução.
3. Sistema registra data de início.
4. Usuário informa resultado e observações.
5. Usuário conclui a tarefa.
6. Sistema registra conclusão e atualiza dependências sucessoras.

**Alternativas:**
- Tarefa bloqueada: impedir início ou exigir ação explícita de exceção, decisão ainda pendente.
- Execução interrompida: permitir registrar pausa ou cancelamento, conforme estados definidos.

### UC-12 — Consultar histórico

**Objetivo:** recuperar intervenções e alterações anteriores.

**Fluxo principal:**
1. Usuário abre tarefa, objeto ou local.
2. Seleciona histórico.
3. Sistema apresenta eventos em ordem cronológica.

### UC-13 — Configurar manutenção recorrente

**Objetivo:** definir a repetição de uma tarefa preventiva.

**Fluxo principal:**
1. Usuário abre ou cria tarefa preventiva.
2. Define frequência, intervalo e data inicial.
3. Sistema registra a regra.
4. Na data aplicável, sistema gera ou disponibiliza uma ocorrência.
5. Execuções são registradas separadamente.

**Decisão pendente:** definir se a próxima ocorrência será criada automaticamente ou apenas exibida como pendente.

## 5. Regras transversais

- Toda alteração persistida deve ser validada na camada de aplicação.
- As quatro escalas permanecem inteiras, limitadas a 0–5.
- Relações hierárquicas e dependências não podem formar ciclos.
- A conclusão de uma tarefa não altera automaticamente o estado de conclusão de outras.
- Arquivos devem ser persistidos antes de criar vínculo definitivo.
- Ações que alteram histórico devem preservar data e contexto da alteração.