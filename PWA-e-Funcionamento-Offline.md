# PWA e Funcionamento Offline — Inventário de Espaços Confinados NR-33

> **Documentação acadêmica e técnica.** Fonte principal: RFC assinado, versão 1.0, de 23/03/2026, especialmente os requisitos de uso móvel, geolocalização, armazenamento local e sincronização. Avaliação da implementação: repositório [`BrunoLuisPereira/Inventario-Espaco-ConfinadoNR`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR), commit [`df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5), integrado à `main` em 22/11/2026. Resultados dos testes consolidados até **23/11/2026**.
>
> **Critério de leitura:** “previsto no RFC” não é sinônimo de “implementado e validado”. A existência do nome PWA no projeto e das rotas de sincronização no backend **não comprova** instalação independente ou funcionamento offline integral.

## 1. Objetivo e contexto

O **Inventário de Espaços Confinados NR-33** foi concebido como uma aplicação web progressiva (*Progressive Web App — PWA*) voltada a inspeções de Segurança do Trabalho em computadores, smartphones e tablets. O RFC prevê que profissionais possam registrar e consultar informações em áreas industriais com conectividade limitada e, posteriormente, sincronizar os dados com o servidor.

Na implementação consultada, existe uma **interface web React/Vite responsiva**, acessada por navegador e conectada a uma **API REST Node.js/Express**, com persistência central em **PostgreSQL 17** na homologação AWS. A utilização no navegador móvel e a captura de GPS fazem parte do sistema; a persistência durável do inventário sem internet e a sincronização automática do dispositivo **não foram comprovadas e falharam no cenário prático testado**.

Esta página detalha exclusivamente o canal móvel, geolocalização e estratégia offline. Para não duplicar ou contradizer a documentação, a arquitetura geral está em [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias), o processo de negócio em [Casos de Uso e Fluxos](Casos-de-Uso-e-Fluxos) e o protocolo de banco em [Banco de Dados e Multi-Tenant](Banco-de-Dados-e-Multi-Tenant).

## 2. Requisitos do RFC relacionados à PWA

| Tema | Requisito previsto | Situação verificada em 23/11/2026 |
| --- | --- | --- |
| Uso web e móvel | Interface acessível em smartphones, tablets e computadores | **Implementação de interface web responsiva**; teste móvel realizado no iPhone |
| RNF03 — offline | Cadastrar, consultar e editar dados críticos sem internet; sincronizar após reconectar | **Não atendido no fluxo de campanha testado**, e checklist bloqueia salvamento offline |
| Armazenamento no dispositivo | Dados do inventário persistidos localmente com **IndexedDB** | **Não identificado** para operações reais no frontend analisado |
| Fila de sincronização | Operações pendentes identificadas por origem, versão e estado | **Protocolo servidor presente**; fila local durável integrada não comprovada |
| Resolução de conflitos | Impedir sobrescrita silenciosa e permitir decisão auditável | **Recursos no servidor**; experiência ponta a ponta no dispositivo não validada |
| GPS | Capturar coordenadas do local/evidência mediante permissão do navegador | **Implementado** e já testado em dispositivo móvel; depende das condições de acesso ao serviço |
| Fotos e evidências | Capturar/enviar imagens e registrar dados associados | **Implementado no fluxo conectado**; persistência fotográfica offline não comprovada |
| Relatórios | Gerar PDF técnico consolidado | **Geração no backend**; requer acesso ao servidor; conteúdo ainda tem ressalvas funcionais documentadas |

O requisito de **100% das funcionalidades críticas offline** é uma **meta do RFC**, não um resultado alcançado. O RNF03 permanece não atendido nos fluxos examinados.

## 3. Recursos web e situação da PWA

### 3.1 Camada de interface

O cliente utiliza **React 19, Vite 8, React Router 7 e CSS próprio**, com páginas para campanhas, locais, inventário, checklist NR-33, dados técnicos, evidências e relatórios. A comunicação com a API ocorre por requisições `fetch` usando `/api`, com autenticação de sessão e verificações de permissões.

O sistema foi utilizado no navegador do iPhone no endereço [inventarionr33.com.br](https://inventarionr33.com.br), o que demonstra **acesso web móvel** no cenário observado, mas não confirma instalação PWA independente nem disponibilidade do aplicativo sem conexão.

### 3.2 Instalação, Service Worker e cache

Nos arquivos analisados do frontend não foram identificados **Service Worker registrado**, **manifesto de aplicação web** (`manifest.webmanifest` ou equivalente), **Workbox**, **IndexedDB** ou **estratégia de cache/offline** para o fluxo real de dados. Em particular, `frontend/public/` contém recursos de ícones, mas não um manifesto identificado; `frontend/index.html` não declara manifesto, e `frontend/src/main.jsx` não registra Service Worker.

Consequentemente, **não é correto declarar como validada** uma instalação PWA com comportamento autônomo, cache de navegação ou abertura garantida sem internet. O projeto **se propõe a ser PWA**, mas essa parte do contrato precisa de implementação e validação específicas.

> **Nota técnica:** a opção de criar atalho de um site na tela inicial de um celular, quando oferecida pelo navegador, não comprova por si só Service Worker, cache de aplicação ou sincronização offline.

## 4. Armazenamento local — proposta versus implementação

### 4.1 Proposta no RFC

O RFC prevê **IndexedDB** para guardar registros estruturados gerados ou modificados sem conexão, vinculados ao usuário e ao ambiente, preservando identificadores, versões e estado de envio. Os dados deveriam continuar disponíveis após fechar e reabrir a aplicação e ser sincronizados quando a conexão voltasse.

Na proposta, uma operação pendente deve ser durável, rastreável e não pode ser considerada concluída até receber confirmação do servidor.

### 4.2 O que o frontend realmente armazena

O arquivo [`frontend/src/services/sessao.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/sessao.js) emprega **`localStorage` para token e informações de sessão**, e `sessionStorage` no modo demonstração. Isso **não é** uma fila de campanhas, checklists, dados técnicos ou fotografias a enviar posteriormente.

O serviço [`frontend/src/services/http.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/http.js) encaminha operações diretamente ao servidor por `fetch` e, em falha de conexão, informa: **“Não foi possível conectar ao servidor. Verifique a conexão e tente novamente.”** Não há, nesse fluxo, confirmação de gravação de operação em uma base local durável.

O arquivo [`frontend/src/services/camposNr33.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/camposNr33.js) contém bloqueio explícito de gravação do checklist quando `navigator.onLine` é `false`, indicando que as respostas ficam no formulário, **sem serem colocadas em fila offline**.

### 4.3 Por que essa distinção importa

| Recurso | Onde existe | O que comprova |
| --- | --- | --- |
| `localStorage` de sessão | Navegador | Persistência limitada a dados de sessão; **não** inventários pendentes |
| PostgreSQL | Servidor | Persistência central após operação autorizada e recebida pela API |
| `sincronizacao` e `versao_entidade` | Banco/backend | Estruturas de versionamento e aplicação de operações no **servidor** |
| IndexedDB e outbox local | **Previstos no RFC** | Não localizados/validados nos fluxos do frontend analisados |
| Cache de navegação via Service Worker | **Previsto para comportamento PWA completo** | Não identificado na revisão do frontend |

## 5. GPS e registro de localização

O módulo de evidências utiliza a **Geolocation API do navegador** em [`frontend/src/pages/EvidenciasLocal.jsx`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/EvidenciasLocal.jsx). O frontend solicita a posição por `navigator.geolocation.getCurrentPosition`, verifica contexto seguro HTTPS e trata erros como permissão negada, indisponibilidade e tempo limite excedido.

Quando a captura ocorre, são preparados metadados como:

| Campo | Finalidade |
| --- | --- |
| `latitude` e `longitude` | Coordenadas da evidência |
| `precisao_gps` | Precisão informada pelo serviço do dispositivo |
| `origem_coordenadas` | Identificação da origem (`GPS` ou entrada manual conforme o fluxo) |
| `data_captura_gps` | Instante associado à leitura de localização |

As coordenadas são opcionais para determinados envios; o sistema permite tratar ausência de GPS e entradas manuais conforme validações. O backend persiste os metadados da evidência em PostgreSQL, enquanto o arquivo fotográfico é armazenado em área controlada do servidor. A migration [`019_gps_evidencias.sql`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/019_gps_evidencias.sql) define campos e regras de validação para essas informações.

**Evidência já registrada:** houve captura de localização em iPhone/Safari com precisão aproximada de **5 metros**, bem como validação de upload fotográfico com coordenadas persistidas. Esse resultado se refere à captura e ao envio **com conexão**, não ao armazenamento offline da fotografia ou do GPS para sincronização futura.

**Limite:** a precisão depende das condições do dispositivo e do ambiente; não deve ser tratada como precisão garantida em toda inspeção. A disponibilidade do GPS não implica disponibilidade de acesso à API ou ao PostgreSQL.

## 6. Sincronização no backend

A API monta o módulo `/api/sincronizacoes` em [`backend/src/routes/sincronizacaoRoutes.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/routes/sincronizacaoRoutes.js), com autenticação multi-tenant e autorização. O backend registra operações, consulta pendências/conflitos, processa operações individuais e oferece resolução de conflitos.

| Operação | Endpoint principal | Responsabilidade no servidor |
| --- | --- | --- |
| Registrar operação | `POST /api/sincronizacoes` | Gravar operação a processar; registro **não é aplicação imediata** |
| Consultar pendentes | `GET /api/sincronizacoes/pendentes` | Consultar fila autorizada |
| Consultar conflitos | `GET /api/sincronizacoes/conflitos` | Identificar divergências de versão |
| Processar operação | `POST /api/sincronizacoes/:id/processar` | Aplicar individualmente uma operação conforme regras e permissões |
| Resolver conflito | `PATCH /api/sincronizacoes/:id/resolver` | Registrar e aplicar decisão conforme contrato de resolução |

O protocolo de servidor contempla operações **CRIAR, ATUALIZAR e EXCLUIR** para **CAMPANHA, LOCAL, CHECKLIST_NR33 e DADOS_TECNICOS**. A entidade **EVIDENCIA** consta no vocabulário da fila, mas seu processamento de arquivo/evidência **não está implementado pelo mecanismo de sincronização**, conforme a documentação técnica do módulo. Não há processamento HTTP em lote nem atomicidade entre operações distintas.

O fluxo de sincronização do servidor preserva a identificação do ambiente (*tenant*) e exige autorização contextual; o versionamento e as regras de idempotência/concorrência procuram evitar reaplicação e sobrescrita indevida. Isso **não elimina** a necessidade de um cliente offline capaz de produzir, guardar e reenviar operações.

Referência detalhada: [`backend/docs/sincronizacao-multi-tenant.md`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/docs/sincronizacao-multi-tenant.md).

## 7. Estados de sincronização e conflitos

O RFC e as estruturas de servidor usam a seguinte distinção de estados:

| Estado | Interpretação |
| --- | --- |
| `PENDENTE` | Operação recebida/registrada, ainda não aplicada e confirmada como sincronizada |
| `SINCRONIZADO` | Processamento concluído e comprovado conforme contrato do backend |
| `CONFLITO` | Divergência entre versões/alterações que exige tratamento |
| `ERRO` | Falha de processamento ou situação que requer tratamento |

O RFC determina que conflitos **não sejam resolvidos automaticamente pela última gravação**. O comportamento esperado é comparar versões, preservar alterações em disputa e permitir decisão autorizada e auditável. No backend, há contratos para tratamento de conflito, mas **não foi validada uma interface de resolução ponta a ponta associada a alterações efetivamente capturadas offline no iPhone**.

Não se deve confundir esses estados com `PENDENTE`/`CONCLUIDO` do checklist: o primeiro grupo refere-se à **sincronização**, enquanto o segundo expressa o **andamento da avaliação NR-33**.

## 8. Fluxo offline previsto no RFC

O diagrama abaixo apresenta **o comportamento planejado**, e **não** uma funcionalidade já entregue:

```mermaid
flowchart TD
    A["Profissional em campo sem internet"] --> B["Preenche campanha, local, checklist e evidências"]
    B --> C["Persistência local em IndexedDB — prevista"]
    C --> D["Fila durável com identificadores, versão e estado — prevista"]
    D --> E["Conexão restabelecida"]
    E --> F["Envio pendente autenticado ao servidor — previsto"]
    F --> G{"API valida ambiente, autorização e versões"}
    G -->|"Aplicação confirmada"| H["Marcar como SINCRONIZADO"]
    G -->|"Versão divergente"| I["Registrar CONFLITO e solicitar resolução"]
    G -->|"Erro de processamento"| J["Manter operação para tratamento seguro"]
```

No estado **verificado** da aplicação, o frontend envia as solicitações à API e depende de conectividade para persistir o inventário. A existência do diagrama da proposta não deve ser usada como prova de implementação.

## 9. Evidências de testes e resultados

### 9.1 Teste prático no iPhone — 23/11/2026

| Item | Resultado observado |
| --- | --- |
| Dispositivo | iPhone com Safari |
| Endereço | `https://inventarionr33.com.br` |
| Conectividade | **Modo Avião ativado**, conforme confirmação do usuário |
| Cenário | Preenchimento e tentativa de cadastro de nova campanha |
| Mensagem | **“Não foi possível conectar ao servidor. Verifique a conexão e tente novamente.”** |
| Persistência da campanha sem internet | **Não confirmada; operação falhou** |
| Após reconexão | Foi necessário **cadastrar novamente a campanha** |
| Sincronização automática do registro original | **Não observada** |
| Resultado deste cenário | **Não atendido / reprovado** |

A falha foi observada **especificamente no cadastro de campanha**. Esse teste não demonstra que todas as funcionalidades offline falham, mas é suficiente para impedir afirmar que a meta de 100% das funcionalidades críticas offline foi cumprida.

### 9.2 Avaliação técnica do checklist e do protocolo

A leitura do frontend confirma o bloqueio de salvamento do checklist desconectado. Os testes de contrato da sincronização do servidor não equivalem a testes de persistência local no dispositivo; a auditoria reportou **29 verificações de contrato aprovadas** relacionadas ao comportamento existente, mas não demonstrou operação offline completa. O backend disponibiliza recursos de sincronização cuja efetividade ponta a ponta depende de um cliente que os utilize.

### 9.3 Situação consolidada

| Funcionalidade | Evidência disponível | Classificação |
| --- | --- | --- |
| Interface acessada no iPhone | Site aberto e formulário utilizado | **Comprovado no cenário observado** |
| GPS e envio de evidência conectados | Captura com precisão aproximada de 5 m; upload e coordenadas persistidas | **Validado no cenário testado** |
| Persistência local de campanha sem rede | Tentativa em Modo Avião, com mensagem de conexão e recadastro posterior | **Não atendido** |
| Salvamento offline do checklist | Bloqueio explícito no código | **Não atendido** |
| IndexedDB e fila durável no frontend | Não identificados na implementação analisada | **Não comprovado / lacuna de implementação** |
| Sincronização automática após reconectar | Não observada na campanha testada | **Não atendido no cenário** |
| Rotas e regras de sincronização do backend | Código e documentação de servidor | **Implementado no servidor; não valida cliente offline** |
| Instalação PWA, cache e abertura autônoma sem rede | Manifesto e Service Worker não identificados | **Não comprovado** |

**KPI offline do RFC:** meta de **100%** das funcionalidades críticas sem conexão; **resultado atual: meta não atingida no cenário de cadastro de campanha e no salvamento do checklist**.

## 10. Segurança, autorização e riscos em dispositivos

Os mecanismos de autenticação e isolamento organizacional descritos em [Banco de Dados e Multi-Tenant](Banco-de-Dados-e-Multi-Tenant) continuam aplicáveis quando houver sincronização: a API deve **revalidar usuário, ambiente e permissões** quando uma operação é reenviada. Um registro salvo anteriormente no dispositivo não pode dispensar essa verificação.

Uma implementação futura de IndexedDB também deverá considerar armazenamento de informações sensíveis em dispositivos compartilhados, logout, limpeza de sessão, política de retenção, criptografia quando aplicável e tratamento de uploads físicos. Essas medidas são **recomendações para a evolução**, não controles offline comprovados atualmente.

O GPS é obtido mediante consentimento/permissão do navegador. Coordenadas de inspeção devem ser tratadas conforme necessidade operacional, autorização do usuário e regras de proteção de dados.

## 11. Evolução necessária para atender ao RFC

Para transformar a proposta em uma PWA offline efetiva, são necessários implementação e testes específicos: **manifesto web**, **Service Worker/cache controlado**, **persistência IndexedDB dos registros e anexos aplicáveis**, **fila de operações durável**, **identificadores locais e controle de versões**, **sincronização após reconexão**, **tratamento de conflitos e falhas**, além de **verificação de integridade/autorização multi-tenant**. Cada operação deve ser considerada concluída somente após confirmação inequívoca da API.

A documentação do backend registra ainda uma restrição específica: **fotografias e PDFs não são processados pela fila de sincronização**, de modo que o transporte dos arquivos exige solução própria e validação de idempotência e segurança.

Esses itens constituem **trabalho futuro identificado**, não funcionalidades que a página declare prontas nem autorização para alterar o aplicativo ou o banco.

## 12. Rastreabilidade e consistência com as outras páginas

| Documento | Informação que deve permanecer igual nesta página |
| --- | --- |
| [RFC e Requisitos](RFC-e-Requisitos) | **RNF03 não implementado / offline não atendido**; IndexedDB e sincronização são exigências do RFC |
| [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias) | Cliente React/Vite + API Express + PostgreSQL; backend de sincronização não substitui persistência offline no navegador |
| [Casos de Uso e Fluxos](Casos-de-Uso-e-Fluxos) | **UC10 / fluxo alternativo sem internet** é uma proposta; campanha em iPhone/Modo Avião não foi salva e precisou ser recadastrada |
| [Banco de Dados e Multi-Tenant](Banco-de-Dados-e-Multi-Tenant) | Tabelas `sincronizacao` e `versao_entidade`, estados, versões e isolamento por ambiente são recursos do servidor |
| [Testes TDD e Qualidade](Testes-TDD-e-Qualidade) | Diferenciar testes de contrato/API e teste funcional real no dispositivo; nenhum deles sozinho comprova operação offline completa |

> **Ponto de revisão editorial:** o documento anterior **RFC e Requisitos** contém um item na matriz de rastreabilidade que rotula “Offline” como **Implementado**, embora seu RNF03 e o restante dos resultados apontem **não implementado/não atendido**. Para consistência acadêmica, esse item deve ser corrigido na publicação correspondente; esta página adota a **situação sustentada pelos testes**, sem alterar automaticamente a outra Wiki.

## 13. Referências de código e evidências

- [RFC e Requisitos — Wiki](RFC-e-Requisitos)
- [Arquitetura e Tecnologias — Wiki](Arquitetura-e-Tecnologias)
- [Casos de Uso e Fluxos — Wiki](Casos-de-Uso-e-Fluxos)
- [Banco de Dados e Multi-Tenant — Wiki](Banco-de-Dados-e-Multi-Tenant)
- [Frontend React](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/frontend/src)
- [Entrada do frontend (`main.jsx`)](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/main.jsx)
- [Sessão no navegador (`sessao.js`)](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/sessao.js)
- [Requisições à API (`http.js`)](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/http.js)
- [Bloqueio de checklist offline (`camposNr33.js`)](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/services/camposNr33.js)
- [Captura de GPS e evidências (`EvidenciasLocal.jsx`)](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/frontend/src/pages/EvidenciasLocal.jsx)
- [Campos GPS no banco (migration 019)](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/database/019_gps_evidencias.sql)
- [Rotas de sincronização do servidor](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/routes/sincronizacaoRoutes.js)
- [Contrato multi-tenant de sincronização](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/docs/sincronizacao-multi-tenant.md)

---

### Navegação

[← Banco de Dados e Multi-Tenant](Banco-de-Dados-e-Multi-Tenant) | [Segurança e Controle de Acesso →](Seguranca-e-Controle-de-Acesso)

*Inventário de Espaços Confinados NR-33 — Engenharia de Software — Católica SC.*
