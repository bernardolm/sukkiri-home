# ADR 0001 — Estado das decisões de arquitetura

- **Status:** Aceito como registro do estado atual
- **Data:** 2026-12-25
- **Escopo:** documentação do Sukkiri Home

## Contexto

O projeto está na fase de definição. É necessário documentar a arquitetura pretendida sem confundir hipóteses, candidatos e decisões confirmadas.

## Decisões registradas

1. A aplicação será desenvolvida em Python.
2. A implantação pretendida é em servidor doméstico com Docker Compose.
3. A interface será web.
4. NiceGUI é o candidato principal para a interface, ainda sujeito a protótipo e validação.
5. Um banco relacional é a direção de persistência, mas o produto não foi escolhido.
6. Fotografias e documentos terão armazenamento persistente.
7. Manutenção e inventário serão módulos integrados.
8. Dificuldade, custo simbólico, prioridade e duração serão inteiros de 0 a 5, sem decimais.
9. Custo simbólico não representa moeda; duração é classificação relativa.
10. Dependências de tarefas e hierarquias de locais/recipientes não poderão conter ciclos.

## Consequências

- Diagramas representam arquitetura lógica proposta.
- O modelo ER é preliminar e não equivale a migrações existentes.
- A API documentada é uma proposta, não um contrato implementado.
- Serviços externos, IA, autenticação e exposição externa permanecem decisões em aberto.

## Alternativas não decididas

- Produto de banco de dados.
- ORM e bibliotecas de persistência.
- Estratégia de autenticação.
- Proxy reverso e acesso externo.
- Integração com Immich.
- API HTTP pública.
- Estratégia definitiva de armazenamento e backup.

## Critério para revisão

Atualizar este ADR quando uma decisão técnica for validada por protótipo ou quando a implementação confirmar uma escolha. Decisões relevantes futuras deverão receber ADR próprio.