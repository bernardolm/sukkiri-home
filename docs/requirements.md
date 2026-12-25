# Requisitos e regras de negócio

## Contexto

A residência possui muitos ambientes, objetos e necessidades de manutenção. As atividades variam em esforço, custo, duração e prioridade. Algumas só podem começar depois de outras.

Além do planejamento de manutenção, é necessário localizar objetos com facilidade. O sistema combinará gerenciamento de tarefas e inventário residencial visual.

## 1. Tarefas

O sistema deverá permitir:

- Criar, consultar, editar, arquivar e concluir tarefas.
- Registrar título, descrição, tipo e situação.
- Classificar dificuldade, custo simbólico, prioridade e duração.
- Associar tarefas a ambientes, locais, objetos e equipamentos.
- Anexar fotografias, documentos, links e observações.
- Registrar materiais, serviços e recursos necessários.
- Registrar datas planejadas, datas reais e histórico de execução.
- Consultar tarefas por situação, prioridade, ambiente e outros critérios.
- Registrar tarefas recorrentes ou preventivas.

Tipos iniciais sugeridos: manutenção preventiva, reparo, melhoria, organização, compra e inspeção.

## 2. Escalas de classificação

Os quatro campos são inteiros de 0 a 5:

| Campo | Tipo | Intervalo |
|---|---|---:|
| Dificuldade | Inteiro | 0–5 |
| Custo simbólico | Inteiro | 0–5 |
| Prioridade | Inteiro | 0–5 |
| Duração | Inteiro | 0–5 |

Regras obrigatórias:

- Não aceitar números decimais.
- Não aceitar valores fora do intervalo.
- O significado de cada nível deverá ser padronizado e apresentado na interface.
- O valor 0 é permitido; seu significado deverá ser definido para cada escala.
- Duração é classificação relativa, não quantidade de horas ou dias.

A definição exata dos níveis será validada antes da implementação dos formulários.

## 3. Dependências

O sistema deverá permitir relacionar tarefas, por exemplo:

- B depende da conclusão de A.
- A bloqueia B.
- Duas tarefas estão relacionadas, mas sem bloqueio obrigatório.

Deverá mostrar tarefas bloqueadas, liberadas e bloqueadoras. Deve impedir autorrelacionamentos, referências inválidas e ciclos. Concluir uma tarefa atualiza o estado de bloqueio das sucessoras, mas não as conclui automaticamente.

## 4. Custos financeiros

Custo simbólico é uma classificação relativa e não representa dinheiro.

Estimativas financeiras em reais poderão incluir:

- Materiais e peças.
- Mão de obra ou serviço.
- Frete, deslocamento e adicionais.
- Valor mínimo e máximo.
- Premissas utilizadas.
- Fonte ou referência do preço.
- Data da estimativa.
- Situação: estimativa, cotação, contratado ou efetivamente pago.

Valores produzidos por pesquisa ou IA devem ser identificados como estimativas, nunca como orçamento confirmado.

## 5. Inventário

Permitir cadastrar residência, áreas externas, ambientes, locais, armários, gavetas, prateleiras, caixas, objetos e equipamentos.

A localização será hierárquica. Exemplo: residência > cozinha > armário superior > prateleira 2.

Um objeto poderá estar dentro de um recipiente ou associado diretamente a um local. Alterações de localização não devem apagar o histórico relevante.

## 6. Fotografias e documentos

Permitir várias fotografias por objeto, ambiente, local ou tarefa, com fotografia principal, legenda e observações. Também permitir documentos como notas fiscais, manuais e garantias.

Fotografias ajudam na identificação visual, mas não substituem o cadastro estruturado e a localização.

## 7. Equipamentos e manutenção preventiva

Equipamentos poderão registrar fabricante, modelo, número de série, aquisição, garantia, manual e localização. Deverão relacionar-se a inspeções, manutenções e intervenções anteriores.

Tarefas preventivas deverão admitir recorrência e histórico.

## 8. Histórico

Preservar informações sobre mudanças de situação, execução, conclusão, movimentação de objetos, estimativas, valores efetivos, observações e arquivos associados.

## 9. Interface

- Interface web acessível na rede doméstica.
- Formulários objetivos e componentes reutilizáveis.
- Navegação simples entre tarefas, ambientes e objetos.
- Pesquisa e filtros.
- Visualização clara de dependências.
- Boa apresentação em computadores e dispositivos móveis.
- Design system consistente.

## 10. Operação

- Execução em Docker Compose.
- Persistência entre reinicializações e atualizações.
- Volumes persistentes para fotografias e documentos.
- Backup e restauração documentados.
- Configuração por variáveis de ambiente quando apropriado.

## Fora do escopo inicial

- Sistema financeiro ou contábil completo.
- Automação de compras ou contratação de prestadores.
- Cadastro integral da residência como pré-requisito.
- Reconhecimento visual complexo antes de existir inventário estruturado.
- Substituição de ferramentas profissionais de gestão de projetos.

## Questões pendentes

- Significado exato de cada nível das quatro escalas.
- Banco de dados e estratégia de arquivos.
- Necessidade de múltiplos usuários e permissões.
- Política de recorrência.
- Pesquisa por imagem, OCR ou busca semântica.
- Política de backup e retenção.