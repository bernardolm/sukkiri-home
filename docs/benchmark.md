# Benchmark de referências

## Objetivo e limites

Identificar funcionalidades e padrões de produtos existentes que possam orientar o Sukkiri Home. A intenção é extrair conceitos úteis, não reproduzir ferramentas inteiras.

Esta é uma análise funcional e arquitetural preliminar. Não representa auditoria de código, licenças, segurança, desempenho, APIs ou testes práticos de instalação. Recursos e condições devem ser verificados novamente antes de qualquer adoção ou integração.

## Referências

### Attic — inventário residencial

Referência para objetos organizados por locais hierárquicos, fotografias, atributos personalizados, etiquetas, conteúdo de recipientes, histórico, garantias, documentos, pesquisa e API.

**Contribuição:** inventário, localização detalhada, documentação e histórico.

### Kept — inventário espacial

Referência para organização por espaços, mapa 3D, fotografias, QR Codes, identificação assistida por IA, pesquisa semântica e documentos.

**Contribuição:** navegação espacial e identificação visual. Mapa 3D não é requisito inicial.

### Homebox — inventário doméstico

Referência para cadastro de objetos e locais, fotografias, modelos, etiquetas, QR Codes, número de série, documentos, garantias, compras, manutenção, pesquisa, importação/exportação e API.

**Contribuição:** inventário prático e dados de equipamentos.

### Grocy — gestão doméstica

Referência para tarefas pontuais e recorrentes, histórico de execução, equipamentos, calendário e API.

**Contribuição:** manutenção preventiva e recorrência.

### Vikunja — gerenciamento de tarefas

Referência para tarefas, subtarefas, dependências, relações de bloqueio, Kanban, Gantt, recorrência, filtros e anexos.

**Contribuição:** modelo de dependências, tarefas bloqueadas/liberadas e planejamento. É a referência central para esse eixo.

### OpenProject — gestão de projetos

Referência para pacotes de trabalho, predecessoras/sucessoras, Gantt, agendamento, campos personalizados, orçamentos e despesas.

**Contribuição:** conceitos de cronograma e dependências. A complexidade da ferramenta parece superior à necessária para uso doméstico.

### HomeZada — gestão integrada da residência

Referência para perfil da casa, inventário, manutenção preventiva, projetos, finanças, histórico, estimativas, documentos e recursos de IA.

**Contribuição:** visão integrada entre manutenção, inventário e custos.

### Immich — gestão de fotografias

Referência para organização de imagens, pesquisa semântica, OCR e metadados.

**Contribuição:** possível serviço complementar para pesquisa visual. Não substitui o inventário estruturado.

### NiceGUI — interface Python

Framework para interface web em Python, com componentes, formulários, tabelas, diálogos, uploads, árvores, gráficos, temas e integração com FastAPI.

**Contribuição:** principal candidato para a interface e para a organização de componentes reutilizáveis.

## Comparativo

| Referência | Principal contribuição |
|---|---|
| Attic | Inventário, localização, documentos e histórico |
| Kept | Organização espacial e identificação visual |
| Homebox | Inventário e dados de equipamentos |
| Grocy | Rotinas e manutenção preventiva |
| Vikunja | Dependências e planejamento |
| OpenProject | Cronogramas e relações entre atividades |
| HomeZada | Integração de manutenção, inventário e custos |
| Immich | Gestão e pesquisa de fotografias |
| NiceGUI | Interface web em Python |

## Diretrizes extraídas

1. Usar hierarquia de locais, não apenas etiquetas.
2. Associar fotografias a objetos, locais e tarefas.
3. Representar dependências explicitamente.
4. Destacar bloqueios e tarefas liberadas.
5. Reunir identificação, localização, documentos e histórico de equipamentos.
6. Admitir recorrência e histórico na manutenção preventiva.
7. Separar custos financeiros das classificações simbólicas.
8. Manter interface simples e consistente.
9. Tratar IA e pesquisa visual como evoluções, não como pré-requisitos.

## Integração desejada

Uma tarefa poderá relacionar-se a ambientes, locais, objetos, equipamentos, fotografias, documentos, materiais, serviços, estimativas financeiras e tarefas predecessoras/sucessoras.

Essa integração é o principal diferencial pretendido para o Sukkiri Home.

## Validações pendentes

Antes de adotar ou integrar qualquer referência, verificar estado de manutenção, licença, recursos da versão instalada, API, autenticação, requisitos de implantação, consumo de recursos, importação/exportação, segurança e armazenamento.

Nenhuma integração externa está definida nesta etapa.