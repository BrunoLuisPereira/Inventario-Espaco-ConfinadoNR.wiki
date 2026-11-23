# Arquitetura e Tecnologias — Inventário de Espaços Confinados NR-33

> **Documento acadêmico e técnico.** Base: RFC assinado, versão 1.0, de 23/03/2026, especialmente a seção 5 (*Arquitetura do Sistema*) e os requisitos de funcionamento offline, segurança, relatórios e rastreabilidade. A situação implementada foi confrontada com o repositório no commit [`df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5), integrado à `main` em 22/11/2026.

## 1. Visão geral

O **Inventário de Espaços Confinados NR-33** é uma aplicação web destinada a apoiar campanhas de levantamento, cadastro de locais, caracterização, preenchimento de checklists, registro de dados técnicos e evidências, classificação conforme os critérios previstos no projeto e geração de relatórios.

A solução foi proposta no RFC como uma **Progressive Web App (PWA)**, com uso em computadores e dispositivos móveis. A arquitetura efetivamente desenvolvida é predominantemente **cliente–servidor, com frontend React, API REST em Node.js/Express e banco relacional PostgreSQL**. O sistema foi ampliado durante o desenvolvimento para atender múltiplos ambientes organizacionais (*multi-tenant*) e permissões por usuário.

É importante distinguir **arquitetura pretendida** de **funcionalidade comprovada**: a proposta de operação offline com IndexedDB e sincronização posterior está no RFC, mas a auditoria de novembro de 2026 e o teste prático no iPhone identificaram falha no salvamento de campanha sem conexão. Portanto, a experiência offline integral **não deve ser descrita como concluída**.

## 2. Princípios e requisitos arquiteturais

| Diretriz | Motivação no RFC | Solução ou situação observada |
| --- | --- | --- |
| Uso móvel e web | Inspeções em campo, inclusive com smartphones | Interface React responsiva acessível via navegador |
| Separação de responsabilidades | Organizar regras, cadastros e persistência | Frontend separado de API; backend com rotas, controllers, services e repositories |
| Integridade dos inventários | Consistência entre local, checklist, classificação e relatório | PostgreSQL, validações de domínio e transações em fluxos críticos |
| Controle de acesso | Restringir operações a perfis autorizados | JWT, validação de sessão, autorização e permissões individuais |
| Isolamento organizacional | Evolução posterior ao RFC | Identificação de ambiente e validações multi-tenant |
| Evidências técnicas | Fotos, justificativas, GPS e dados técnicos | Uploads, APIs de evidência e geolocalização do navegador |
| Relatórios rastreáveis | Emissão de PDF técnico | Serviço de PDF no backend com PDFKit e histórico de gerações |
| Operação offline | Registro em locais sem internet | **Parcial/não atendida nos fluxos testados**; backend contém recursos de sincronização, mas falta persistência e fila offline efetivas no cliente |
| Entrega controlada | Qualidade e rastreabilidade | GitHub Actions para CI e CD supervisionado de homologação na AWS |

## 3. Diagramas C4

Os três diagramas abaixo seguem a divisão solicitada no RFC: **Contexto (C4 Nível 1), Contêineres (C4 Nível 2) e Componentes do Backend (C4 Nível 3)**. São as imagens originais do RFC assinado, representando a arquitetura proposta. As notas abaixo registram a evolução da implementação e não constituem comprovação de disponibilidade de cada recurso.

### 3.1 C4 — Nível 1: contexto do sistema

![C4 — Contexto — imagem original do RFC](diagramas-rfc/c4-contexto.png)

**Limite do sistema.** O PostgreSQL e o gerador de PDF fazem parte da solução e, por isso, aparecem no diagrama de contêineres, em vez de serem tratados como serviços externos independentes. A geolocalização depende das permissões e dos recursos fornecidos pelo navegador/dispositivo.

### 3.2 C4 — Nível 2: contêineres

![C4 — Contêineres — imagem original do RFC](diagramas-rfc/c4-containers.png)

**Nota de implantação:** os contêineres acima representam a separação lógica. Na homologação AWS, a aplicação utiliza uma instância EC2 Ubuntu com Nginx, backend Node.js e PostgreSQL, e o CD gerencia releases e arquivos persistentes. O diagrama não representa o PostgreSQL como Amazon RDS nem presume execução de um cluster separado, pois essa não é a implantação comprovada. O frontend da release é servido por Nginx na infraestrutura da aplicação; o bucket S3 do CD é utilizado para **artefatos de publicação**, não deve ser confundido com armazenamento público do frontend.

### 3.3 C4 — Nível 3: componentes do backend

![C4 — Componentes — imagem original do RFC](diagramas-rfc/c4-componentes.png)

**Leitura do diagrama:** os componentes não constituem necessariamente serviços independentes ou microsserviços. São módulos do mesmo backend Express, organizados por responsabilidade. A ligação com o módulo de sincronização indica uma capacidade disponibilizada no servidor, **não a existência comprovada de uma fila offline no frontend**.

## 4. Organização do código

| Camada | Diretórios e arquivos representativos | Responsabilidade |
| --- | --- | --- |
| Interface | `frontend/src/pages/`, `frontend/src/components/` | Telas e componentes de interação |
| Navegação e sessão | `frontend/src/App.jsx`, `contexts/`, `hooks/` | Rotas, autenticação visual, acesso e estado |
| Integração HTTP | `frontend/src/services/api.js`, `http.js` | Requisições à API e tratamento de erros |
| Entrada da API | `backend/src/app.js`, `backend/src/routes/` | Roteamento REST, CORS e middlewares |
| Controllers | `backend/src/controllers/` | Recepção e encaminhamento das ações HTTP |
| Serviços | `backend/src/services/` | Regras, transações coordenadas, PDF, sincronização e fluxos de aplicação |
| Persistência | `backend/src/repositories/`, `backend/src/config/database.js` | Acesso ao PostgreSQL por `pg` |
| Regras compartilhadas | `shared/espacoConfinado.mjs`, `shared/permissoes.json` | Indicadores e definições reutilizadas |
| Monitoramento | `backend/src/observabilidade/`, `infra/observabilidade/` | Métricas instrumentadas; infraestrutura de coleta configurável |
| Entrega | `.github/workflows/ci.yml`, `cd-homologacao.yml`, `infra/cd/` | Verificação automatizada e implantação supervisionada |

Principais domínios funcionais: **conta e autenticação, usuários e convites, campanhas, locais, checklist NR-33, caracterização, dados técnicos, evidências, relatórios, permissões e sincronização**.

## 5. Stack tecnológica: proposta × implementação

| Tecnologia ou decisão | RFC assinado (proposta) | Implementação observada (nov/2026) |
| --- | --- | --- |
| Frontend | React | React 19 |
| Ferramenta de desenvolvimento/build | Vite | Vite 8 |
| Estilos | Tailwind CSS | CSS próprio, classes e variáveis de tema; Tailwind não consta nas dependências consultadas |
| Navegação | Interface web/PWA | React Router 7 |
| Internacionalização | Não exigida inicialmente | `i18next`, `react-i18next`, traduções pt-BR/en |
| Backend | Node.js + Express | Node.js, Express 5, API REST |
| Banco de dados | PostgreSQL | PostgreSQL 17 na homologação AWS; driver `pg` |
| Autenticação | JWT | `jsonwebtoken`, bcryptjs, validação de sessão e permissões |
| Uploads | Multer | Multer, arquivos de evidências armazenados no servidor |
| Geolocalização | Geolocation API | API do navegador, sujeita a permissão do usuário |
| Geração de PDF | jsPDF | PDFKit no backend, com geração, persistência e histórico |
| Offline | IndexedDB e sincronização posterior | **Requisito não atendido integralmente no frontend testado** |
| Versionamento e CI/CD | Git e GitHub | GitHub e GitHub Actions |
| Implantação | Ambiente seguro para aplicação e banco | AWS EC2 / Nginx / PostgreSQL; CD supervisionado com S3 de artefatos, OIDC e SSM |

As versões acima representam as declarações do repositório consultado, e não uma certificação de que todos os ambientes em operação executam exatamente a mesma versão de cada pacote.

## 6. Implantação e fluxo de execução

A aplicação publicada utiliza o domínio [inventarionr33.com.br](https://inventarionr33.com.br) e infraestrutura AWS na região `us-east-2` (Ohio). A estrutura conhecida de homologação combina **Ubuntu na EC2, Nginx com HTTPS, API Node.js e banco PostgreSQL local à infraestrutura EC2**.

```mermaid
flowchart LR
    USER["Navegador do usuário"] -->|HTTPS| NGINX["Nginx / domínio NR-33"]
    NGINX -->|Arquivos da interface| WEB["Frontend React compilado"]
    NGINX -->|Proxy /api| BACK["API Express"]
    BACK -->|Conexão local| PG[("PostgreSQL")]
    BACK -->|Lê e grava| UPL[("Uploads e PDFs persistentes")]

    GH["GitHub Actions CD"] -->|Artefato versionado| S3[("S3 privado de artefatos")]
    GH -->|OIDC e comando controlado| SSM["AWS Systems Manager"]
    SSM -->|Publicação supervisionada| NGINX
```

O fluxo de CD mantém controles de proveniência e aprovação: a execução confirmada em 22/11/2026 reutilizou um pacote previamente construído, conferiu o SHA-256 e realizou a implantação autorizada. **S3 aqui designa o repositório privado de pacotes do CD**, não um banco de dados nem necessariamente a hospedagem web da aplicação.

Referências: [CI aprovado na main — #45053002252](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45053002252) e [CD de homologação — #45083221155](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45083221155).

## 7. Fluxos técnicos relevantes

### 7.1 Cadastro e avaliação

1. O usuário autentica-se na aplicação e recebe uma sessão baseada em token.
2. O frontend envia requisições HTTPS para os endpoints `/api`.
3. A API verifica identidade, ambiente organizacional e autorização.
4. Campanhas e locais são cadastrados e associados no PostgreSQL.
5. Checklist, caracterização, dados técnicos, coordenadas e evidências compõem o inventário.
6. As regras de negócio avaliam os critérios previstos e sustentam a classificação.
7. O sistema disponibiliza consulta e preparação de relatório.

### 7.2 Geração e disponibilização do relatório

```mermaid
sequenceDiagram
    participant U as Usuário
    participant F as Frontend
    participant A as API Express
    participant B as PostgreSQL
    participant P as PDFKit
    participant D as Arquivos

    U->>F: Solicita geração do relatório
    F->>A: POST /api/relatorios/:id/gerar-pdf
    A->>A: Valida JWT, permissões e ambiente
    A->>B: Consulta dados e inicia transação
    A->>P: Renderiza documento em memória
    P-->>A: Buffer do PDF
    A->>D: Grava arquivo e valida hash
    A->>B: Registra geração, status e commit
    A-->>F: Confirma geração e identificador
    F->>A: GET da geração específica
    A->>D: Lê arquivo autorizado
    A-->>F: PDF para download
```

**Estado dos testes em 23/11/2026:** 60/60 medições de geração e disponibilidade pela API local ficaram abaixo de cinco segundos, em laboratório descartável e sem concorrência. Entretanto, os PDFs avaliados apresentaram **status “RASCUNHO” e ausência de data de emissão**. Portanto, o desempenho foi validado no laboratório, mas a **correção funcional do documento continua pendente**.

## 8. Segurança, multi-tenant e rastreabilidade

A evolução multi-tenant inclui associação dos usuários e registros ao ambiente organizacional, verificação de identidade autenticada, perfis e capacidades autorizadas. O backend emprega **JWT**, conferência de sessão e verificações de autorização; operações críticas de relatório incluem transações e conferência de escopo.

O isolamento é uma responsabilidade transversal: não basta ocultar menus no frontend; controllers, services e repositories devem verificar a identidade e o ambiente do solicitante. As evidências de conformidade devem considerar testes negativos de acesso cruzado, não somente testes de interface.

O armazenamento de fotografias e PDFs requer controle de caminhos, autorização de download, consistência com os registros do banco e integridade dos arquivos. A existência desses mecanismos não substitui testes de segurança completos ou comprovação integral da LGPD.

## 9. Decisões arquiteturais e justificativas

| Decisão | Justificativa | Consequência ou compromisso |
| --- | --- | --- |
| Frontend e backend separados | Evolução independente da apresentação e das regras | Requer definição consistente de contratos HTTP e autenticação |
| API REST em Node.js/Express | Coerência com a stack JavaScript e simplicidade de módulos | Necessita validações e autorização centralizadas no servidor |
| PostgreSQL relacional | Relações e integridade entre campanhas, locais e avaliações | Exige migrações controladas e cuidados com transações |
| Estrutura por camadas | Isolar interface HTTP, regras e acesso a dados | Evita colocar regras de domínio somente nos componentes visuais |
| Multi-tenant no backend | Suportar organizações diferentes na mesma aplicação | Requer isolamento por ambiente em toda leitura e escrita |
| PDFKit no servidor | Produzir documentos com regras e dados controlados na API | Depende de arquivos e banco; exige testes de conteúdo e persistência |
| Dados de evidências em arquivos | Guardar fotografias e documentos gerados | Banco e sistema de arquivos não formam uma única transação; arquivos órfãos devem ser considerados |
| CD supervisionado por artefato | Publicação rastreável e revisada | CI verde, isoladamente, não autoriza deploy |
| Offline previsto no RFC | Permitir levantamentos em áreas sem conectividade | Requer fila durável, persistência local, sincronização e resolução de conflitos no cliente; ainda há lacunas |

## 10. Limitações conhecidas e evolução prevista

**Funcionamento offline.** O RFC prevê IndexedDB, status `PENDENTE`, `SINCRONIZADO`, `CONFLITO` e `ERRO`, além de resolução explícita de conflitos. No commit analisado, o frontend não demonstrou implementação completa dessa estratégia. Em teste real no iPhone, com Modo Avião ativado, o cadastro de campanha falhou e precisou ser realizado novamente após o retorno da conexão. O backend possui endpoints relacionados à sincronização, mas essa capacidade **não equivale à garantia de funcionamento offline no dispositivo**.

**Relatórios.** O fluxo tem desempenho satisfatório nos testes sintéticos, mas a situação “RASCUNHO” e a data ausente em PDFs gerados pela API devem ser corrigidas e revalidadas.

**Responsabilidade técnica.** O RFC exige confirmação eletrônica antes da emissão final (RF15/RN11). Essa exigência deve continuar destacada como ponto que depende de implementação ou evidência funcional específica, sem equiparar o simples preenchimento de nome, CREA e ART a uma confirmação eletrônica.

**Operação e qualidade.** Métricas da API e infraestrutura Prometheus/Grafana estão previstas no repositório; a presença da configuração não comprova operação permanente do monitoramento. Os resultados dos KPIs são limitados aos ambientes e cenários documentados.

## 11. Rastreabilidade com o RFC

| Elemento arquitetural | Requisitos ou seções relacionadas |
| --- | --- |
| Campanhas e locais | RF01–RF05; seção 5 do RFC |
| Checklist, regras e classificação | RF06–RF08, RF14; RN01–RN06 e RN10 |
| Persistência e consultas | RF09–RF11; RNF10 |
| PDF e relatórios | RF12–RF13; RN09; KPI de geração em 5 s |
| Autenticação e acesso | RNF04–RNF05; RF12-AC e RF13-AC (identificadores diferenciados nesta Wiki) |
| Responsabilidade técnica | RF15 e RN11 |
| Interface responsiva | RNF06–RNF07 |
| Desempenho e disponibilidade | RNF01–RNF02; KPIs de tempo de resposta |
| Offline e sincronização | RNF03; estratégia descrita na seção 5 do RFC |

> **Nota sobre a numeração:** o RFC assinado contém uma duplicidade de RF12 e RF13 em requisitos de controle de acesso. Nesta Wiki, as referências **RF12-AC** e **RF13-AC** diferenciam esses requisitos sem alterar o documento original.

## 12. Referências e evidências

- [Repositório Inventário NR-33](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR)
- [RFC e Requisitos — Wiki](RFC-e-Requisitos)
- [Estrutura do backend (`backend/src`)](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/src)
- [Interface React (`frontend/src`)](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/frontend/src)
- [Regras compartilhadas (`shared`)](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/shared)
- [CI/CD — workflows](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/.github/workflows)
- [Documentação de implantação](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/docs/cd/ativacao-aws.md)
- [Observabilidade](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/README.md)
- [Documentação de cobertura de testes](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/docs/testes/COBERTURA-DE-TESTES.md)

---

### Navegação

[← RFC e Requisitos](RFC-e-Requisitos) | [Banco de Dados e Multi-Tenant →](Banco-de-Dados-e-Multi-Tenant)

*Inventário de Espaços Confinados NR-33 — Engenharia de Software — Católica SC.*
