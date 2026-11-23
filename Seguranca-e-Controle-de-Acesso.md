# Segurança e Controle de Acesso — Inventário de Espaços Confinados NR-33

> **Documento acadêmico e técnico.** Base: RFC assinado, versão 1.0, de 23/03/2026, principalmente RNF04, RNF05, seção 4.8 (controle de acesso por perfil) e seção 6 (Privacidade e LGPD). A implementação foi confrontada com os arquivos do repositório no commit [`df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5), usado na documentação das demais páginas da Wiki, e com evidências técnicas disponíveis até **23/11/2026**.
>
> **Critério de leitura:** o RFC descreve o comportamento pretendido, o código evidencia controles implementados, e os testes comprovam somente os cenários efetivamente executados. A existência de mecanismos de proteção não demonstra ausência de vulnerabilidades nem conformidade integral com a LGPD.

## 1. Objetivo e escopo

A segurança da aplicação busca restringir o acesso aos inventários de espaços confinados a usuários autorizados, preservar a separação entre organizações, proteger credenciais e dados técnicos e manter rastreabilidade de alterações sensíveis. Os dados incluem identificação de usuários, campanhas, locais, respostas do checklist NR-33, fotografias, coordenadas GPS, informações técnicas e documentos PDF.

Esta página detalha **autenticação, sessões, autorização RBAC, perfis, convites, recuperação de acesso, isolamento multi-tenant, proteção de arquivos, auditoria e limites conhecidos**. A estrutura relacional é apresentada em [Banco de Dados e Multi-Tenant](Banco-de-Dados-e-Multi-Tenant); a arquitetura geral, em [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias); e a interface móvel, em [PWA e Funcionamento Offline](PWA-e-Funcionamento-Offline).

## 2. Requisitos do RFC e sua evolução

| Referência | Objetivo previsto | Situação no código consultado |
| --- | --- | --- |
| **RNF04 — Autenticação** | Proteger o acesso por login e senha | Login com validação de senha por bcrypt, emissão e verificação de JWT e revalidação da identidade no banco |
| **RNF05 — Segurança dos dados** | Preservar confidencialidade e integridade | Autorização por capacidade e contexto, isolamento de ambiente, SQL parametrizado e proteção específica de arquivos; avaliação de segurança integral não comprovada |
| **Seção 4.8 — RBAC** | Perfis de Administrador e Engenheiro de Segurança | Evoluiu para **sete perfis** declarados em matriz compartilhada |
| **Seção 4.8 — Restrições** | Evitar acesso e alteração de registros de outros responsáveis | Serviços e repositórios multi-tenant aplicam condições de ambiente e responsabilidade nos fluxos revisados |
| **Seção 6 — LGPD** | Minimização, controle de acesso e tratamento de dados pessoais | Medidas técnicas presentes; processos organizacionais e atendimento integral de direitos não foram comprovados nesta revisão |
| **Evolução posterior ao RFC** | Separar organizações no mesmo sistema | Modelo `ambiente`, identificação do tenant e verificação contextual nas operações |

A mudança mais significativa em relação ao documento original é que o controle passou de **dois perfis previstos** para sete perfis com uma matriz de **capacidades por função**, além da restrição por ambiente.

## 3. Arquitetura do controle de acesso

O controle de acesso não depende apenas de menus ocultos no frontend. O backend verifica a identidade enviada no token, a situação atual da conta e do ambiente e a autorização necessária à operação. O repositório deve restringir a leitura e a escrita ao ambiente e, quando aplicável, à responsabilidade pela campanha.

```mermaid
flowchart TD
    U["Usuário no navegador"] -->|"E-mail e senha"| L["POST /api/auth/login"]
    L --> P["Proteção de tentativas e verificação bcrypt"]
    P -->|"Credenciais aceitas"| J["Emissão de JWT"]
    J --> F["Frontend: sessão autenticada"]
    F -->|"Authorization: Bearer"| R["API REST /api"]
    R --> A["Verificação do JWT"]
    A --> B["Revalidação do usuário e ambiente no PostgreSQL"]
    B --> C["Verificação de capacidade RBAC"]
    C --> D["Filtro de ambiente e responsabilidade no SQL"]
    D --> E["Operação permitida"]
    A -->|"Falha"| N["HTTP 401"]
    B -->|"Sessão inválida"| N
    C -->|"Sem capacidade"| X["HTTP 403"]
    D -->|"Registro fora do escopo"| Z["Operação não autorizada / recurso não encontrado"]
```

**Interpretação:** o fluxo corresponde às responsabilidades efetivas do código; não implica que toda rota tenha exatamente a mesma cadeia interna. A proteção deve ser conferida por endpoint, especialmente nos fluxos que ainda usam compatibilidade legada.

## 4. Autenticação e gerenciamento de sessões

### 4.1 Login e senha

A rota `POST /api/auth/login` recebe e-mail e senha. O serviço de autenticação normaliza o identificador, consulta a conta associada ao ambiente e compara a senha recebida com o **hash bcrypt** armazenado; não precisa recuperar a senha em texto original. A verificação também considera se usuário e ambiente estão ativos e se o perfil é válido.

Senhas novas nos fluxos consultados exigem **ao menos oito caracteres**, e a geração do hash utiliza bcrypt com fator de custo **12**. Isso é um requisito mínimo implementado, não uma alegação de que políticas avançadas de senhas já estejam completas.

### 4.2 Token JWT

Após autenticação bem-sucedida, o backend emite um JWT, com as seguintes propriedades identificadas no código:

- Assinatura e verificação com algoritmo **HS256**, usando segredo configurado fora do código.
- Validação do `issuer` e `audience` esperados.
- Prazo padrão de expiração de **8 horas**, configurável por ambiente.
- Identificador do usuário no `sub`, perfil e versão da sessão (`sv`).
- Revalidação da identidade atual no PostgreSQL nas rotas que utilizam `autenticarMultiTenant`, incluindo ambiente e versão da sessão.

O `frontend/src/services/sessao.js` utiliza **`localStorage`** para token e dados resumidos da sessão no modo normal; o modo de demonstração usa `sessionStorage`. Este armazenamento não deve ser confundido com um armazenamento seguro de inventários offline. Como tokens acessíveis ao JavaScript podem ser expostos em caso de XSS, isso requer atenção contínua a entradas, dependências e políticas de conteúdo.

### 4.3 Respostas e expiração

O backend diferencia autenticação ausente ou inválida (**HTTP 401**) de falta de autorização (**HTTP 403**). No frontend, uma resposta 401 de uma sessão válida para aquela requisição pode desencadear limpeza da sessão. A API evita devolver detalhes internos em respostas de erro 5xx.

## 5. Controle de acesso baseado em perfis (RBAC)

O arquivo [`shared/permissoes.json`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/shared/permissoes.json) é a referência compartilhada para **sete perfis** e suas capacidades. Os nomes dos perfis são:

| Perfil | Responsabilidade predominante |
| --- | --- |
| **Administrador** | Administração do ambiente, usuários, convites, permissões de perfil e configurações |
| **Engenheiro de Segurança** | Gestão de campanhas, inventários técnicos, evidências e relatórios autorizados |
| **Técnico de Segurança** | Campanhas, locais, checklist e evidências; com restrições na geração de relatórios e exclusões |
| **Coordenador** | Coordenação de inventários e gestão de relatórios autorizados |
| **Supervisor** | Consulta de registros e acompanhamento, com exportações autorizadas |
| **Auditor** | Consulta de evidências, relatórios, histórico e exportação permitida |
| **Visualizador** | Consulta de informações autorizadas, sem edição e sem exportação |

A tabela a seguir sintetiza **algumas capacidades da matriz**, antes de considerar restrições de ambiente, situação da conta e vínculo com a campanha. Ela não substitui a matriz completa:

| Capacidade | Administrador | Engenheiro | Técnico | Coordenador | Supervisor | Auditor | Visualizador |
| --- | :---: | :---: | :---: | :---: | :---: | :---: | :---: |
| Consultar campanhas e locais | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ |
| Criar e editar campanhas | ✓ | ✓ | ✓ | ✓ | — | — | — |
| Criar e editar checklist | ✓ | ✓ | ✓ | ✓ | — | — | — |
| Criar ou gerar relatório | ✓ | ✓ | — | ✓ | — | — | — |
| Exportar locais | ✓ | ✓ | ✓ | ✓ | ✓ | ✓ | — |
| Excluir evidências | ✓ | ✓ | — | ✓ | — | — | — |
| Gerenciar usuários e convites | ✓ | — | — | — | — | — | — |

**Administrador fundador:** a função de autorização do código condiciona capacidades exclusivamente administrativas ao marcador `eh_fundador`. Assim, a designação de administrador tem regras adicionais além do nome do perfil.

### 5.1 Permissões por usuário: limite efetivo

A interface disponibiliza uma ação de **alteração de permissões**, mas o endpoint `PATCH /api/usuarios/:id/permissoes` aceita **somente `perfil_acesso`**. A operação altera o **perfil atribuído ao usuário** dentro da lista permitida, revalida o ambiente, protege o perfil fundador e registra a mudança na auditoria.

**Não há evidência neste endpoint de um mecanismo de exceções por ação para cada usuário** (por exemplo, conceder apenas `relatorios.gerar` a uma pessoa sem alterar seu perfil). Portanto, a página não classifica permissões individuais por capacidade como prontas; o que existe e está demonstrado é **RBAC por perfil, com atribuição de perfil por usuário e restrições contextuais**.

Há inclusive métodos legados no serviço de usuários com mensagens de validação anteriores; a referência para descrever os sete perfis atuais deve ser a **matriz compartilhada** e o fluxo protegido de alteração de perfil, não aquelas mensagens legadas.

## 6. Ambientes multi-tenant e isolamento de dados

Cada organização é representada por um **ambiente** identificado por UUID. O cadastro inicial cria o ambiente e seu administrador inicial; convites vinculam novos usuários ao ambiente autorizado. As tabelas de usuário e de domínio associam informações ao ambiente diretamente ou por meio de suas entidades-pai.

O isolamento é aplicado em camadas complementares:

1. **Identidade autenticada:** o middleware obtém `id_ambiente` do usuário conferido no banco, e não de um valor arbitrário enviado no corpo da requisição.
2. **Capacidade e responsabilidade:** a permissão de consultar ou modificar cada recurso depende do perfil e, nos fluxos correspondentes, da responsabilidade pela campanha.
3. **Consultas SQL condicionadas:** services/repositories utilizam filtros pelo ambiente e pela identidade; atualizações críticas reaplicam a autorização na própria operação de escrita.
4. **Integridade de vínculos:** migrations multi-tenant preveem chaves compostas, índices e triggers para impedir associações incompatíveis entre usuários, campanhas, locais e registros técnicos.

```mermaid
flowchart LR
    UA["Usuário do ambiente A"] --> MA["Autenticação e escopo A"]
    UB["Usuário do ambiente B"] --> MB["Autenticação e escopo B"]
    MA --> RA["Recursos autorizados do ambiente A"]
    MB --> RB["Recursos autorizados do ambiente B"]
    RA --> DB[("PostgreSQL compartilhado")]
    RB --> DB
    MA -. "Consulta de B recusada" .-> RB
    MB -. "Consulta de A recusada" .-> RA
```

**Limite de evidência:** trata-se de isolamento lógico no mesmo banco, com autorização e vínculos por tenant. A presença de filtros e triggers no repositório **não é prova autônoma de aplicação de todas as migrations em produção**, nem comprova Row-Level Security (RLS) do PostgreSQL. RLS não foi usado como justificativa nesta documentação.

## 7. Cadastro de ambientes, convites e gestão de usuários

O sistema oferece cadastro inicial por autoatendimento e convite de integrantes. A emissão de convites exige autorização administrativa, identifica o ambiente e seleciona um dos perfis convidáveis — a matriz exclui o perfil `ADMINISTRADOR` desse conjunto.

O serviço gera token criptograficamente aleatório e armazena o **SHA-256 do token**, com prazo previsto de **48 horas**. O aceite verifica estado, prazo, ambiente e e-mail; conta e convite são tratados com validações transacionais para evitar duplicidades e aceites inconsistentes.

O módulo de usuários disponibiliza consultas no ambiente, edição e alteração do estado de atividade. **Desativação de conta** não deve ser interpretada como remoção dos registros técnicos e evidências associados. O cadastro direto legado de usuário possui restrições distintas e não substitui o fluxo de autoatendimento/convites para novos integrantes.

## 8. Proteção contra tentativas de login indevidas

Foi implementado um mecanismo de proteção de login com controle por **identificador e endereço IP**. O serviço utiliza **HMAC-SHA-256** para produzir chaves de controle sem persistir o e-mail ou IP em texto aberto nas chaves de limitação. O banco mantém estado de tentativas e períodos de restrição.

Essa proteção reduz a exposição a tentativas automatizadas, mas não substitui monitoramento de abusos, revisão de credenciais ou controles complementares. A documentação não atribui ao mecanismo números de limites operacionais que não tenham sido validados como configuração efetiva do ambiente publicado.

Referências: [`loginProtecaoService.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/services/loginProtecaoService.js) e [migration 023](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/023_controle_tentativas_login.sql).

## 9. Recuperação de senha e revogação de sessões

As rotas `POST /api/auth/recuperacao-senha` e `POST /api/auth/redefinir-senha` compõem o fluxo de recuperação. O projeto utiliza token de redefinição, persistência apenas do seu **hash SHA-256**, verificação de validade/consumo, restrição de solicitações por HMAC e controle de versão de sessão.

A migration 024 contém prazo de **30 minutos** para o token. Ao concluir a redefinição, o serviço atualiza a credencial e invalida sessões anteriores por mudança da versão de sessão. A resposta à solicitação evita revelar diretamente se o e-mail corresponde a uma conta.

**Evidência registrada:** o fluxo de recuperação **v1** foi validado em ambiente local com Mailpit e conta de teste em 14/11/2026. Esse ensaio não comprova, por si só, operação do serviço de e-mail externo ou Amazon SES no ambiente AWS. A versão **v2** permaneceu desativada no marco de validação informado.

## 10. Segurança da API, dos uploads e dos PDFs

### 10.1 API REST

A API utiliza CORS com origens declaradas para a aplicação e ambientes de desenvolvimento; autenticadores e autorizadores nas rotas; validação de parâmetros; tratamento centralizado de falhas; e consultas SQL parametrizadas nos módulos revisados. **CORS não substitui autenticação nem impede acesso direto à API por clientes não navegadores.**

A infraestrutura publicada utiliza HTTPS por meio do Nginx no domínio do projeto; a configuração da API aceita o frontend publicado. A existência de HTTPS no acesso público não demonstra automaticamente criptografia de todos os enlaces internos ou de todos os dados armazenados.

### 10.2 Fotografias e documentos

O upload de evidências usa Multer e aceita **JPG, PNG e PDF**, com limite de **10 MiB por arquivo** e controle adicional de tamanho e simultaneidade de requisições. Nos fluxos de arquivos revisados, a persistência e leitura conferem o vínculo com ambiente/local, rejeitam caminhos inseguros e validam a integridade de documentos conforme os metadados registrados.

O serviço de PDFs utiliza arquivos identificados por geração e **hash SHA-256**, leitura e download autorizados e histórico técnico. Esses controles de autorização, integridade e rastreabilidade são independentes da qualidade funcional do conteúdo gerado.

**Ressalva dos testes:** em laboratório, 60/60 medições de geração e disponibilidade de PDFs ficaram abaixo de 5 segundos, mas os documentos avaliados apresentaram status **“RASCUNHO”** e ausência de data de emissão. A segurança do acesso ao arquivo e o desempenho não significam que o relatório tenha sido funcionalmente aprovado.

## 11. Auditoria e rastreabilidade

A aplicação dispõe de mecanismos para registrar alterações de perfis e manter histórico de entidades. A migration 022 inclui a tabela `auditoria_perfil_usuario` e triggers destinados a registrar alterações de perfil, enquanto módulos específicos mantêm versionamento e histórico de gerações de PDF.

A consulta de auditoria é restrita ao ambiente autenticado e às capacidades permitidas. Os registros de atividade devem ser interpretados conforme o **escopo da operação auditada**, não como um sistema de trilha imutável universal de toda ação possível.

Referências: [migration 022](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/022_perfis_fundador_auditoria.sql), [`usuarioPermissoesRepository.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/repositories/usuarioPermissoesRepository.js) e [migration 028](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/028_geracoes_pdf_idioma.sql).

## 12. Privacidade, LGPD e limites da conformidade

O RFC identifica nome, e-mail, perfil, dados profissionais de responsáveis técnicos, localização GPS, fotografias e registros operacionais como informações tratadas pela plataforma. O sistema emprega controle de acesso, hash de senhas, isolamento lógico de ambientes e proteção contextual de arquivos.

Para demonstrar **conformidade integral com a LGPD**, entretanto, ainda seriam necessárias evidências sobre base legal e finalidade do tratamento, papéis de controlador/operador, avisos de privacidade, retenção e descarte, atendimento a solicitações dos titulares, gestão de incidentes, cópias de segurança e processos operacionais da organização responsável.

O RFC prevê solicitação de remoção de dados por meio do administrador ou de canais disponíveis. A presente revisão **não comprova um fluxo completo e automatizado de atendimento dessas solicitações**. A existência de exclusões técnicas de registros não equivale à implementação integral dos direitos do titular.

## 13. Controles verificados e pontos ainda não comprovados

| Controle ou requisito | Situação documentável |
| --- | --- |
| Autenticação por e-mail/senha, bcrypt e JWT | **Implementado no código** |
| Revalidação de usuário e ambiente nas rotas multi-tenant | **Implementado nos fluxos revisados** |
| Sete perfis e matriz RBAC de capacidades | **Implementado** |
| Alteração de perfil por usuário e auditoria | **Implementado** |
| Exceções personalizadas por capacidade para cada usuário | **Não demonstrado pelo endpoint atual** |
| Proteção de tentativas de login com HMAC | **Implementada** |
| Recuperação de senha v1 | **Validada localmente com Mailpit; serviço externo não validado por essa evidência** |
| Isolamento lógico de ambientes no SQL | **Implementado nos módulos revistos; instalação de esquema por ambiente deve ser conferida** |
| Uploads e downloads autorizados | **Controles presentes no código** |
| MFA (autenticação multifator) | **Não identificada como funcionalidade implementada** |
| Segurança completa da aplicação ou certificação LGPD | **Não comprovada** |
| Permissões do servidor, backup e restauração na AWS | **Dependem de evidências operacionais específicas** |

## 14. Rastreabilidade, código e referências

| Item | Evidência técnica principal |
| --- | --- |
| RNF04 — Autenticação | `backend/src/services/authService.js`; `backend/src/middlewares/autenticacaoMiddleware.js` |
| RNF05 — Segurança dos dados | `backend/src/utils/permissoes.js`; serviços e repositories multi-tenant |
| RBAC e perfis | `shared/permissoes.json`; `backend/src/routes/usuarioRoutes.js` |
| Mudanças de perfil | `backend/src/repositories/usuarioPermissoesRepository.js`; migration `022` |
| Proteção de login | `backend/src/services/loginProtecaoService.js`; migration `023` |
| Recuperação de senha | `backend/src/services/recuperacaoSenhaService.js`; migration `024` |
| Convites | `backend/src/services/conviteService.js`; migration `020` |
| Arquivos de evidência | `backend/src/middlewares/uploadEvidenciaMiddleware.js` |
| Geração e download de PDF | `backend/src/services/relatorioMultiTenantService.js`; migration `028` |
| Privacidade e LGPD | Seção 6 do RFC assinado e controles técnicos relacionados |

Fontes para consulta:

- [RFC e Requisitos — Wiki](RFC-e-Requisitos)
- [Arquitetura e Tecnologias — Wiki](Arquitetura-e-Tecnologias)
- [Banco de Dados e Multi-Tenant — Wiki](Banco-de-Dados-e-Multi-Tenant)
- [PWA e Funcionamento Offline — Wiki](PWA-e-Funcionamento-Offline)
- [Matriz completa de permissões](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/shared/permissoes.json)
- [Autenticação e sessão no backend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/middlewares/autenticacaoMiddleware.js)
- [Autorização por capacidade](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/utils/permissoes.js)
- [Rotas de usuários e auditoria](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/routes/usuarioRoutes.js)
- [Migrations do banco de dados](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/database)
- [Página CI/CD e Implantação AWS](CI-CD-e-Implantacao-AWS)

---

### Navegação

[← PWA e Funcionamento Offline](PWA-e-Funcionamento-Offline) | [Testes TDD e Qualidade →](Testes-TDD-e-Qualidade)

*Inventário de Espaços Confinados NR-33 — Engenharia de Software — Católica SC.*
