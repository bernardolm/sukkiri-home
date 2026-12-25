# API da aplicação — contrato preliminar

## 1. Situação

A API ainda não foi implementada nem definida como interface pública. Este documento registra uma proposta de recursos e operações que poderá orientar a camada de aplicação e uma eventual API HTTP.

A interface NiceGUI poderá consumir diretamente os serviços internos no primeiro momento. Não é obrigatório expor endpoints HTTP externos na primeira versão.

## 2. Recursos conceituais

| Recurso | Finalidade |
|---|---|
| `/tasks` | Tarefas |
| `/tasks/{id}/dependencies` | Dependências de uma tarefa |
| `/tasks/{id}/executions` | Execuções |
| `/tasks/{id}/costs` | Custos |
| `/locations` | Locais |
| `/inventory-items` | Objetos e recipientes |
| `/equipment` | Dados técnicos de equipamentos |
| `/attachments` | Metadados e arquivos |
| `/recurrence-rules` | Regras de recorrência |
| `/dashboard` | Resumos e tarefas liberadas |

## 3. Operações candidatas

| Método | Recurso | Operação |
|---|---|---|
| GET | /tasks | Listar e filtrar tarefas |
| POST | /tasks | Criar tarefa |
| GET | /tasks/{id} | Consultar tarefa |
| PATCH | /tasks/{id} | Alterar tarefa |
| POST | /tasks/{id}/complete | Concluir tarefa |
| GET | /tasks/{id}/dependencies | Consultar dependências |
| POST | /tasks/{id}/dependencies | Criar dependência |
| DELETE | /tasks/{id}/dependencies/{dependency_id} | Remover dependência |
| GET | /locations | Listar locais |
| POST | /locations | Criar local |
| GET | /inventory-items | Consultar inventário |
| POST | /inventory-items | Cadastrar item |
| POST | /inventory-items/{id}/move | Movimentar item |
| POST | /attachments | Enviar arquivo |
| POST | /tasks/{id}/costs | Registrar custo |

## 4. Regras do contrato

- Os campos dificuldade, custo simbólico, prioridade e duração aceitam apenas inteiros de 0 a 5.
- Erros de validação devem identificar o campo e a regra violada.
- Dependências inválidas ou circulares devem retornar erro de domínio.
- Valores financeiros devem usar representação decimal segura.
- Datas devem ter formato e fuso horário definidos no contrato final.
- Listagens deverão suportar paginação e filtros.
- A autorização deverá ser aplicada também aos arquivos.

## 5. Exemplo conceitual de tarefa

```json
{
  "title": "Revisar vazamento na pia",
  "description": "Verificar sifão e conexões",
  "task_type": "repair",
  "status": "open",
  "difficulty": 2,
  "symbolic_cost": 1,
  "priority": 4,
  "duration": 1
}
```

O exemplo é ilustrativo. Os nomes finais dos estados e tipos ainda precisam ser definidos.

## 6. Decisões pendentes

- Se haverá API HTTP pública ou apenas serviços internos.
- Framework HTTP e autenticação.
- Convenção de erros e paginação.
- Versionamento.
- Upload direto ou por URL temporária.
- Contrato definitivo de datas e valores monetários.