# Modelo de dados conceitual

Este documento resume as entidades e relações necessárias para a primeira versão. Não é um esquema SQL definitivo.

## Entidades principais

- **Residência:** unidade residencial gerenciada.
- **Local:** espaço físico, com hierarquia ilimitada, como residência > cozinha > armário > prateleira.
- **Objeto:** bem que precisa ser localizado ou organizado; também pode representar um recipiente.
- **Equipamento:** extensão de um objeto com dados técnicos e de manutenção.
- **Tarefa:** atividade a executar ou já executada.
- **Dependência:** relação dirigida entre tarefa predecessora e sucessora.
- **Custo financeiro:** estimativa, cotação ou despesa associada a uma tarefa.
- **Arquivo:** fotografia ou documento armazenado fora do banco, com metadados no banco.
- **Execução:** ocorrência de trabalho realizado.
- **Recorrência:** regra para repetir atividade preventiva.
- **Movimentação:** histórico de mudança de localização de um objeto.

## Escalas inteiras obrigatórias

| Campo | Tipo | Mínimo | Máximo |
|---|---|---:|---:|
| Dificuldade | Inteiro | 0 | 5 |
| Custo simbólico | Inteiro | 0 | 5 |
| Prioridade | Inteiro | 0 | 5 |
| Duração | Inteiro | 0 | 5 |

Não aceitar decimais. A validação deve ocorrer na interface e na camada de aplicação, e ser reforçada no banco quando suportado.

Duração é uma classificação relativa. Horas, dias e datas devem ser campos separados, se necessários. O custo simbólico não será calculado automaticamente a partir dos valores monetários.

## Relacionamentos

- Residência contém locais.
- Local contém sublocais e pode conter objetos.
- Objeto possui localização atual e pode conter outros objetos.
- Equipamento complementa o cadastro de um objeto.
- Tarefa relaciona-se a locais e objetos por associações N:N.
- Tarefa relaciona-se a outras tarefas por dependências.
- Tarefa possui custos, arquivos e registros de execução.
- Recorrência define a repetição de uma tarefa.
- Movimentação preserva o histórico de localização dos objetos.

## Documentação detalhada

- [Modelo de domínio e catálogo de entidades](modeling/domain-model.md)
- [Modelo entidade-relacionamento (ER), cardinalidades e restrições](modeling/entity-relationship.md)
- [Dicionário de dados e regras de campos](modeling/data-dictionary.md)

## Decisões pendentes

- Equipamento como subtipo de objeto ou entidade vinculada.
- Histórico de movimentação de objetos.
- Possibilidade de múltiplas localizações simultâneas.
- Representação de materiais e serviços previstos.
- Versionamento de estimativas de custo.
- Modelagem de tarefas recorrentes.
- Banco de dados e tipos físicos definitivos.