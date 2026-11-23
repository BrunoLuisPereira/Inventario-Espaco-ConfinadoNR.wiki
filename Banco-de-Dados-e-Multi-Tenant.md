# Banco de Dados e Multi-Tenant — Inventário de Espaços Confinados NR-33

> **Base documental:** RFC do projeto (versão 1.0, 23/03/2026) e estrutura versionada do repositório no commit [`df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5), de 22/11/2026. Esta página documenta o **modelo lógico e os mecanismos implementados no código**. Não substitui inspeção do catálogo do PostgreSQL nem comprova a aplicação de cada migration no banco AWS.

## 1. Visão geral

O Inventário NR-33 utiliza **PostgreSQL**, acessado pela API **Node.js/Express** através do driver `pg` e de repositórios responsáveis pelas consultas SQL. O RFC propôs um banco relacional para armazenar e vincular campanhas, locais inspecionados, checklist NR-33, dados técnicos, evidências, usuários e relatórios. A implementação evoluiu para um **modelo multi-tenant**, que separa os dados de diferentes ambientes organizacionais dentro do mesmo sistema.

O banco de homologação preparado na AWS é `inventario_nr33_homolog`, com PostgreSQL **17**, na infraestrutura EC2 de `us-east-2`. A configuração da conexão é externa ao código, por variáveis como `DB_HOST`, `DB_PORT`, `DB_USER`, `DB_PASSWORD` e `DB_NAME`. **Não são publicados nesta Wiki nomes de usuários de banco, senhas ou credenciais de operação.**

## 2. Modelo lógico principal

O diagrama abaixo descreve as relações centrais **na evolução multi-tenant**. É uma visão **conceitual simplificada**: não enumera todas as colunas, constraints, tabelas auxiliares ou detalhes de migração.

```mermaid
erDiagram
    AMBIENTE ||--o{ USUARIO : possui
    AMBIENTE ||--o{ CAMPANHA : organiza
    AMBIENTE ||--o{ CONVITE : emite
    USUARIO ||--o{ CAMPANHA : cria
    USUARIO ||--o{ CONVITE : envia
    CAMPANHA ||--o{ LOCAL : contem
    LOCAL ||--o| CHECKLIST_NR33 : possui
    LOCAL ||--o| DADOS_TECNICOS : possui
    LOCAL ||--o{ EVIDENCIA : registra
    LOCAL ||--o| RELATORIO : consolida
    RELATORIO ||--o{ RELATORIO_PDF_GERACAO : historico
    AMBIENTE ||--o{ SINCRONIZACAO : agrupa
    AMBIENTE ||--o{ VERSAO_ENTIDADE : versiona
    AMBIENTE ||--o{ AUDITORIA_PERFIL_USUARIO : audita

    AMBIENTE {
      uuid id_ambiente PK
      string nome
    }
    USUARIO {
      bigint id_usuario PK
      uuid id_ambiente FK
      string email
      string perfil_acesso
    }
    CONVITE {
      uuid id_convite PK
      uuid id_ambiente FK
      string email
    }
    CAMPANHA {
      bigint id_campanha PK
      uuid id_ambiente FK
      bigint id_usuario FK
      string status
    }
    LOCAL {
      bigint id_local PK
      bigint id_campanha FK
      string status
    }
    CHECKLIST_NR33 {
      bigint id_checklist PK
      bigint id_local FK
      string status
    }
    DADOS_TECNICOS {
      bigint id_dados PK
      bigint id_local FK
      string status
    }
    EVIDENCIA {
      bigint id_evidencia PK
      bigint id_local FK
      string tipo
    }
    RELATORIO {
      bigint id_relatorio PK
      bigint id_local FK
      string status
    }
    RELATORIO_PDF_GERACAO {
      uuid id_geracao PK
      bigint id_relatorio
      uuid id_ambiente FK
      string idioma
      string hash_pdf
    }
    SINCRONIZACAO {
      bigint id_sincronizacao PK
      uuid id_ambiente FK
      string status
    }
    VERSAO_ENTIDADE {
      bigint id_versao PK
      uuid id_ambiente FK
      string entidade
    }
    AUDITORIA_PERFIL_USUARIO {
      bigint id_auditoria PK
      uuid id_ambiente FK
    }
```

**Notas para leitura:** a ligação de `LOCAL` com `AMBIENTE` é obtida por `LOCAL → CAMPANHA → AMBIENTE`; nem toda tabela precisa ter `id_ambiente` diretamente. A ligação lógica `RELATORIO → RELATORIO_PDF_GERACAO` não representa necessariamente uma FK física: a migration `028` preserva `id_relatorio` como referência histórica deliberadamente **sem FK**. O mesmo diagrama não garante que todas essas tabelas já existam no banco AWS.

## 3. Entidades, funções e relacionamentos

| Entidade | Identificador | Responsabilidade | Relação principal |
| --- | --- | --- | --- |
| `ambiente` | `id_ambiente` (UUID) | Delimitar uma organização/tenant | 1:N com usuários, campanhas e convites |
| `usuario` | `id_usuario` (BIGINT) | Identidade, perfil, atividade e vínculo organizacional | N:1 com ambiente |
| `convite` | `id_convite` (UUID) | Convite para ingresso no ambiente | N:1 com ambiente e usuário emissor |
| `campanha` | `id_campanha` (BIGINT) | Agrupar o levantamento e seu responsável | N:1 com ambiente/usuário; 1:N com locais |
| `local` | `id_local` (BIGINT) | Identificar cada ambiente físico inspecionado | N:1 com campanha |
| `checklist_nr33` | `id_checklist` (BIGINT) | Respostas, caracterização e avaliação NR-33 | 0..1 por local; `id_local` único |
| `dados_tecnicos` | `id_dados` (BIGINT) | Informações técnicas do espaço | 0..1 por local; `id_local` único |
| `evidencia` | `id_evidencia` (BIGINT) | Fotografias, documentos, observações e GPS | 0..N por local |
| `relatorio` | `id_relatorio` (BIGINT) | Consolidação técnica do inventário | 0..1 por local; `id_local` único |
| `relatorio_pdf_geracao` | `id_geracao` (UUID) | Registro histórico de cada PDF gerado, idioma e hash | 0..N por relatório, vínculo lógico |
| `sincronizacao` | `id_sincronizacao` (BIGINT) | Operações, estados e conflitos de sincronização | Relacionada ao ambiente e ao usuário |
| `versao_entidade` | `id_versao` (BIGINT) | Versionamento e exclusões lógicas (*tombstones*) | Identifica entidade e ambiente |
| `auditoria_perfil_usuario` | `id_auditoria` (BIGINT) | Histórico de alterações de perfil | Relacionada ao ambiente e aos usuários envolvidos |

**Cardinalidades:** o RFC prevê campanha com diversos locais e, para cada local, um checklist, um conjunto de dados técnicos e um relatório. No esquema-base, `UNIQUE(id_local)` em checklist, dados técnicos e relatório impede mais de um registro principal de cada tipo por local; não obriga que o registro exista desde o cadastro.

## 4. Organização dos dados e regras de integridade

A estrutura relacional usa **chaves primárias, chaves estrangeiras, índices, restrições de unicidade e verificações (`CHECK`)**. Exemplos observados nos scripts SQL:

- `local.id_campanha → campanha.id_campanha`: vincula o local à campanha.
- `checklist_nr33.id_local`, `dados_tecnicos.id_local`, `evidencia.id_local` e `relatorio.id_local`: vinculam registros técnicos ao local. O baseline inclui FKs com `ON DELETE CASCADE` para essas relações; isso é uma propriedade do DDL observado, **não autorização para apagar dados em produção**.
- `campanha.status`: `EM ANDAMENTO`, `CONCLUIDO` ou `CANCELADA`.
- `local.status`: `ATIVO` ou `INATIVO`.
- `checklist_nr33.status` e `dados_tecnicos.status`: `PENDENTE` ou `CONCLUIDO`.
- `relatorio.status`: `RASCUNHO` ou `GERADO`.
- `evidencia`: tipos `FOTO`, `TEXTO` e `DOCUMENTO`, além de verificações para latitude, longitude, precisão e origem das coordenadas.
- `usuario.email`: restrições de unicidade; a migration `020` adiciona índice único sobre o endereço normalizado com `LOWER(BTRIM(email))`.

Os identificadores principais históricos são **BIGINT**; as entidades organizacionais e identificadores recentes de convites, gerações PDF e operações de sincronização utilizam **UUID** conforme seus contratos específicos. Essa combinação preserva os registros legados e acrescenta identificadores apropriados aos novos fluxos.

## 5. Estratégia multi-tenant

### 5.1 Princípio de isolamento

O sistema adota **multi-tenancy lógico por ambiente**, e não um banco PostgreSQL diferente para cada empresa. Cada ambiente possui um UUID próprio. O acesso a uma campanha depende do ambiente do usuário autenticado, e o acesso aos dados de um local é determinado pela campanha à qual ele pertence.

```mermaid
flowchart LR
    UA["Usuário do ambiente A"] --> J["JWT + revalidação da identidade"]
    UB["Usuário do ambiente B"] --> J
    J --> AUT["Permissões e escopo do usuário"]
    AUT --> SQL["Consultas SQL contextualizadas"]
    SQL --> A[("Registros do ambiente A")]
    SQL --> B[("Registros do ambiente B")]
```

O desenho mostra os **controles pretendidos e presentes na cadeia de aplicação**; as permissões e filtros impedem o cruzamento entre ambientes. O usuário não escolhe o tenant enviando arbitrariamente `id_ambiente` no corpo da requisição. A identidade é revalidada no backend a partir do JWT e do PostgreSQL.

### 5.2 Controles implementados no esquema e na API

**Migração `020`:** introduz `ambiente`, `convite`, `id_ambiente` nas tabelas relevantes e restrições compostas, incluindo `(id_usuario, id_ambiente)`. Inclui triggers que validam a coerência entre o ambiente de um usuário e o ambiente derivado do local para checklist, dados técnicos, evidências e relatórios. Também protege a imutabilidade do ambiente do usuário.

**Migração `021`:** ajusta o versionamento ao tenant: unicidade `(id_ambiente, entidade, id_entidade)`, verificações de coerência e triggers de versão, com preservação de informações de exclusão.

**Backend:** o middleware `autenticarMultiTenant` valida o JWT e consulta a identidade atual do usuário. Nos fluxos multi-tenant de campanhas, locais, checklist, evidências, relatórios e sincronização, os repositórios aplicam filtros por ambiente, autorização e responsabilidade conforme a operação. Escritas críticas usam transações e bloqueios para reduzir riscos de revogação ou mudança de vínculos durante uma alteração.

**Atenção:** a presença de filtros no código e constraints no SQL não substitui a execução de testes reais de isolamento no banco de homologação. Nem implica, por si só, uso de **PostgreSQL Row-Level Security (RLS)**; o modelo documentado aqui depende de filtros de aplicação/repositório e de restrições/triggers do banco.

### 5.3 Perfis, convites e auditoria

A proposta inicial previa Administrador e Engenheiro de Segurança. A evolução multi-tenant introduziu perfis adicionais e personalização de permissões. A migration `022` descreve fundador do ambiente, origem do convite e tabela de auditoria de perfil, com validações contra mudança indevida de fundadores e perfis. O conjunto efetivo de capacidades deve ser conferido nos contratos de autorização da versão implantada.

O campo textual `campanha.responsavel` serve como descrição exibida, enquanto a autorização utiliza o vínculo técnico `campanha.id_usuario` e a identidade autenticada. **Ter o mesmo nome do responsável não concede acesso.**

## 6. Migrations: histórico e evolução

Os arquivos SQL ficam em [`backend/database/`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/database). A pasta reúne migrations históricas e scripts de preparação; os cabeçalhos de vários arquivos exigem execução manual, revisão, destino autorizado ou laboratório descartável.

| Migration | Finalidade documentada |
| --- | --- |
| `000` | Baseline observado para reconstrução controlada em laboratório; **não é o DDL original** |
| `004` a `007` | Checklist, evidências, dados técnicos e relatórios |
| `008` a `014` | Sincronização, versionamento, conflitos, IDs offline e exclusões lógicas |
| `015` | Idempotência de evidências |
| `016` | Responsáveis do relatório e padronização dos status da campanha |
| `017` | Padronização de status do local |
| `018` | Critérios de identificação do espaço confinado |
| `019` | Campos de coordenadas GPS em evidências |
| `020` | Ambientes, convites e vínculos multi-tenant |
| `021` | Versionamento isolado por ambiente |
| `022` | Fundador, perfis e auditoria de alterações |
| `023` | Proteção contra repetidas tentativas de login |
| `024` | Recuperação de senha, limites e fila de envios |
| `025` | Oito campos de caracterização do espaço no checklist |
| `026` | Atmosfera, sinalização e hipótese específica de caracterização |
| `027` | Idioma preferido do usuário (`pt-BR` ou `en`) |
| `028` | Histórico de gerações PDF com idioma e SHA-256 |

O instalador AWS possui uma **lista explícita de dez scripts**: baseline `000` e migrations `020` a `028`. O código do instalador confere nome, delimitadores transacionais e **SHA-256** dos arquivos contra valores fixados; isso é um mecanismo de integridade do pacote, **não um comprovante automático de execução no destino**. Não se deve reaplicar `004`–`019` sobre o baseline sem um plano de migração específico.

### 6.1 Cuidados de execução

1. Identificar o banco e confirmar a versão do PostgreSQL antes de qualquer alteração.
2. Revisar a ordem, as dependências, os hashes e o estado atual do catálogo.
3. Validar cópias de segurança, restauração e o plano de rollback.
4. Executar somente com autorização específica e no destino previsto.
5. Registrar saída do executor, objetos criados e validações de integridade após a transação.

**Esta Wiki não é uma instrução para executar scripts.** O estado de execução real de cada migration em `inventario_nr33_homolog` somente pode ser declarado após conferência das evidências desse banco.

## 7. Exemplos de evolução do esquema

### 7.1 Caracterização do espaço — migration `025`

O checklist recebeu os campos `codigo_identificacao`, `volume_m3`, `quantidade_aberturas`, `dimensoes_aberturas`, `formas_acesso`, `geometria`, `utilizacao_produto` e `perigos_antes_liberacao`. Há verificações de volume positivo, número de aberturas não negativo e comprimentos máximos de textos.

### 7.2 Atmosfera e sinalização — migration `026`

Foram definidos campos para condição atmosférica, placa de identificação e hipótese específica da caracterização, com respostas opcionais e restrições de domínio. A classificação é calculada pelas regras de negócio; o script não grava automaticamente o resultado de classificação como valor fixo.

### 7.3 Histórico de PDFs — migration `028`

A tabela `relatorio_pdf_geracao` registra `id_geracao` (UUID), relatório referenciado, ambiente, solicitante, idioma, caminho do arquivo, hash SHA-256, data de geração e versão do template. O índice `(id_ambiente, id_relatorio, idioma, data_geracao DESC)` favorece a consulta de gerações autorizadas. **O PDF é um arquivo persistido, não um campo binário dessa tabela**; o banco armazena metadados e integridade do documento.

## 8. Transações, concorrência e integridade

No backend, as operações críticas utilizam consultas parametrizadas e, conforme o módulo, transações PostgreSQL com `BEGIN`, bloqueios, escrita condicionada e `COMMIT` ou `ROLLBACK`. O propósito é preservar a associação entre usuário, campanha, local e ambiente mesmo diante de atualizações concorrentes ou revogações de acesso.

O banco mantém os registros estruturados, mas as **fotografias e os PDFs** são armazenados como arquivos no servidor. Por isso, uma transação SQL **não cobre automaticamente** os bytes gravados no filesystem. A implementação inclui utilitários de persistência e integridade de arquivos, com validações de caminhos e hashes; testes de falha devem considerar possíveis inconsistências entre banco e armazenamento.

## 9. Sincronização, versionamento e operações offline

O banco dispõe de entidades como `sincronizacao` e `versao_entidade` para representar operações `CRIAR`, `ATUALIZAR`, `EXCLUIR`, estados (`PENDENTE`, `SINCRONIZADO`, `CONFLITO`, `ERRO`) e conflitos por versão. A evolução multi-tenant relaciona as operações ao ambiente autenticado e controla identificadores enviados pelo cliente.

**Limite comprovado:** a presença dessas tabelas e endpoints **não significa que o aplicativo já salve dados offline**. No teste prático com iPhone em Modo Avião, o cadastro de campanha não foi armazenado localmente e precisou ser feito novamente ao recuperar a conexão. A auditoria do frontend também não demonstrou uma fila durável de operações offline. Assim, o armazenamento e a sincronização no dispositivo permanecem como lacuna frente ao RFC.

## 10. Segurança e proteção dos dados

O isolamento exige defesa em múltiplas camadas: JWT e revalidação da sessão, autorização contextual por perfil/capacidade, filtragem SQL por ambiente e responsabilidade, constraints e triggers de coerência. Para evidências e relatórios, também é necessário validar o vínculo do arquivo com o local e o tenant antes do acesso físico.

Cuidados de operação incluem permissões mínimas no banco, segredos fora do versionamento, restrição de conectividade externa, backups e restaurações verificáveis, auditoria das alterações sensíveis e limitação de exposição de dados pessoais. **Esses são controles e responsabilidades documentados; não equivalem a certificação de conformidade integral com a LGPD.**

## 11. Rastreabilidade: RFC × implementação

| Necessidade do RFC | Elementos relacionados | Evolução observada |
| --- | --- | --- |
| Organizar campanhas e locais | `campanha`, `local` | Vínculo por FK e escopo organizacional |
| Registrar avaliação NR-33 | `checklist_nr33` | Critérios, caracterização e regras ampliadas |
| Registrar informações técnicas | `dados_tecnicos` | Registro único por local |
| Registrar fotos e GPS | `evidencia` | Metadados no banco e arquivo controlado |
| Emitir relatório técnico | `relatorio` | Persistência e histórico por geração de PDF |
| Controlar acesso | `usuario`, `ambiente`, `convite` | Identidade multi-tenant e permissões adicionais |
| Rastrear alterações | `auditoria_perfil_usuario`, `versao_entidade` | Auditoria de perfis e versionamento |
| Operar sem conexão | `sincronizacao`, `versao_entidade` | Suporte de backend, sem comprovação de operação offline integral no frontend |

A estrutura multi-tenant é uma **evolução da arquitetura inicial proposta no RFC**, não a descrição de um banco separado por cliente.

## 12. Evidências e referências

- [RFC e Requisitos — Wiki](RFC-e-Requisitos)
- [Repositório do projeto](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR)
- [Migrations do PostgreSQL](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/database)
- [Configuração PostgreSQL](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/config/database.js)
- [Migration 020 — ambientes e convites](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/020_multi_tenant_ambientes_convites.sql)
- [Migration 021 — versionamento multi-tenant](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/021_multi_tenant_versionamento.sql)
- [Migration 022 — perfis e auditoria](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/022_perfis_fundador_auditoria.sql)
- [Migration 028 — histórico de PDF](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/028_geracoes_pdf_idioma.sql)
- [Contrato de campanhas multi-tenant](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/docs/campanhas-multi-tenant.md)
- [Contrato de checklist multi-tenant](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/docs/checklist-multi-tenant.md)
- [Contrato de sincronização multi-tenant](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/docs/sincronizacao-multi-tenant.md)
- [Instalador AWS — lista de migrations](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/scripts/instalador-aws/config.cjs)

---

### Navegação

[← Arquitetura e Tecnologias](Arquitetura-e-Tecnologias) | [PWA e Funcionamento Offline →](PWA-e-Funcionamento-Offline)

*Inventário de Espaços Confinados NR-33 — Engenharia de Software — Católica SC.*
