# Visão do sistema

## Finalidade

O Sukkiri Home é uma aplicação web doméstica para organizar a manutenção da residência e manter um inventário pesquisável de ambientes, objetos e equipamentos.

O sistema conecta o planejamento do trabalho à realidade física da casa: uma tarefa pode apontar para o cômodo, objeto ou equipamento envolvido, mostrar fotografias e documentos, registrar custos e depender de outras tarefas.

## Problema

A manutenção de uma residência grande envolve muitas atividades dispersas. Algumas dependem de outras, possuem custos e níveis de esforço diferentes e precisam ser priorizadas. Paralelamente, objetos e materiais podem ser difíceis de localizar sem uma estrutura de inventário.

## Objetivos do produto

1. Centralizar tarefas de manutenção, reparo, melhoria e organização.
2. Tornar explícitas as dependências e os bloqueios entre tarefas.
3. Permitir classificar e planejar tarefas com critérios consistentes.
4. Registrar estimativas financeiras sem confundi-las com classificações simbólicas.
5. Organizar objetos por localização física hierárquica.
6. Usar fotografias e documentos como apoio ao inventário e à manutenção.
7. Preservar histórico de execução, custos e movimentações.

## Escopo funcional

### Incluído

- Cadastro da residência e de locais hierárquicos.
- Inventário de objetos, recipientes e equipamentos.
- Cadastro, classificação e acompanhamento de tarefas.
- Dependências entre tarefas.
- Relação de tarefas com locais e itens do inventário.
- Fotografias e documentos associados.
- Estimativas, cotações e custos efetivos.
- Histórico de execução e movimentação.
- Tarefas recorrentes de manutenção preventiva.

### Não incluído na primeira versão

- Contabilidade ou gestão financeira completa.
- Compras e pagamentos automatizados.
- Contratação de prestadores.
- Controle de estoque avançado.
- Reconhecimento visual obrigatório para cadastrar objetos.
- Integração obrigatória com serviços externos.
- Aplicativo móvel nativo.

## Atores

| Ator | Descrição |
|---|---|
| Usuário doméstico | Pessoa que cadastra e consulta tarefas, ambientes, objetos e custos |
| Serviço de armazenamento | Componente técnico que persiste fotografias e documentos |
| Serviço de IA/pesquisa visual | Integração futura e opcional para apoiar identificação e pesquisa |

O usuário doméstico é um ator conceitual. A quantidade de usuários e o modelo de permissões ainda não foram definidos.

## Premissas

- A aplicação será acessada por navegador na rede doméstica.
- A implantação será feita em servidor próprio com Docker Compose.
- Python é a linguagem pretendida.
- NiceGUI é o candidato principal para a interface, ainda sujeito a validação.
- Será utilizado armazenamento relacional, mas o produto de banco de dados ainda não foi escolhido.
- Fotografias e documentos terão armazenamento persistente separado dos registros relacionais.

## Restrições de domínio

Os campos dificuldade, custo simbólico, prioridade e duração são inteiros de 0 a 5, sem casas decimais. Duração é uma escala relativa e não representa horas. Custo simbólico não representa moeda.

## Critérios de sucesso

- Encontrar um objeto por nome ou localização.
- Entender quais tarefas estão bloqueadas e por quê.
- Identificar tarefas que podem ser executadas agora.
- Relacionar uma intervenção ao objeto ou ambiente afetado.
- Consultar o histórico e os custos de uma intervenção.
- Reiniciar ou atualizar os serviços sem perder os dados persistidos.

## Estado das definições

Este documento descreve o sistema pretendido. Não afirma que funcionalidades, serviços ou tecnologias estejam implementados. Decisões em aberto permanecem identificadas nos documentos de arquitetura e modelagem.