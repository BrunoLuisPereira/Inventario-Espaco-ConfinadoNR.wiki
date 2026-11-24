# Demonstração dos Fluxos de Negócio — Inventário de Espaços Confinados NR-33

> **Documentação acadêmica e funcional — 23/11/2026.** Baseada no **RFC assinado em 23/03/2026**, especialmente nas seções 2.2–2.5 (casos de uso, requisitos e regras de negócio), 3 (fluxos e comportamento) e 4 (experiência do usuário), e confrontada com o código da [`main`, commit `df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5), de 22/11/2026. As conclusões abaixo são compatíveis com as demais páginas da Wiki. **Código implementado, teste automatizado e demonstração executada com evidência material são comprovações distintas.**

## 1. Objetivo e escopo

Esta página apresenta um **roteiro de demonstração funcional** dos processos de negócio do sistema Inventário de Espaços Confinados NR-33: entrada de usuários, campanhas, locais, evidências fotográficas e GPS, checklist, avaliação de caracterização, dados técnicos, relatórios e consulta/exportação. Também registra evidências de execuções anteriores e limitações observadas.

O propósito é permitir que professor, banca avaliadora ou equipe técnica acompanhem uma demonstração coerente com o RFC e avaliem separadamente:

- **Previsto no RFC:** comportamento ou requisito especificado para o produto;
- **Implementado no código:** rota, interface ou regra existente na versão analisada;
- **Validado por testes:** comportamento demonstrado em uma execução identificada e com escopo definido;
- **Pendente ou reprovado:** requisito cuja aceitação integral não foi comprovada ou apresentou falha.

**Esta página não é o registro de uma nova execução em 23/11/2026.** Os cenários de demonstração são reproduzíveis, mas somente os testes anteriores identificados na seção 11 são apresentados como executados. Não são fornecidas capturas de tela, gravações ou registros de banco fictícios.

## 2. Visão do fluxo de negócio

O fluxo principal da seção 3.1 do RFC começa na criação da campanha e termina na geração do relatório. A implementação acrescenta autenticação multi-tenant, caracterização NR-33, dados técnicos e histórico de gerações em PDF.

```mermaid
flowchart TD
    A["Autenticar usuário"] --> B["Acessar painel / Dashboard"]
    B --> C["Criar ou selecionar campanha"]
    C --> D["Cadastrar local vinculado"]
    D --> E["Registrar fotografia e GPS"]
    E --> F["Preencher checklist NR-33"]
    F --> G["Caracterizar e avaliar critérios"]
    G --> H["Informar dados técnicos"]
    H --> I["Conferir dados e responsáveis"]
    I --> J["Gerar / consultar relatório PDF"]
    J --> K["Consultar histórico e exportar locais"]
    G -.->|Dados insuficientes| L["Manter pendência e completar respostas"]
    L --> F
```

*O desenho é um roteiro funcional, não prova de que a sequência completa tenha sido executada em uma única sessão de aceitação. A geração PDF existe no código, mas houve divergências funcionais nos arquivos analisados anteriormente.*

### 2.1 Atores e responsabilidades

| Ator | Participação típica | Observação de autorização |
| --- | --- | --- |
| **Administrador fundador do ambiente** | Gerencia ambiente, convites, usuários e consultas permitidas | Funções administrativas possuem controles específicos de perfil/fundador |
| **Engenheiro de Segurança** | Cria e acompanha levantamentos, preenche dados técnicos e gera relatórios autorizados | Acesso depende também do ambiente e da responsabilidade sobre a campanha |
| **Técnico de Segurança / Coordenador** | Executa etapas de levantamento conforme o perfil | O conjunto de ações não é idêntico entre os perfis |
| **Supervisor / Auditor / Visualizador** | Consulta informações autorizadas, conforme a matriz de capacidades | Nem todos podem criar, editar, exportar ou gerar PDFs |

O RFC original descrevia principalmente **Administrador** e **Engenheiro de Segurança**. O produto passou a oferecer **sete perfis** definidos em [`shared/permissoes.json`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/shared/permissoes.json). **Não confundir alteração de perfil com edição arbitrária de permissões individuais:** no endpoint de gerenciamento examinado, a alteração recebe o novo `perfil_acesso`.

## 3. Preparação de uma demonstração responsável

Antes de iniciar uma demonstração, recomenda-se confirmar, sem modificar dados reais de clientes:

| Item de preparação | Orientação |
| --- | --- |
| Ambiente | Usar laboratório ou homologação explicitamente autorizada, com dados de demonstração |
| Acesso | Abrir o endereço do sistema correspondente ao ambiente, com navegador compatível |
| Credenciais | Utilizar conta de teste válida; não publicar senhas, JWT ou credenciais do banco |
| Permissões | Confirmar o perfil e a campanha autorizada antes de editar ou gerar documentos |
| Conectividade | Executar o fluxo principal **com internet**; avaliar cenário offline em ensaio separado |
| Evidências | Registrar data, ambiente, versão do aplicativo, resultado esperado, observado e, quando possível, captura anonimizada |
| Banco e arquivos | Evitar exclusões em cascata, alterações de dados de produção ou geração massiva de documentos |
| Relatórios | Conferir o conteúdo do PDF além do sucesso do download e do tempo de resposta |

### 3.1 Roteiro de dados fictícios

Use exemplos **ilustrativos**, não identificadores já existentes no banco:

| Campo | Valor fictício para demonstração |
| --- | --- |
| Campanha | `DEMO-NR33-2026` |
| Empresa | `Empresa Exemplo — Ambiente de Testes` |
| Responsável descritivo | `Responsável de Demonstração` |
| Local | `Reservatório de Teste 01` |
| Setor | `Utilidades — Área de Testes` |
| Observações | `Dados sintéticos para demonstração acadêmica` |

*Não atribuir a esses nomes valor de evidência de execução: são sugestões para um futuro ensaio.*

## 4. Demonstração 01 — Login e acesso ao painel

**Relacionamento com o RFC:** RNF04 (autenticação), RF12-AC/RF13-AC (requisitos de controle de acesso, originalmente numerados em duplicidade no documento) e experiência do usuário.

**Caminho de interface:** `/login` → `/dashboard`.

**Roteiro:**

1. Entrar no formulário de login e informar uma conta de teste autorizada.
2. Confirmar que a autenticação retorna uma sessão e permite acesso ao Dashboard.
3. Acessar a navegação de campanhas e locais.
4. Em uma execução controlada separada, testar ausência de sessão e perfil sem autorização, sem expor o token.

**Comportamento esperado:** acesso concedido para usuário válido e ativo; rotas protegidas e operações incompatíveis com o perfil devem ser negadas pelo backend.

**Base implementada:** [`frontend/src/App.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/App.jsx), [`backend/src/routes/authRoutes.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/routes/authRoutes.js) e [`backend/src/middlewares/autenticacaoMiddleware.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/middlewares/autenticacaoMiddleware.js).

**Status da evidência:** fluxo presente no código; autenticação e isolamento possuem testes automatizados. A presente página **não apresenta gravação de uma sessão de login de banca**.

## 5. Demonstração 02 — Criar e acompanhar campanhas

**Relacionamento com o RFC:** RF01 (criar campanha), RF02 (definir responsável), RF09 (salvar informações).

**Caminho de interface:** `/campanhas`.

**Roteiro:**

1. Selecionar **Nova campanha**.
2. Preencher nome, empresa, responsável descritivo e campos exigidos.
3. Salvar e verificar se a campanha aparece na listagem autorizada.
4. Aplicar filtros, abrir a campanha e consultar os locais vinculados.
5. Quando permitido, demonstrar a mudança de status, respeitando as regras de negócio.

**Comportamento esperado:** persistência do registro na API/PostgreSQL, associação ao ambiente autenticado, consulta restrita e estados previstos pela implementação (`EM ANDAMENTO`, `CONCLUIDO` e `CANCELADA`).

```mermaid
flowchart LR
    A["Nova campanha"] --> B["Informar dados obrigatórios"]
    B --> C{"Dados e permissão válidos?"}
    C -->|Não| D["Exibir erro; corrigir ou solicitar acesso"]
    D --> B
    C -->|Sim| E["Salvar no ambiente autorizado"]
    E --> F["Consultar campanha e seus locais"]
```

**Base implementada:** [`frontend/src/pages/Campanhas.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/Campanhas.jsx) e [`backend/src/routes/campanhaRoutes.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/routes/campanhaRoutes.js).

**Limite:** o campo `responsavel` da campanha é descritivo; a titularidade usada na autorização é tratada pelo registro e pela identidade autenticada. Não demonstrar transferência automática de responsabilidade como se fosse funcionalidade confirmada.

## 6. Demonstração 03 — Cadastrar local e consultar o inventário

**Relacionamento com o RFC:** RF03, RF04, RF10, RF11; RN04 (dados mínimos).

**Caminhos:** `/campanhas/:idCampanha/locais`, `/locais` e `/locais/:idLocal/inventario`.

**Roteiro:**

1. Na campanha autorizada, clicar em **Novo local**.
2. Informar nome, setor e demais campos necessários, incluindo associação à campanha.
3. Salvar e verificar a linha correspondente na tabela de locais.
4. Abrir **Inventário** e inspecionar as seções checklist, dados técnicos, evidências e relatório.
5. Demonstrar busca, filtros de campanha, situação e classificação na listagem.

**Comportamento esperado:** o local permanece associado a uma campanha; a consulta exibe apenas registros autorizados. A interface distingue situação `ATIVO`/`INATIVO` e uma indicação de **Espaço Confinado?**, inclusive casos não avaliados.

**Base implementada:** [`frontend/src/pages/Locais.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/Locais.jsx), [`frontend/src/pages/InventarioLocal.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/InventarioLocal.jsx) e [`backend/src/routes/localRoutes.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/routes/localRoutes.js).

## 7. Demonstração 04 — Fotografia, evidência e GPS

**Relacionamento com o RFC:** RF05, RF07, RN05; RNF06/RNF07 (uso em dispositivos móveis).

**Caminho:** `/locais/:idLocal/evidencias`.

**Roteiro:**

1. Abrir as evidências de um local autorizado.
2. Selecionar ou capturar uma fotografia permitida.
3. Acionar a obtenção de localização, quando o dispositivo oferecer GPS e o usuário consentir.
4. Conferir latitude, longitude, origem, precisão e data de captura; alternativamente, informar coordenadas válidas manualmente ou enviar sem GPS quando aplicável.
5. Enviar o arquivo **com conexão ativa** e confirmar a associação ao local.
6. Verificar na consulta e, quando apropriado, no PDF autorizado a disponibilidade da descrição e dos metadados GPS.

```mermaid
flowchart TD
    A["Abrir evidências do local"] --> B["Selecionar foto/documento"]
    B --> C{"Deseja registrar localização?"}
    C -->|Sim| D["Solicitar Geolocation API"]
    D --> E{"Localização disponível e permitida?"}
    E -->|Sim| F["Anexar latitude, longitude, origem e precisão"]
    E -->|Não| G["Informar manualmente ou prosseguir sem GPS"]
    C -->|Não| G
    F --> H["Enviar com internet e permissão"]
    G --> H
    H --> I["Consultar evidência autorizada"]
```

**Base implementada:** [`frontend/src/pages/EvidenciasLocal.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/EvidenciasLocal.jsx), [`frontend/src/services/api.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/api.js), [`backend/src/middlewares/uploadEvidenciaMiddleware.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/middlewares/uploadEvidenciaMiddleware.js) e migration [`019_gps_evidencias.sql`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/019_gps_evidencias.sql).

**Evidência prévia conhecida:** captura de GPS foi validada anteriormente em iPhone/Safari durante testes do projeto. Isso **não comprova coleta offline** nem equivale à execução de uma nova sessão de demonstração nesta data. Os uploads podem depender de permissões e limitações de arquivo.

## 8. Demonstração 05 — Checklist e caracterização NR-33

**Relacionamento com o RFC:** RF06, RF08, RF14; RN01, RN02, RN03, RN06, RN10.

**Caminho:** `/locais/:idLocal/checklist`.

**Roteiro:**

1. Abrir o checklist do local autorizado.
2. Preencher os critérios de identificação e as respostas técnicas exigidas.
3. Informar, conforme o caso, campos de **Caracterização do Espaço Confinado** (identificação, volume, aberturas, acessos, geometria, utilização/produto e perigos).
4. Completar a avaliação de atmosfera e sinalização, se apresentada pela interface.
5. Salvar e observar a avaliação retornada, sem presumir resultado positivo quando existirem campos pendentes.
6. Demonstrar a conclusão do checklist apenas quando o sistema habilitar a operação.

**Diferença em relação ao RFC:** a proposta original descrevia os critérios de classificação de forma mais simples. A implementação traz avaliação NR-33 mais detalhada, com uma **hipótese geral e uma avaliação específica**, além da possibilidade de estado **PENDENTE**. Não reduzir o estado a uma etiqueta “Sim/Não” quando houver respostas insuficientes.

**Comportamento esperado:** respostas válidas são persistidas e avaliadas conforme as regras da aplicação; status pode permanecer `PENDENTE` até condições de conclusão. A impossibilidade de salvar offline deve ser demonstrada como limitação, não como sucesso.

**Base implementada:** [`frontend/src/pages/ChecklistLocal.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/ChecklistLocal.jsx), [`frontend/src/services/camposNr33.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/camposNr33.js), [`backend/src/routes/checklistRoutes.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/routes/checklistRoutes.js), migrations [`025`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/025_caracterizacao_checklist_nr33.sql) e [`026`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/026_criterios_atmosfera_sinalizacao_nr33.sql).

## 9. Demonstração 06 — Dados técnicos e relatório PDF

**Relacionamento com o RFC:** RF09, RF11, RF12 (PDF), RF13 (consolidação de campanha), RF15 e RN09/RN11 (responsabilidade técnica e condições de geração).

**Caminhos:** `/locais/:idLocal/dados-tecnicos`, `/locais/:idLocal/responsaveis`, `/locais/:idLocal/relatorio` e `/relatorios`.

**Roteiro de dados técnicos:**

1. Completar os campos disponibilizados na seção de dados técnicos do local.
2. Salvar, retornar ao inventário e verificar o estado registrado.
3. Consultar a identificação do responsável técnico, CREA e ART quando houver campos e dados apropriados.

**Roteiro de PDF:**

1. Abrir a tela de relatório do local autorizado.
2. Conferir o registro e acionar **Gerar PDF** quando a ação estiver habilitada para o perfil.
3. Abrir a geração disponível e conferir suas seções de identificação, campanha, local, checklist, dados técnicos e evidências.
4. Verificar o **status do documento, data de emissão, referências técnicas e integridade dos dados**, não apenas a existência do arquivo.
5. Se houver histórico de gerações, verificar idioma, disponibilidade e visualização autorizada de uma geração anterior.

```mermaid
flowchart TD
    A["Dados técnicos e relatório disponíveis"] --> B["Solicitar geração PDF"]
    B --> C["Backend verifica identidade, ambiente e autorização"]
    C --> D{"Geração autorizada e processada?"}
    D -->|Não| E["Informar falha; não declarar relatório emitido"]
    D -->|Sim| F["Obter geração do documento"]
    F --> G["Conferir status, data e conteúdo do PDF"]
    G --> H{"Documento correto?"}
    H -->|Sim| I["Registrar aceite funcional do cenário"]
    H -->|Não| J["Registrar defeito e evidência"]
```

**Base implementada:** [`frontend/src/pages/RelatorioLocal.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/RelatorioLocal.jsx), [`backend/src/routes/relatorioRoutes.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/routes/relatorioRoutes.js), [`backend/src/services/pdfService.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/services/pdfService.js) e [`backend/database/028_geracoes_pdf_idioma.sql`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/028_geracoes_pdf_idioma.sql).

**Ressalva de aceite:** em ensaios locais sintéticos já documentados, **60 de 60** medições de geração/disponibilidade ficaram abaixo de **5 segundos** (máximo **1.017,53 ms**), mas documentos avaliados exibiram **`RASCUNHO`** e **não apresentaram data de emissão**. O desempenho medido não valida automaticamente o conteúdo nem comprova a confirmação eletrônica exigida no RFC. Também **não se deve declarar o relatório consolidado da campanha integralmente homologado** apenas porque existem relatórios por local e listagens.

## 10. Demonstração 07 — Consulta, indicadores e exportação

**Relacionamento com o RFC:** RF10, RF11, RF13 e persona de acompanhamento gerencial.

**Caminhos:** `/dashboard`, `/campanhas`, `/locais`, `/relatorios`.

**Roteiro:**

1. Exibir os indicadores do Dashboard e explicar quais registros entram em cada contagem.
2. Pesquisar uma campanha e conferir seus locais.
3. Na tela de locais, aplicar filtros por campanha, situação e classificação.
4. Quando o perfil permitir, selecionar **Exportar Excel** e conferir o arquivo `.xlsx` com dados **autorizados**.
5. Consultar os relatórios disponíveis e registrar a diferença entre disponibilidade de listagem e qualidade do PDF.

**Base implementada:** [`frontend/src/pages/Dashboard.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/Dashboard.jsx), [`frontend/src/pages/Locais.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/Locais.jsx), [`frontend/src/services/api.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/api.js).

**Observação:** a exportação implementada na tela é de **locais autorizados**, não uma prova de exportação consolidada do inventário completo de todos os locais da campanha no formato previsto no RFC.

## 11. Demonstrações excepcionais e evidências já registradas

### 11.1 Teste real em dispositivo móvel — funcionamento offline

**Cenário:** cadastro de campanha no **iPhone/Safari**, com a conexão desligada pelo **Modo Avião**, em **23/11/2026**.

**Resultado observado e informado nos testes anteriores:** ao tentar cadastrar campanha sem internet, a operação falhou por conexão; os dados não foram preservados em armazenamento local durável e precisaram ser informados novamente após recuperar a conectividade.

**Conclusão do cenário:** **reprovado** para o comportamento offline previsto em **RNF03** e no fluxo alternativo 2 do RFC. O frontend também possui tratamento explícito que impede salvar checklist offline e informa que **nenhuma operação foi colocada em fila**. As rotas de sincronização existentes no servidor não comprovam integração com uma fila durável no navegador.

Fonte técnica: [`frontend/src/services/camposNr33.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/camposNr33.js) e [PWA e Funcionamento Offline](PWA-e-Funcionamento-Offline).

### 11.2 Ensaios sintéticos de requisitos e desempenho

Resultados já consolidados nas páginas [RFC e Requisitos](RFC-e-Requisitos) e [Testes, TDD e Qualidade](Testes-TDD-e-Qualidade):

| Ensaio | Ambiente e amostra | Resultado relatado | Limitação explícita |
| --- | --- | --- | --- |
| Completude de inventário | Laboratório isolado; 72 inventários sintéticos | **72/72** registros completos (**100%**) | Não corresponde à avaliação com usuários reais |
| Tempo de resposta | API local; 180 medições | **180/180** abaixo de 2 s; máximo **276,28 ms** | Não demonstra desempenho de rede em produção nem sob carga concorrente |
| Geração/disponibilidade do PDF | Laboratório isolado; 60 medições | **60/60** abaixo de 5 s; máximo **1.017,53 ms** | Conteúdo de PDFs examinado com status `RASCUNHO` e data de emissão ausente |
| Persistência offline | iPhone em Modo Avião | **Falhou** no cadastro de campanha | Não comprova funcionamento offline das funcionalidades críticas |

**Não somar amostras de ensaios distintos nem descrevê-las como uma única execução de ponta a ponta.** Os números não são métricas capturadas na AWS, nem indicadores de uso por equipes reais.

### 11.3 Evidência de automação no GitHub Actions

Em **22/11/2026**, a execução do [CI da `main` #45053002252](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45053002252), vinculada ao commit `df9f865`, encerrou com **quatro jobs aprovados** (Backend, Frontend, Segurança backend e Segurança frontend). Os logs dos testes selecionados registraram **313 testes backend** e **59 frontend** aprovados, **zero falhas** nas duas seleções.

Isso é **evidência de verificação automatizada do código**, **não** de que uma demonstração com usuário tenha navegado por todos os fluxos de ponta a ponta. A cobertura de linhas de **75,97% backend** e **30,31% frontend**, documentada em [COBERTURA-DE-TESTES.md](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/docs/testes/COBERTURA-DE-TESTES.md), pertence a uma **auditoria em cópia isolada de 17/11/2026**, e não ao CI mencionado.

### 11.4 Implantação e ambiente de homologação AWS

O [workflow CD #45083221155](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45083221155) de 22/11/2026 concluiu a promoção de homologação com sucesso. A **release promovida** corresponde ao pacote previamente preparado para o commit `cbe7ee2e3963474ac66c8c15de08eec630c0dafb`; `df9f865` foi o commit de controle da execução do pipeline. Mais detalhes em [CI/CD e Implantação AWS](CI-CD-e-Implantacao-AWS).

A aprovação do pipeline **não equivale a um teste funcional completo após o deploy** e não deve ser usada como prova de homologação de todos os fluxos.

## 12. Matriz de demonstração e rastreabilidade

| ID | Fluxo demonstrável | RFC | Evidência disponível | Situação documentável |
| --- | --- | --- | --- | --- |
| DEM-01 | Login, sessão e Dashboard | RNF04; RF12-AC | Interface/API e testes de autenticação | **Implementado; demonstração dirigida pendente de registro** |
| DEM-02 | Cadastro/listagem de campanha | RF01, RF02, RF09 | Interface/API; testes de campanhas | **Implementado; execução de banca pendente** |
| DEM-03 | Cadastro, consulta e filtros de locais | RF03, RF04, RF10, RF11 | Interface/API e testes de locais | **Implementado; execução de banca pendente** |
| DEM-04 | Foto, evidência e GPS | RF05, RF07; RN05 | Código e validação prévia de GPS em iPhone | **Recursos implementados; repetir ensaio integral em homologação** |
| DEM-05 | Checklist e caracterização | RF06, RF08, RF14 | Interface/API e testes específicos NR-33 | **Implementado; aceite funcional integral não documentado aqui** |
| DEM-06 | Dados técnicos e relatório PDF | RF12, RF15; RN09, RN11 | API/PDFKit; desempenho local | **Parcial: divergências de conteúdo identificadas** |
| DEM-07 | Dashboard e exportação Excel | RF10, RF11, RF13 | Interface/exportação de locais; testes | **Implementado para locais; consolidação de campanha exige validação específica** |
| DEM-08 | Operar sem internet e sincronizar | RNF03; fluxo alternativo 2 | Ensaio em iPhone e exame do frontend | **Reprovado no cadastro de campanha; sem fila offline comprovada** |
| DEM-09 | Restrição de acesso entre ambientes | RF12-AC, RF13-AC; RNF05 | Código multi-tenant e testes de autorização | **Controles testados; avaliação de campo/produção separada** |
| DEM-10 | Pipeline automatizado e implantação | RNF01, RNF02 e suporte operacional | CI/CD do GitHub Actions | **Pipelines aprovados; não substituem aceite funcional** |

**Legenda:** “Implementado” significa presença de recursos no código referenciado; “parcial/reprovado” identifica desvio dos requisitos ou dos testes conhecidos. A matriz **não afirma 10 demonstrações executadas presencialmente**.

## 13. Como anexar evidências de execução na Wiki

O repositório contém código e testes; esta página **não incorpora imagens ou vídeos que não tenham sido identificados e verificados**. Para produzir documentação auditável da apresentação, pode-se criar um registro por caso de demonstração:

| Campo | Conteúdo a registrar após a execução |
| --- | --- |
| Identificador | Ex.: `DEM-03` |
| Data e horário | Data da execução real, com fuso horário |
| Ambiente | Local, laboratório ou homologação AWS |
| Versão | SHA da release realmente executada, e não apenas SHA do workflow |
| Perfil | Perfil funcional utilizado, sem divulgar identidade pessoal |
| Pré-condições | Conta autorizada, campanha fictícia, conexão e dispositivo |
| Ações realizadas | Passos efetivamente executados |
| Resultado esperado | Critério de aceitação derivado do RFC |
| Resultado observado | Mensagem, estado persistido, arquivo obtido ou erro |
| Veredito | Aprovado, reprovado, bloqueado ou não executado |
| Evidência | URL estável do vídeo/print anonimizado, log ou teste correspondente |
| Observações | Anomalias, limitações e ação corretiva, quando aplicável |

### 13.1 Capturas sugeridas, ainda não anexadas

Para uma apresentação documentada, registrar **apenas após execução real**: tela de login e dashboard sem dados pessoais; listagem de campanhas; formulário e lista de locais; foto com GPS autorizado e dados anonimizados; checklist com resultado; dados técnicos; relatório PDF aberto; exportação `.xlsx`; mensagem de falha offline; e, separadamente, histórico de execuções do GitHub Actions.

**Publicação segura:** inserir as imagens em um local acessível pelo GitHub e apontar para URLs ou caminhos de repositório efetivamente publicados. Não usar links locais temporários, caminhos `C:\...`, capturas com JWT/senhas, coordenadas de locais reais ou dados pessoais. Evitar links quebrados como ocorreu com diagramas não hospedados na Wiki de arquitetura.

## 14. Critérios de aceite para uma demonstração ponta a ponta

Uma execução integral do inventário deve evidenciar, na **mesma campanha e no mesmo ambiente de teste**, a criação do local, registro de dados e evidências, checklist avaliado, dados técnicos, relatório conferido, consulta posterior e segregação por perfil. O critério não é simplesmente receber respostas HTTP 200: deve existir correspondência entre o que foi cadastrado, o que foi recuperado e o que o documento final apresenta.

As principais pendências a demonstrar ou corrigir antes de alegar atendimento total ao RFC são:

1. **Persistência offline no navegador e sincronização posterior** — não atendida nos testes descritos.
2. **Correção do status e da data de emissão dos PDFs** — divergência nos documentos analisados; exige nova comparação após correção.
3. **Confirmação eletrônica da responsabilidade técnica** anterior ao relatório final — exigência de RF15/RN11 sem evidência de aceite integral nesta documentação.
4. **Relatório consolidado de campanha** — requer demonstração própria, distinta do PDF por local e da exportação de locais.
5. **Repetição de validação em homologação AWS** — os resultados locais e os jobs de CI/CD não substituem uma demonstração funcional da release implantada.

## 15. Fontes, rastreabilidade e navegação

### RFC e fontes oficiais do repositório

- **RFC assinado — Inventário Espaço Confinado**, de 23/03/2026, seções 2–4; arquivo acadêmico do projeto.
- [Código-fonte do frontend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/frontend/src)
- [Rotas e implementação do backend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/src)
- [Matriz de capacidades e perfis](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/shared/permissoes.json)
- [Testes automatizados do backend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/tests)
- [Testes automatizados do frontend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/frontend/tests)
- [Documentação de cobertura de testes](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/docs/testes/COBERTURA-DE-TESTES.md)
- [GitHub Actions — CI da main](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45053002252)
- [GitHub Actions — CD de homologação](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45083221155)

### Páginas complementares da Wiki

- [RFC e Requisitos](RFC-e-Requisitos) — requisitos, regras e KPIs.
- [Casos de Uso e Fluxos](Casos-de-Uso-e-Fluxos) — fluxos, exceções e regras por caso de uso.
- [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias) — componentes e decisões arquiteturais.
- [Banco de Dados e Multi-Tenant](Banco-de-Dados-e-Multi-Tenant) — relacionamentos e isolamento.
- [PWA e Funcionamento Offline](PWA-e-Funcionamento-Offline) — armazenamento, GPS e limite de sincronização offline.
- [Segurança e Controle de Acesso](Seguranca-e-Controle-de-Acesso) — JWT, perfis e autorização.
- [Testes, TDD e Qualidade](Testes-TDD-e-Qualidade) — automação, cobertura e ensaios.
- [CI/CD e Implantação AWS](CI-CD-e-Implantacao-AWS) — histórico de implantação e revisão da release.
- [Observabilidade e Monitoramento](Observabilidade-e-Monitoramento) — métricas e verificação operacional.

---

**Conclusão:** o projeto contém os módulos necessários para demonstrar grande parte do fluxo de inventário descrito no RFC. A apresentação acadêmica deve ser acompanhada de **evidências reais por cenário** e registrar explicitamente as limitações já verificadas, especialmente offline e conteúdo PDF. A presente página fornece um roteiro e consolida evidências históricas disponíveis, **sem simular a execução de uma demonstração nova**.
