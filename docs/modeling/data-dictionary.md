# Dicionário de dados inicial

Este dicionário descreve os campos previstos para orientar o esquema físico. Os tipos são conceituais e deverão ser adaptados ao banco selecionado.

## 1. Convenções

- Identificadores: UUID proposto.
- Datas e horários: timestamp com fuso horário, quando aplicável.
- Datas sem horário: date.
- Valores financeiros: decimal de precisão fixa; nunca float binário.
- Textos livres: text.
- Campos enumerados: valores controlados por enumeração ou tabela de domínio.
- Campos de classificação: inteiro com restrição de intervalo.

## 2. Tabela `task`

| Campo | Tipo lógico | Obrigatório | Regra |
|---|---|---:|---|
| id | UUID | Sim | PK |
| title | Texto curto | Sim | Não vazio |
| description | Texto | Não | — |
| task_type | Enum/texto | Sim | Tipo de tarefa |
| status | Enum/texto | Sim | Estado do fluxo |
| difficulty | Inteiro | Não | 0–5 |
| symbolic_cost | Inteiro | Não | 0–5; não monetário |
| priority | Inteiro | Não | 0–5 |
| duration | Inteiro | Não | 0–5; escala relativa |
| planned_at | Timestamp | Não | Data planejada |
| started_at | Timestamp | Não | Início efetivo |
| completed_at | Timestamp | Não | Conclusão efetiva |
| created_at | Timestamp | Sim | Auditoria |
| updated_at | Timestamp | Sim | Auditoria |

Os quatro campos de classificação podem ser inicialmente opcionais para permitir cadastro progressivo. Quando preenchidos, devem ser inteiros de 0 a 5.

## 3. Tabela `location`

| Campo | Tipo lógico | Obrigatório | Regra |
|---|---|---:|---|
| id | UUID | Sim | PK |
| residence_id | UUID | Sim | FK |
| parent_location_id | UUID | Não | FK para location |
| name | Texto curto | Sim | Não vazio |
| location_type | Enum/texto | Sim | Ex.: cômodo, armário, prateleira |
| description | Texto | Não | — |
| created_at | Timestamp | Sim | Auditoria |

## 4. Tabela `inventory_item`

| Campo | Tipo lógico | Obrigatório | Regra |
|---|---|---:|---|
| id | UUID | Sim | PK |
| location_id | UUID | Não | FK; nulo se não localizado |
| parent_item_id | UUID | Não | FK para recipiente pai |
| name | Texto curto | Sim | Não vazio |
| category | Texto/enum | Não | Categoria |
| description | Texto | Não | — |
| condition | Texto/enum | Não | Estado de conservação |
| acquired_on | Date | Não | Aquisição |
| created_at | Timestamp | Sim | Auditoria |
| updated_at | Timestamp | Sim | Auditoria |

A regra de domínio deve evitar que `location_id` e `parent_item_id` indiquem simultaneamente duas localizações atuais incompatíveis. A política exata deverá ser definida.

## 5. Tabela `equipment`

| Campo | Tipo lógico | Obrigatório | Regra |
|---|---|---:|---|
| id | UUID | Sim | PK |
| inventory_item_id | UUID | Sim | FK e UNIQUE |
| manufacturer | Texto curto | Não | Fabricante |
| model | Texto curto | Não | Modelo |
| serial_number | Texto curto | Não | Número de série |
| installed_on | Date | Não | Instalação |
| warranty_until | Date | Não | Fim da garantia |

## 6. Tabela `task_dependency`

| Campo | Tipo lógico | Obrigatório | Regra |
|---|---|---:|---|
| id | UUID | Sim | PK |
| predecessor_task_id | UUID | Sim | FK para task |
| successor_task_id | UUID | Sim | FK para task |
| relation_type | Enum/texto | Sim | blocking ou related |
| created_at | Timestamp | Sim | Auditoria |

Restrições: predecessora diferente da sucessora, relação única e ausência de ciclos para relações bloqueantes.

## 7. Tabela `financial_cost`

| Campo | Tipo lógico | Obrigatório | Regra |
|---|---|---:|---|
| id | UUID | Sim | PK |
| task_id | UUID | Sim | FK |
| category | Enum/texto | Sim | material, labor, freight, other |
| description | Texto | Sim | Descrição |
| estimated_min | Decimal | Não | Maior ou igual a zero |
| estimated_max | Decimal | Não | Maior ou igual ao mínimo |
| actual_amount | Decimal | Não | Maior ou igual a zero |
| currency | Texto curto | Sim | BRL inicialmente |
| status | Enum/texto | Sim | estimate, quote, committed, paid |
| source | Texto | Não | Fornecedor ou referência |
| assumptions | Texto | Não | Premissas |
| reference_date | Date | Não | Data da informação |

## 8. Tabela `task_execution`

| Campo | Tipo lógico | Obrigatório | Regra |
|---|---|---:|---|
| id | UUID | Sim | PK |
| task_id | UUID | Sim | FK |
| started_at | Timestamp | Não | Início |
| completed_at | Timestamp | Não | Conclusão |
| result | Texto | Não | Resultado |
| notes | Texto | Não | Observações |

## 9. Tabela `recurrence_rule`

| Campo | Tipo lógico | Obrigatório | Regra |
|---|---|---:|---|
| id | UUID | Sim | PK |
| task_id | UUID | Sim | FK e UNIQUE |
| interval_value | Inteiro | Sim | Maior que zero |
| interval_unit | Enum/texto | Sim | day, week, month, year |
| starts_on | Date | Sim | Início |
| next_due_on | Date | Sim | Próxima ocorrência |
| ends_on | Date | Não | Encerramento |

## 10. Tabela `attachment`

| Campo | Tipo lógico | Obrigatório | Regra |
|---|---|---:|---|
| id | UUID | Sim | PK |
| storage_key | Texto | Sim | Chave única no armazenamento |
| original_name | Texto | Sim | Nome original |
| media_type | Texto | Sim | MIME type |
| size_bytes | Inteiro grande | Sim | Maior que zero |
| checksum | Texto | Não | Integridade |
| created_at | Timestamp | Sim | Inclusão |

## 11. Valores controlados a definir

- task_type: manutenção preventiva, reparo, melhoria, organização, compra, inspeção.
- task.status: a definir; sugestão inicial: aberta, em andamento, concluída, cancelada, arquivada.
- relation_type: bloqueante ou relacionada.
- financial_cost.category: material, mão de obra, frete, adicional, outro.
- financial_cost.status: estimativa, cotação, contratado, pago.
- location_type: residência, área, cômodo, móvel, compartimento, outro.

## 12. Observações de integridade

- Os quatro campos inteiros de 0 a 5 devem ter validação na aplicação e no banco.
- Não utilizar ponto flutuante para valores monetários.
- Datas de conclusão não devem anteceder datas de início, quando ambas existirem.
- Valores mínimo e máximo devem manter a ordem.
- Exclusões de locais e itens devem considerar referências em tarefas e histórico.
- Arquivos referenciados não devem ser removidos fisicamente enquanto houver vínculos ativos.