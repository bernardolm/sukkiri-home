# Segurança e privacidade

## 1. Objetivo

Definir controles mínimos para uma aplicação doméstica que armazena informações sobre a residência, objetos, fotografias, documentos e custos.

## 2. Princípios

- Acesso restrito por padrão.
- Não expor a aplicação à internet sem decisão explícita.
- Segredos fora do repositório.
- Persistência e backup protegidos.
- Validação de dados no servidor.
- Uploads tratados como conteúdo não confiável.
- Logs sem credenciais ou conteúdo sensível desnecessário.

## 3. Autenticação e autorização

A autenticação ainda precisa ser decidida. Mesmo em rede doméstica, deve ser avaliado se haverá uma conta única ou múltiplos usuários.

Se houver múltiplos usuários, será necessário definir papéis e permissões para consultar, criar, editar e excluir registros.

## 4. Rede

- Restringir portas à rede necessária.
- Não publicar diretamente portas internas de banco de dados.
- Considerar proxy reverso e TLS quando aplicável.
- Acesso externo deverá usar solução segura, como VPN, ou outra arquitetura revisada.
- Não presumir que rede doméstica seja uma fronteira de segurança suficiente.

## 5. Arquivos enviados

- Validar tamanho e tipos permitidos.
- Não confiar apenas na extensão do arquivo.
- Gerar nomes internos ou chaves de armazenamento seguras.
- Impedir execução de arquivos enviados.
- Controlar acesso a arquivos pelo mesmo mecanismo de autorização dos registros.
- Planejar limites de armazenamento e tratamento de arquivos órfãos.

## 6. Dados e banco

- Credenciais fora do Git.
- Privilégios mínimos para a conta da aplicação.
- Restrições de integridade no banco.
- Backups protegidos contra acesso indevido.
- Testes de restauração.
- Política de exclusão e retenção a definir.

## 7. Privacidade

Fotografias podem revelar informações sobre a residência e seus ocupantes. O sistema deverá evitar compartilhamento externo automático. Qualquer integração com IA ou serviço remoto deverá ser opcional, explícita e documentada, incluindo quais dados serão enviados.

## 8. Ameaças a considerar

| Ameaça | Controle inicial |
|---|---|
| Acesso não autorizado | Autenticação e restrição de rede |
| Exposição de credenciais | Segredos fora do repositório |
| Upload malicioso | Validação e armazenamento sem execução |
| Perda de dados | Backup e teste de restauração |
| Arquivo exposto indevidamente | Autorização no acesso ao arquivo |
| Ciclos ou referências inválidas | Validação de domínio e integridade |
| Vazamento via logs | Redação de dados sensíveis |

## 9. Decisões pendentes

- Modelo de usuários e autenticação.
- Acesso por VPN ou proxy reverso.
- Política de retenção e exclusão.
- Criptografia de backups.
- Limites de upload.
- Política de integração com IA e serviços externos.