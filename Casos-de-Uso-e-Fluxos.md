# Casos de Uso e Fluxos — Inventário de Espaços Confinados NR-33

> **Base documental:** RFC — *Inventário Espaço Confinado*, versão 1.0, proposta de 23/03/2026, especialmente as seções **2.1 (Personas), 2.2 (Casos de Uso Principais), 2.3–2.5 (Requisitos e Regras de Negócio), 3 (Fluxos e Comportamento) e 4 (Experiência do Usuário)**. Os comportamentos efetivamente implementados foram confrontados com o código da `main` no commit [`df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5), de 22/11/2026. **Fluxo especificado no RFC não equivale a teste de aceitação aprovado.**

## 1. Objetivo da página

Descrever os atores, casos de uso, pré-condições, fluxos principais, alternativas e regras relacionadas ao levantamento de espaços confinados. O processo central é **campanha → local → evidências e checklist → caracterização/classificação → dados técnicos → relatório técnico em PDF**. A aplicação apoia inventários conforme a NR-33, mas **não substitui a emissão oficial da Permissão de Entrada e Trabalho (PET)** nem realiza monitoramento de gases em tempo real.

## 2. Atores e perfis de utilização

O RFC apresenta três personas de referência: **Carlos Henrique**, engenheiro de segurança responsável pelo inventário; **Mariana Oliveira**, técnica de segurança que executa coletas e registros em campo; e **Roberto Almeida**, coordenador que acompanha campanhas, documentos e indicadores. São perfis fictícios usados para projetar a experiência, não participantes comprovados de uma avaliação.

| Ator ou papel | Interesse e principais ações | Observação de autorização |
| --- | --- | --- |
| Engenheiro de Segurança | Criar campanhas, avaliar locais, registrar checklist e emitir relatórios | O RFC prevê atuação do responsável técnico; permissões reais dependem do usuário e do ambiente |
| Técnico de Segurança | Coletar dados de campo, fotografias, informações de locais e checklist | Operações dependem das permissões atribuídas |
| Coordenador/Supervisor | Consultar campanhas, inventários, relatórios e indicadores | Acesso a dados depende da autorização |
| Administrador do ambiente | Gerenciar usuários, convites, perfis e permissões; acompanhar inventários | Perfil administrativo com controle de ações; não elimina necessidade de validação no backend |
| Sistema NR-33 | Validar informações, aplicar regras, persistir registros e gerar PDFs | Execução automatizada das regras de negócio |

**Evolução desde o RFC:** a especificação inicial descreve principalmente *Administrador* e *Engenheiro de Segurança* como papéis de acesso. A implementação evoluiu para modelo **multi-tenant**, com modelos de perfis e permissões individuais. As personas acima não devem ser confundidas com uma lista fechada de papéis técnicos do código.

## 3. Visão dos casos de uso

| ID de documentação | Caso de uso | Ator principal | Base do RFC |
| --- | --- | --- | --- |
| UC01 | Autenticar e acessar o sistema | Usuário cadastrado | RNF04, controle de acesso |
| UC02 | Criar e administrar campanha de levantamento | Engenheiro/usuário autorizado | RF01, RF02, RN07, RN08 |
| UC03 | Cadastrar e consultar local avaliado | Engenheiro/técnico autorizado | RF03, RF04, RF09–RF11 |
| UC04 | Registrar fotografias e evidências | Engenheiro/técnico autorizado | RF05, RF07, RN05 |
| UC05 | Preencher e concluir checklist NR-33 | Engenheiro/técnico autorizado | RF06, RN02, RN04, RN09 |
| UC06 | Caracterizar/classificar o espaço | Sistema e responsável pelo inventário | RF08, RF14, RN01, RN03, RN06 |
| UC07 | Registrar dados técnicos e responsabilidade | Responsável técnico autorizado | RF15, RN11 |
| UC08 | Gerar, consultar e baixar relatório PDF | Usuário autorizado | RF12, RN09 |
| UC09 | Consultar inventários e relatórios de campanha | Coordenador/usuário autorizado | RF10, RF11, RF13 |
| UC10 | Registrar e sincronizar informações offline | Usuário em campo | RNF03, fluxo alternativo 2 |

> **Numeração:** os identificadores UC01–UC10 foram criados para esta página, pois a seção 2.2 do RFC lista os casos de uso por nome. O RFC também repete RF12/RF13 para acesso; esses requisitos de acesso aparecem diferenciados como RF12-AC/RF13-AC na página [RFC e Requisitos](RFC-e-Requisitos).

### 3.1 Diagrama geral de casos de uso

```mermaid
flowchart LR
    TEC["Técnico / Engenheiro"]
    GEST["Coordenador / Supervisor"]
    ADM["Administrador"]
    SIST["Sistema NR-33"]

    subgraph CASOS["Casos de uso do inventário"]
      C1["UC02 — Campanha"]
      C2["UC03 — Cadastrar local"]
      C3["UC04 — Evidências e fotos"]
      C4["UC05 — Checklist"]
      C5["UC06 — Classificação"]
      C6["UC07 — Dados técnicos"]
      C7["UC08 — Relatório PDF"]
      C8["UC09 — Consulta"]
      C9["Gerenciar usuários e acessos"]
    end

    TEC --> C1
    TEC --> C2
    TEC --> C3
    TEC --> C4
    TEC --> C6
    TEC --> C7
    GEST --> C8
    ADM --> C9
    ADM --> C8
    SIST --> C5
    C4 --> C5
    C2 --> C3
    C5 --> C7
    C6 --> C7
```

*O diagrama representa responsabilidades e relações funcionais, não liberação irrestrita de acesso.*

## 4. Fluxo principal do inventário — conforme RFC

A seção 3.1 do RFC descreve: acesso ao sistema, criação de campanha e definição de responsável, cadastro de local, adição de fotos, preenchimento de checklist, registro de evidências e justificativas, classificação automática, salvamento e geração de relatório. Os **dados técnicos** também aparecem no fluxo detalhado da seção 4 e foram explicitados aqui como etapa própria.

```mermaid
flowchart TD
    A["Iniciar: usuário acessa o sistema"] --> B["Autenticar e verificar permissões"]
    B --> C["Criar campanha e definir responsável"]
    C --> D["Cadastrar local da campanha"]
    D --> E["Registrar fotos, GPS e evidências"]
    E --> F["Preencher checklist e caracterização"]
    F --> G["Sistema avalia critérios NR-33"]
    G --> H{"Avaliação e dados suficientes?"}
    H -->|Não| I["Manter pendências e solicitar correções"]
    I --> F
    H -->|Sim| J["Concluir avaliação e conferir dados técnicos"]
    J --> K["Registrar responsabilidade técnica conforme requisitos"]
    K --> L["Solicitar geração de relatório"]
    L --> M["Servidor gera e registra PDF"]
    M --> N["Consultar ou baixar relatório"]
```

**Atenção:** o desenho reflete o **processo esperado pelo RFC**. A confirmação eletrônica formal antes da emissão (RF15/RN11) requer evidência funcional específica para ser considerada implementada, e a validação dos PDFs ainda apresenta ressalvas.

## 5. UC02 — Criar e administrar campanha

**Objetivo.** Organizar um levantamento de espaços confinados e identificar o responsável pela campanha. **Ator:** usuário autenticado e autorizado. **Pré-condições:** sessão válida, ambiente organizacional ativo e permissão para criar campanhas. **Pós-condição esperada:** campanha persistida e disponível para cadastro dos locais associados.

**Fluxo principal (RFC RF01, RF02):** usuário acessa Campanhas, escolhe criar, informa nome, empresa, responsável e os demais campos exigidos pela interface, confirma o cadastro; a API valida os dados, verifica a autorização, associa a campanha ao ambiente e retorna o registro criado. É possível consultar o andamento e alterar a campanha conforme as permissões aplicáveis. No código examinado, o serviço admite estados `EM ANDAMENTO`, `CONCLUIDO` e `CANCELADA`.

**Alternativas:** dados obrigatórios incompletos → erro e correção; perfil sem permissão → operação negada; tentativa de alteração de responsabilidade sem autorização → bloqueio conforme controle de acesso; indisponibilidade de rede → falha de cadastro no cenário mobile testado, **sem garantia de salvamento local**.

**Rastreabilidade:** RF01, RF02, RN07, RN08 e RNF04. Referências de código: [`Campanhas.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/Campanhas.jsx) e [`campanhaMultiTenantService.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/services/campanhaMultiTenantService.js).

## 6. UC03 — Cadastrar e consultar um local

**Objetivo.** Identificar e descrever o ambiente avaliado dentro de uma campanha. **Ator:** técnico ou engenheiro autorizado. **Pré-condições:** campanha existente, usuário autorizado a criar local nela. **Pós-condição esperada:** local vinculado à campanha e disponível para inventário.

**Fluxo principal:** selecionar campanha; escolher novo local; registrar **nome, setor, descrição** e informações complementares disponíveis, como endereço e coordenadas; enviar cadastro; servidor valida e associa o local à campanha e ao ambiente organizacional. O usuário acessa o inventário do local para checklist, evidências e dados técnicos. A consulta deve apresentar informações relacionadas ao local, quando autorizado.

**Alternativas:** nome ou outro campo requerido ausente → validação; campanha ou local fora do ambiente/escopo permitido → acesso negado ou recurso não encontrado; erro de rede → mensagem e necessidade de nova tentativa, sem presumir persistência offline.

**Observação de modelagem:** o RFC (RN04) exige dados completos incluindo checklist para o **registro de inventário**; a implementação divide o cadastro inicial do local e a conclusão do checklist em etapas distintas. Não se deve interpretar a criação inicial do local como confirmação de inventário concluído.

**Rastreabilidade:** RF03, RF04, RF09, RF10, RF11 e RN04. Código: [`Locais.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/Locais.jsx) e [`localMultiTenantService.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/services/localMultiTenantService.js).

## 7. UC04 — Registrar evidências e fotografias

**Objetivo.** Associar documentos visuais, registros técnicos e justificativas à avaliação do local. **Ator:** usuário autorizado. **Pré-condições:** local válido e acesso permitido. **Pós-condição esperada:** evidências vinculadas ao inventário e recuperáveis pelo usuário autorizado.

**Fluxo principal:** acessar Evidências do local, selecionar imagem ou registrar observações, solicitar envio, aguardar validação do servidor e consultar as evidências armazenadas. O RFC prevê fotografias, descrições e vínculo com os critérios do checklist. A implementação disponibiliza módulo específico de evidências e upload com Multer, além de captura de localização via navegador quando permitida.

**Alternativas:** imagem inválida ou limite excedido → upload recusado; permissão insuficiente → acesso bloqueado; localização indisponível/negada → não assumir coordenadas; falha de rede → envio não concluído. A associação a cada critério deve ser verificada na interface e no relatório para fins de aceite integral de RN05.

**Rastreabilidade:** RF05, RF07, RN05 e RN10. Código: [`EvidenciasLocal.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/EvidenciasLocal.jsx) e [módulos de evidências do backend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/src/services).

## 8. UC05 — Preencher, salvar e concluir checklist NR-33

**Objetivo.** Registrar a avaliação normativa e produzir informações para caracterização e relatório. **Ator:** técnico/engenheiro autorizado. **Pré-condições:** local existente e acesso às ações de checklist. **Pós-condição esperada:** respostas persistidas e, quando completas e válidas, checklist marcado como concluído.

**Fluxo principal observado:** acessar o checklist do local; registrar respostas dos **critérios A, B e C**, informações de caracterização e demais campos de avaliação; **salvar inicialmente como `PENDENTE`**; aguardar a avaliação calculada pelo servidor; completar eventuais campos aplicáveis; solicitar **conclusão**; o backend valida os campos e retorna status `CONCLUIDO` se as condições forem atendidas.

**Alternativas:** campos incompletos → manter pendência e informar campos necessários; respostas incoerentes → servidor impede conclusão; limpeza de resposta que requer confirmação → operação bloqueada até confirmação suportada; sem permissão → acesso negado; **sem internet → o frontend bloqueia o salvamento do checklist**, preservando apenas as respostas ainda presentes no formulário durante a sessão, sem garantia de fila persistente.

**Diferença importante em relação ao RFC:** o RFC descreve checklist e classificação mais simples. A versão atual inclui regras de caracterização, hipóteses específicas, aplicabilidade de campos atmosféricos e sinalização, e avaliação de conclusão do lado do servidor.

**Rastreabilidade:** RF06, RF07, RF08, RN01–RN05, RN09 e RN10. Código: [`ChecklistLocal.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/ChecklistLocal.jsx) e [`checklistMultiTenantService.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/services/checklistMultiTenantService.js).

## 9. UC06 — Classificar/caracterizar o espaço confinado

### 9.1 Regra geral proposta no RFC

A **RN01** do RFC usa três condições cumulativas: **(A)** espaço não projetado para ocupação humana contínua, **(B)** meios limitados de entrada e saída e **(C)** atmosfera perigosa existente ou potencial. A **RN03** prevê classificação automática. O texto do RFC também exige justificativa técnica para critérios marcados como “sim” (RN02) e para espaços não classificados como confinados (RF14/RN06).

### 9.2 Evolução observada no código

A implementação não deve ser resumida a uma única operação booleana `A && B && C`: a rotina [`regrasCaracterizacaoNr33.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/utils/regrasCaracterizacaoNr33.js) considera **regra geral** e uma **hipótese específica**, além de resultados de avaliação pendente. O código distingue `CARACTERIZADO`, `NAO_CARACTERIZADO`, `PENDENTE` e informações históricas incompletas. A situação `NAO_CARACTERIZADO` exige descarte das hipóteses aplicáveis; uma resposta negativa isolada na regra geral não significa automaticamente uma classificação final negativa em todos os cenários.

```mermaid
flowchart TD
    A["Respostas A, B e C e avaliação específica"] --> B["Avaliar regra geral"]
    B --> C["Avaliar hipótese específica"]
    C --> D{"Regra geral atendida OU hipótese específica atendida?"}
    D -->|Sim| E["CARACTERIZADO"]
    D -->|Não| F{"Regra geral negativa E hipótese específica descartada?"}
    F -->|Sim| G["NAO_CARACTERIZADO"]
    F -->|Não| H["PENDENTE: completar avaliação"]
    E --> I["Verificar campos aplicáveis e conclusão"]
    G --> I
    H --> J["Solicitar dados adicionais"]
```

**Justificativa técnica e rastreabilidade:** permanecem requisitos explícitos do RFC, especialmente quando o espaço não é caracterizado. O atendimento completo dessas exigências deve ser comprovado por validação funcional específica; a classificação calculada, isoladamente, não prova que toda justificativa normativa seja exigida e registrada corretamente.

**Rastreabilidade:** RF08, RF14, RN01, RN02, RN03, RN06, RN10.

## 10. UC07 — Informar dados e responsabilidade técnica

**Objetivo.** Complementar o inventário com dados de identificação e responsabilidade profissional. **Ator:** profissional autorizado. **Pré-condições:** local e registros relacionados existentes. **Fluxo pretendido:** preencher nome do responsável técnico, registro CREA, dados de ART e informações técnicas exigidas; conferir a consistência; obter **confirmação eletrônica pelo responsável autenticado antes da emissão final**, conforme **RF15 e RN11**.

**Limite da evidência:** o sistema possui telas e campos de responsável técnico, CREA e ART. Entretanto, a existência desses campos **não comprova**, por si só, a confirmação eletrônica formal exigida no RFC. Esse requisito permanece sujeito a demonstração/teste específico antes de ser considerado integralmente atendido.

Código: [`DadosTecnicosLocal.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/DadosTecnicosLocal.jsx) e [`ResponsaveisRelatorio.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/ResponsaveisRelatorio.jsx).

## 11. UC08 — Gerar e consultar o relatório técnico PDF

**Objetivo.** Consolidar as informações do inventário em documento técnico. **Ator:** usuário autorizado. **Pré-condições previstas no RFC:** dados obrigatórios completos, avaliação válida e confirmação da responsabilidade técnica. **Pós-condição esperada:** PDF rastreável disponível para consulta/download.

**Fluxo implementado observado:** acessar Relatório do local; localizar ou criar o registro de relatório; solicitar geração pelo backend; autenticar e conferir autorização/ambiente; consultar dados vinculados, produzir PDF no **PDFKit**, persistir arquivo e histórico de geração; apresentar opção de visualizar/baixar a geração autorizada.

```mermaid
sequenceDiagram
    actor U as Usuário
    participant F as Interface React
    participant A as API Express
    participant D as PostgreSQL
    participant P as PDFKit
    participant R as Arquivos PDF
    U->>F: Solicita gerar PDF
    F->>A: POST /api/relatorios/:id/gerar-pdf
    A->>A: Confere identidade e autorização
    A->>D: Consulta inventário e geração
    A->>P: Renderiza relatório
    P-->>A: Buffer PDF
    A->>R: Persiste arquivo
    A->>D: Registra histórico e status
    A-->>F: Retorna geração
    U->>F: Solicita visualizar/baixar
    F->>A: GET da geração específica
    A->>R: Lê arquivo autorizado
    A-->>F: Entrega PDF
```

**Fluxo alternativo previsto no RFC:** se dados obrigatórios estiverem incompletos, o sistema deve bloquear a emissão e solicitar correção (RN09). A implementação e os testes também devem demonstrar as verificações de RF15/RN11 antes da emissão final.

**Evidência de desempenho e ressalva:** no laboratório local isolado de 23/11/2026, **60 de 60 medições** de geração/disponibilidade pela API ficaram abaixo de **5 segundos**. Entretanto, o conjunto de PDFs analisado apresentou **status `RASCUNHO` e ausência de data de emissão**, impedindo considerar integralmente validado o conteúdo funcional do documento. Esses resultados não são medições de produção AWS.

**Rastreabilidade:** RF12, RN09, RN11, RNF01. Código: [`RelatorioLocal.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/RelatorioLocal.jsx), [`relatorioMultiTenantService.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/services/relatorioMultiTenantService.js).

## 12. UC09 — Consultar inventários e relatórios da campanha

O RFC prevê consulta de espaços cadastrados, visualização de detalhes com fotos e informações e **relatório consolidado da campanha** (RF10, RF11, RF13). A aplicação contém listagens de campanhas, locais e relatórios, exportação de locais para Excel e emissão de PDFs vinculados aos inventários.

**Distinção de escopo:** o fluxo de relatório **por local** é verificável na interface e nos serviços consultados. A geração de um **PDF único consolidado de toda a campanha** (RF13) não foi confirmada nesta revisão como fluxo funcional completo; portanto, não deve ser apresentada como homologada sem evidência específica.

**Alternativas:** campanha inexistente, ausência de permissão ou registros de outro ambiente → consulta bloqueada ou restrita; documento não gerado → apresentar estado sem PDF; arquivo de geração indisponível → informar erro sem retornar documento de outro usuário/ambiente.

## 13. UC10 — Fluxo offline e sincronização: proposto versus observado

**Fluxo alternativo 2 do RFC:** o usuário cadastra informações sem internet; a aplicação as armazena localmente; após o retorno da conexão, sincroniza automaticamente. O RFC e RNF03 tratam essa capacidade como requisito para uso em campo.

```mermaid
flowchart TD
    A["Usuário em área sem conexão"] --> B["Preenche dados do inventário"]
    B --> C["Persistência local durável — prevista no RFC"]
    C --> D["Fila de registros pendentes — prevista"]
    D --> E["Conexão restabelecida"]
    E --> F["Sincronização automática — prevista"]
    F --> G["Servidor valida permissões e conflitos"]
    G --> H["Confirma persistência e status ao usuário"]
```

**Situação verificada:** esse diagrama é **proposta de comportamento**, não arquitetura operacional comprovada. O frontend analisado não oferece uma fila local durável integrada a esses fluxos. O código bloqueia o salvamento de checklist quando offline; no teste prático com **iPhone em Modo Avião**, uma campanha preenchida não foi salva e precisou ser cadastrada novamente após reconectar. Existem rotas de sincronização no servidor, mas isso **não comprova salvamento e sincronização automática no cliente**. O cenário testado está **não atendido**.

## 14. Fluxos alternativos e tratamento de erros — seção 3.2 do RFC

| Fluxo alternativo do RFC | Comportamento esperado | Situação ou observação |
| --- | --- | --- |
| FA01 — Dados incompletos | Exibir erros, solicitar correções e impedir conclusão inválida | Há validações no backend; regras exatas dependem do módulo |
| FA02 — Sem internet | Salvar localmente e sincronizar ao reconectar | **Não atendido no cadastro de campanha testado no iPhone**; checklist bloqueia salvamento offline |
| FA03 — Não caracterizado | Registrar justificativa obrigatória para rastreabilidade | Previsto no RFC; comprovação integral de todas as exigências permanece necessária |
| FA04 — Erro ao gerar relatório | Impedir emissão inválida e solicitar correção | Requisito previsto; validar especialmente conteúdo PDF e confirmação eletrônica |
| FA05 — Cancelamento | Descartar dados não salvos ao cancelar o cadastro | Comportamento previsto; não confundir com exclusão de registros persistidos |

## 15. Matriz de rastreabilidade e evidências

| Fluxo | Referências do RFC | Implementação/validação disponível | Limite declarado |
| --- | --- | --- | --- |
| Campanha | RF01, RF02, RN07, RN08 | Tela, API, serviço multi-tenant e banco | Falha de salvamento sem rede observada |
| Local e consulta | RF03, RF04, RF09–RF11 | Telas, API, serviço multi-tenant | Cadastro inicial não comprova inventário completo |
| Evidências | RF05, RF07, RN05 | Upload e consulta em módulo próprio | Evidências por critério requerem verificação integral |
| Checklist | RF06, RN02, RN04 | Formulário, status e validação no servidor | Sem fila offline durável comprovada |
| Classificação | RF08, RF14, RN01, RN03, RN06 | Regras gerais e hipótese específica no backend | Não reduzir a A/B/C simples nem presumir justificativas validadas |
| Responsabilidade | RF15, RN11 | Campos técnicos e interfaces | Confirmação eletrônica formal depende de prova específica |
| PDF | RF12, RN09 | Geração e histórico PDFKit; 60/60 medições de desempenho | Status e data inconsistentes no teste sintético |
| Consolidado de campanha | RF13 | Consultas e listagens existentes | PDF único consolidado não comprovado nesta revisão |
| Offline | RNF03, FA02 | Recurso servidor de sincronização | Falha real em iPhone; cliente não validado integralmente |

## 16. Critérios de aceitação derivados do RFC

Para considerar o processo de inventário integralmente demonstrado no TCC, as evidências devem mostrar que o usuário autorizado consegue criar campanha e local; inserir fotos e dados técnicos; preencher e concluir checklist; obter classificação coerente e justificativas conforme as regras aplicáveis; consultar os registros; realizar a confirmação eletrônica de responsabilidade prevista; e gerar documento final com **estado e data corretos**. O requisito offline exige persistência e sincronização efetiva em dispositivo sem rede — não apenas a existência de endpoints.

As metas de desempenho e os testes sintéticos são evidências complementares e **não substituem** a validação humana dos casos de uso, a integridade dos relatórios ou o teste real offline.

## 17. Referências

- [RFC e Requisitos — Wiki](RFC-e-Requisitos)
- [Arquitetura e Tecnologias — Wiki](Arquitetura-e-Tecnologias)
- [Repositório do projeto](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR)
- [Frontend: telas e fluxos](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/frontend/src/pages)
- [Backend: serviços de negócio](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/src/services)
- [Regras de caracterização NR-33](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/utils/regrasCaracterizacaoNr33.js)
- [Fluxos e testes de CI/CD](CI-CD-e-Implantacao)

---

### Navegação

[← RFC e Requisitos](RFC-e-Requisitos) | [Arquitetura e Tecnologias →](Arquitetura-e-Tecnologias)

*Inventário de Espaços Confinados NR-33 — Engenharia de Software — Católica SC.*
