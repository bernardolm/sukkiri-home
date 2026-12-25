# Modelo de dados conceitual

Este documento descreve entidades e relações necessárias para a primeira versão. Não é um esquema SQL definitivo.

## Residência

Representa a unidade residencial gerenciada. Atributos possíveis: nome, descrição, endereço opcional e observações.

## Local

Representa um espaço físico. Atributos: nome, descrição, tipo, local pai e observações.

A hierarquia poderá representar: residência > cozinha > armário > prateleira. Não deve haver profundidade fixa.

## Objeto

Representa um bem que precisa ser localizado ou organizado. Atributos possíveis: nome, descrição, categoria, localização atual, fotografia principal, estado de conservação, observações e data de aquisição.

Um recipiente, como caixa ou gaveta, poderá conter outros objetos.

## Equipamento

Representa um objeto com informações específicas de manutenção: fabricante, modelo, número de série, aquisição, instalação, garantia, manual, localização e observações.

A relação entre equipamento e objeto deverá evitar duplicação desnecessária.

## Tarefa

Representa uma atividade a executar ou já executada.

Atributos básicos: título, descrição, tipo, situação, prioridade, dificuldade, custo simbólico, duração, datas de criação e planejamento, início, conclusão e observações.

### Escalas inteiras obrigatórias

| Campo | Tipo | Mínimo | Máximo |
|---|---|---:|---:|
| Dificuldade | Inteiro | 0 | 5 |
| Custo simbólico | Inteiro | 0 | 5 |
| Prioridade | Inteiro | 0 | 5 |
| Duração | Inteiro | 0 | 5 |

Não aceitar decimais. A validação deve ocorrer na interface e na camada de aplicação, e ser reforçada no banco quando suportado.

Duração é uma classificação relativa. Horas, dias e datas devem ser campos separados, se necessários.

## Dependência entre tarefas

Entidade associativa com tarefa predecessora, tarefa sucessora, tipo de relação e observação.

Tipos iniciais:

- **Depende de:** a sucessora aguarda a predecessora.
- **Relacionada a:** existe relação sem bloqueio obrigatório.

A direção deve ser inequívoca. Não permitir autorrelacionamento nem ciclos.

## Custo financeiro

Representa estimativa, cotação ou despesa de uma tarefa.

Atributos: categoria (material, mão de obra, frete, adicional ou outra), descrição, valor mínimo, máximo e efetivo, moeda (inicialmente BRL), situação, fonte/fornecedor, premissas e data.

O custo simbólico não será calculado automaticamente a partir dos valores monetários.

## Arquivo

Representa fotografia ou documento. Atributos: nome original, identificador de armazenamento, tipo de conteúdo, tamanho, data de inclusão, legenda e metadados.

Arquivos poderão associar-se a tarefas, objetos, equipamentos e locais, com múltiplos arquivos por registro.

## Histórico de execução

Representa uma ocorrência de trabalho realizado. Atributos: tarefa, início, conclusão, descrição do trabalho, resultado, custo efetivo e observações.

Uma tarefa recorrente poderá ter várias ocorrências.

## Recorrência

Representa a regra para repetir atividade preventiva. Atributos possíveis: frequência, intervalo, unidade de tempo, próxima ocorrência, início e encerramento opcional.

A regra de recorrência deve ser separada das ocorrências executadas.

## Relações resumidas

- Residência contém locais.
- Local contém sublocais, recipientes e pode conter objetos.
- Objeto possui localização atual e pode conter outros objetos.
- Equipamento complementa o cadastro de um objeto.
- Tarefa relaciona-se a locais, objetos e equipamentos.
- Tarefa relaciona-se a outras tarefas por dependências.
- Tarefa possui custos, arquivos e registros de execução.
- Recorrência gera ocorrências de tarefa.

## Decisões pendentes

- Equipamento como subtipo de objeto ou entidade vinculada.
- Histórico de movimentação de objetos.
- Possibilidade de múltiplas localizações simultâneas.
- Representação de materiais e serviços previstos.
- Versionamento de estimativas de custo.
- Modelagem de tarefas recorrentes.