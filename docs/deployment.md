# Implantação e operação

## 1. Objetivo

Definir os requisitos operacionais para executar o Sukkiri Home em servidor doméstico usando Docker Compose.

Este documento descreve o desenho pretendido. Ainda não existe configuração Docker implementada neste repositório.

## 2. Topologia prevista

```mermaid
flowchart TB
    Device[Computador ou celular]
    Network[Rede doméstica]
    subgraph Server[Servidor doméstico]
        Proxy[Proxy reverso opcional]
        App[Aplicação Python]
        DB[(Banco relacional)]
        AppData[(Volume de arquivos)]
        DBData[(Volume do banco)]
    end
    Backup[(Destino de backup)]

    Device --> Network --> Proxy
    Network --> App
    Proxy --> App
    App --> DB
    App --> AppData
    DB --> DBData
    AppData -. backup .-> Backup
    DBData -. backup .-> Backup
```

## 3. Serviços previstos

| Serviço | Responsabilidade | Situação |
|---|---|---|
| Aplicação | Interface e regras de negócio | Previsto |
| Banco de dados | Persistência relacional | Previsto; produto não escolhido |
| Proxy reverso | TLS e encaminhamento | Opcional, não decidido |
| Armazenamento | Fotografias e documentos | Volume persistente previsto |
| Backup | Cópias recuperáveis | Obrigatório; ferramenta pendente |

## 4. Persistência

- Dados relacionais devem ficar em volume persistente.
- Fotografias e documentos devem ficar em volume persistente separado.
- Não depender do sistema de arquivos efêmero do contêiner.
- Atualizações da aplicação não podem apagar volumes.
- Caminhos e permissões de arquivos devem ser documentados.

## 5. Backup e restauração

A solução deverá prever:

- Backup consistente do banco.
- Backup dos arquivos.
- Retenção de cópias anteriores.
- Cópia em destino diferente do volume principal.
- Testes periódicos de restauração.
- Procedimento documentado de recuperação.

Backup só será considerado válido após teste de restauração.

## 6. Configuração

Segredos não devem ser versionados. Configurações específicas do ambiente devem ser fornecidas por variáveis de ambiente ou arquivos locais não rastreados.

## 7. Rede e acesso

A aplicação será acessível na rede doméstica. Exposição externa, domínio público, VPN e proxy reverso são decisões pendentes. Não expor o serviço diretamente à internet sem definir autenticação, TLS, atualização e política de acesso.

## 8. Observabilidade

A primeira versão deverá fornecer logs úteis para:

- Inicialização e encerramento.
- Falhas de persistência.
- Erros de validação inesperados.
- Falhas no upload ou leitura de arquivos.
- Execução de rotinas de recorrência e backup.

Logs não devem incluir senhas, tokens ou conteúdo privado desnecessário.

## 9. Atualização

O processo de atualização deverá prever backup, atualização de imagem/código, migrações de banco quando aplicável, verificação de saúde e procedimento de retorno em caso de falha.