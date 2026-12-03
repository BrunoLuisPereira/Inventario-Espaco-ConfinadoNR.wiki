# Observabilidade e Monitoramento — Inventário de Espaços Confinados NR-33

> **Documento acadêmico e técnico — referência: 23/11/2026.** Elaborado com base no RFC assinado (23/03/2026), nas páginas já produzidas para a Wiki e no código do repositório **Inventário de Espaços Confinados NR-33**, na revisão do commit [`df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5) de 22/11/2026. **Instrumentação presente no código, testes automatizados e monitoramento contínuo em operação são estados distintos.**

## 1. Objetivo e escopo

A observabilidade permite compreender o comportamento da **API Node.js/Express** do Inventário de Espaços Confinados NR-33: volume e duração das requisições, erros HTTP, concorrência e consumo de CPU e memória. Seu objetivo é auxiliar o diagnóstico e a validação dos requisitos não funcionais, sem registrar dados pessoais ou de inventários nas métricas.

A aplicação utiliza frontend React/Vite, backend Express e PostgreSQL, com ambiente de homologação na AWS EC2. O repositório contém instrumentação própria do backend e uma configuração **local** de **Prometheus e Grafana**. Não foi encontrada, nas evidências consultadas, comprovação de que essa pilha esteja coletando continuamente métricas **na EC2/AWS**. Esta página não confunde o ambiente de observabilidade local documentado com um serviço de monitoramento já implantado na nuvem.

Para detalhes da infraestrutura, consultar [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias) e [CI/CD e Implantação AWS](CI-CD-e-Implantacao-AWS). Para os testes e suas limitações, consultar [Testes, TDD e Qualidade](Testes-TDD-e-Qualidade).

## 2. Relação com o RFC e os indicadores de qualidade

| Referência | Objetivo do projeto | Como a observabilidade contribui | Estado da evidência |
| --- | --- | --- | --- |
| **RNF01 — Desempenho** | Resposta inferior a **2 segundos** nas principais operações | Histograma HTTP e percentis de latência | Instrumentação implementada; medição isolada de API descrita adiante |
| **RNF02 — Disponibilidade** | Acesso **24 horas por dia, 7 dias por semana**, exceto manutenção | Coleta recorrente e identificação de interrupções | Não há série histórica de disponibilidade 24×7 comprovada |
| **RNF04/RNF05 — Segurança** | Autenticação e proteção dos dados | Endpoint de métricas restrito, sem etiquetas com identidade | Controles presentes no código e cobertos por testes automatizados |
| **KPI de resposta da API** | Operações principais abaixo de 2 s | Mensurar duração de requisições e analisar tendências | Estudo pontual com **180/180** amostras aprovadas, máximo **276,28 ms**, em laboratório isolado |
| **KPI de PDF** | Geração inferior a **5 segundos** | Medição específica de geração e disponibilidade do arquivo | **60/60** medições locais aprovadas, máximo **1.017,53 ms**; correção de conteúdo pendente |

**Limite metodológico:** os números de 180/180 e 60/60 são resultados de **ensaios sintéticos locais** já documentados nas páginas [RFC e Requisitos](RFC-e-Requisitos) e [Testes, TDD e Qualidade](Testes-TDD-e-Qualidade). **Não são séries temporais do Prometheus**, nem comprovam desempenho sob carga real, disponibilidade 24×7 ou comportamento de todos os usuários.

## 3. Arquitetura da observabilidade

```mermaid
flowchart LR
    U["Usuário / navegador"] -->|HTTPS| N["Nginx / API NR-33"]
    N --> A["Express — middleware de métricas"]
    A --> M["Endpoint protegido /internal/metrics"]
    P["Prometheus — coleta a cada 15 s"] -->|GET com Bearer e origem autorizada| M
    P --> D[("Séries temporais")]
    G["Grafana — dashboard NR-33"] -->|Consultas PromQL| P
    A --> R["Rotas /api e serviços"]
    R --> DB[("PostgreSQL")]
```

*Diagrama lógico da configuração disponibilizada no repositório. As setas para Prometheus/Grafana ilustram **o fluxo pretendido quando os serviços estão iniciados**, não uma prova de implantação na AWS.*

### 3.1 Instrumentação da API

O arquivo [`backend/src/observabilidade/metricas.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/observabilidade/metricas.js) utiliza **`prom-client`** para registrar métricas HTTP e do processo Node.js. A função `instalarMetricas(app)` é chamada na inicialização da aplicação principal, em [`backend/src/app.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/app.js), e também na entrada de laboratório.

Quando `NR33_METRICS_ENABLED` não está configurado como `true`, o acesso a `/internal/metrics` retorna **404**. Assim, a presença do middleware não significa que a exportação esteja habilitada em todos os ambientes.

### 3.2 Prometheus

O arquivo [`infra/observabilidade/prometheus/prometheus.yml`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/prometheus/prometheus.yml) define:

- **Job:** `nr33-api`;
- **Endpoint:** `/internal/metrics`;
- **Intervalos de coleta e avaliação:** 15 segundos;
- **Timeout de coleta:** 10 segundos;
- **Autenticação:** Bearer por arquivo externo de segredo;
- **Alvos:** arquivo externo `targets.json`, sem endereço da aplicação fixado no código da configuração.

O Compose local fixa `prom/prometheus:v3.5.0`, expõe a interface somente em `127.0.0.1:9090` e configura retenção de **sete dias** em volume persistente do Docker. A documentação do projeto registra validação de configuração (`docker compose config`), **não a execução e coleta efetiva dos contêineres**.

### 3.3 Grafana

O arquivo [`infra/observabilidade/compose.yml`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/compose.yml) fixa `grafana/grafana:12.3.1`, com acesso local em `127.0.0.1:3002`. O cadastro público e a autenticação anônima são desabilitados; a senha administrativa vem de um arquivo de segredo externo.

O repositório inclui provisionamento automático da fonte de dados **Prometheus** (`uid: nr33-prometheus`) e do dashboard **“NR-33 — Observabilidade da API”**. Essas definições de configuração não comprovam a existência de dados históricos coletados.

### 3.4 Monitoramento da infraestrutura AWS — Amazon CloudWatch

A infraestrutura da aplicação hospedada na AWS EC2 conta com o monitoramento nativo do Amazon CloudWatch, permitindo acompanhar o desempenho e a utilização dos recursos computacionais do servidor.

As principais métricas monitoradas são:

- Utilização de CPU;
- Entrada e saída de dados na rede;
- Entrada e saída de pacotes de rede;
- Utilização e saldo de créditos de CPU;
- Requisições de metadados sem token.

O monitoramento auxilia na identificação de comportamentos anormais, na análise de desempenho e no acompanhamento operacional da infraestrutura em nuvem.

**Figura — Painel de monitoramento da instância EC2 no Amazon CloudWatch.**

*Fonte: AWS Management Console (2026).*

## 4. Catálogo das métricas implementadas

| Métrica | Tipo | O que mede |
| --- | --- | --- |
| `nr33_http_requests_total` | Counter | Total de requisições HTTP concluídas/interrompidas contabilizadas |
| `nr33_http_errors_total` | Counter | Respostas com status **4xx ou 5xx** |
| `nr33_http_request_duration_seconds` | Histogram | Duração das requisições em segundos |
| `nr33_http_requests_in_flight` | Gauge | Requisições simultâneas em andamento |
| `nr33_process_resident_memory_bytes` | Gauge | Memória residente (RSS) do processo Node.js |
| `nr33_process_heap_used_bytes` | Gauge | Heap JavaScript utilizado |
| `nr33_process_cpu_seconds_total` | Counter | Tempo acumulado de CPU do processo, em segundos |

Os buckets configurados para duração são **0,005; 0,01; 0,025; 0,05; 0,1; 0,25; 0,5; 1; 2,5; 5 e 10 segundos**. As etiquetas HTTP são limitadas a **`method`** e **`status_code`**. Requisições encerradas antes de uma resposta completa são contabilizadas com status sintético **499**, com liberação do gauge de requisições ativas.

**Importante:** a contagem de erros inclui respostas **4xx**, que podem decorrer de entradas inválidas, expiração de sessão ou falta de permissão, e não necessariamente de falhas internas da API. Para distinguir erros do servidor, recomenda-se filtrar a família **5xx** nas consultas.

## 5. Dashboard e consultas de acompanhamento

O arquivo [`infra/observabilidade/grafana/dashboards/nr33.json`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/grafana/dashboards/nr33.json) define oito painéis:

| Painel | Consulta ou origem | Interpretação |
| --- | --- | --- |
| Disponibilidade da coleta da API | `up{job="nr33-api"}` | **1** significa *scrape* bem-sucedido, não saúde do banco |
| Requisições por segundo | `rate(nr33_http_requests_total[...])` | Intensidade do tráfego HTTP |
| Erros HTTP por segundo | `rate(nr33_http_errors_total[...])` | Erros por código HTTP |
| Latência p50 e p95 | `histogram_quantile` sobre buckets | Mediana e 95º percentil estimados |
| Memória Node.js | RSS e heap em bytes | Consumo de memória do processo |
| CPU Node.js | `rate(nr33_process_cpu_seconds_total[...])` | CPU utilizada em unidades equivalentes a núcleos |
| Requisições simultâneas | `nr33_http_requests_in_flight` | Concorrência atual |
| Percentual de erros HTTP | Proporção entre erros e requisições | Participação de 4xx + 5xx no tráfego |

Exemplos de consultas PromQL úteis para diagnóstico (o dashboard contém suas próprias expressões e intervalo dinâmico):

```promql
# Coleta autenticada do alvo
up{job="nr33-api"}

# Requisições por segundo — últimos 5 minutos
sum(rate(nr33_http_requests_total{job="nr33-api"}[5m]))

# Taxa de respostas 5xx — últimos 5 minutos
sum(rate(nr33_http_errors_total{job="nr33-api",status_code=~"5.."}[5m]))

# Latência p95 estimada — últimos 5 minutos
histogram_quantile(0.95, sum by (le) (
  rate(nr33_http_request_duration_seconds_bucket{job="nr33-api"}[5m])
))
```

**Ressalva de interpretação:** o histograma agrega requisições monitoradas da API, não apresenta automaticamente a latência de cada operação de negócio ou o tempo de geração de um PDF de ponta a ponta. Para validar a meta de 2 s em rotas específicas, são necessárias medições direcionadas e/ou uma instrumentação adicional que não exponha caminhos sensíveis.

## 6. Proteção do endpoint e privacidade

O endpoint `/internal/metrics` adota os seguintes controles, observados no código e nos testes:

1. Ativação explícita por `NR33_METRICS_ENABLED=true`;
2. Token próprio carregado de arquivo externo na inicialização, **distinto do JWT da aplicação**;
3. Restrição de endereço remoto por `NR33_METRICS_ALLOWED_ADDRESSES`, com padrão `127.0.0.1,::1`;
4. Validação da credencial Bearer por comparação de digests com `timingSafeEqual`;
5. Coleta somente por `GET` após autorização;
6. Resposta com `Cache-Control: no-store`;
7. Exclusão das próprias requisições de métricas dos contadores HTTP;
8. Ausência de URL, query string, corpo, cabeçalhos, e-mails, nomes, tokens, IDs e identificadores de ambiente nas etiquetas.

A origem é verificada por `req.socket.remoteAddress`; **`X-Forwarded-For` não concede acesso** à coleta. Os testes incluem tentativa de acesso com credencial incorreta e origem não autorizada.

A exposição desse endpoint diretamente à Internet não é prevista. O README orienta a manter segredos fora do repositório e, para eventual implantação AWS, usar rede privada e controles específicos. **Não afirmar que TLS interno, IAM, Security Groups e rotação de segredos já foram validados em uma pilha Prometheus/Grafana na AWS.**

## 7. Saúde da aplicação e disponibilidade operacional

A API principal disponibiliza `GET /api/health`, que retorna uma resposta HTTP de sucesso quando o processo atende à requisição. Esse endpoint **não executa consulta de verificação do PostgreSQL** na implementação examinada.

É necessário distinguir três resultados:

| Sinal | O que comprova | O que não comprova |
| --- | --- | --- |
| `GET /api/health` responde 200 | O processo/rota HTTP respondeu no instante verificado | Integridade do banco, acesso a arquivos, funcionalidades de negócio ou operação 24×7 |
| `up{job="nr33-api"} = 1` | Prometheus conseguiu coletar o endpoint autenticado | Disponibilidade do PostgreSQL, geração de PDF, login ou navegação no frontend |
| Teste funcional de operação concluído | O fluxo testado funcionou naquele ambiente e instante | Ausência de falhas em outros fluxos, cargas, usuários ou períodos |

O **RNF02** prevê disponibilidade 24×7, exceto manutenção. Sem janela de observação, histórico do coletor, incidentes e definição formal de indisponibilidade, **não há base para calcular disponibilidade real ou afirmar o cumprimento do RNF02**.

## 8. Evidências de testes de observabilidade

A suíte [`backend/tests/observabilidade.test.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/tests/observabilidade.test.js) contém testes para a aplicação principal e para a entrada isolada de laboratório. Os cenários cobrem, entre outros:

- Registro único das métricas de processo e formato Prometheus;
- Independência entre registries de diferentes instâncias;
- Endpoint desabilitado por padrão;
- Autorização por credencial, origem e método HTTP;
- Recusa de endereço de origem não permitido mesmo com cabeçalho de proxy;
- Contadores HTTP, latência, erros, recursos e exclusão de dados sensíveis;
- Requisições concorrentes e retorno do gauge a zero;
- Falha fechada ao habilitar métricas com arquivo de segredo ausente.

A suíte utiliza servidores HTTP efêmeros em loopback e imports fechados, evitando acesso incidental ao banco. Ela valida **comportamentos do módulo e das aplicações instrumentadas**, não uma coleta persistente real do Prometheus, nem uma sessão do Grafana em produção.

O workflow de CI principal (`.github/workflows/ci.yml`) executa **testes selecionados** no backend e frontend. **`observabilidade.test.js` não consta da seleção atual do job Backend**, portanto sua existência não permite atribuir ao CI principal uma execução desse arquivo. O CI `main` de 22/11/2026 passou nos quatro jobs, conforme documentado na página [Testes, TDD e Qualidade](Testes-TDD-e-Qualidade).

## 9. Roteiro de validação operacional futura — sem alterações automáticas

Esta seção é um **procedimento de verificação**, não um relato de execução. Qualquer ativação, teste em servidor ou acesso a credenciais exige autorização e preparação do ambiente.

| Etapa | Verificação pretendida | Evidência a registrar |
| --- | --- | --- |
| 1. Configuração | Validar `compose.yml`, arquivos de alvos e segredos externos | Saída de `docker compose config --quiet` e inventário de versões, sem segredos |
| 2. Instrumentação | Garantir que a API iniciou com configuração explícita e credencial válida | Resultado de inicialização, sem token em logs |
| 3. Proteção | Confirmar 404 com métricas desabilitadas, 401 sem Bearer, 403 para origem proibida e 200 para coletor autorizado | Respostas HTTP controladas em ambiente isolado |
| 4. Coleta | Confirmar target `nr33-api` como `UP` durante coletas sucessivas | Registro da página Targets e timestamps |
| 5. Dashboard | Verificar datasource e os oito painéis, após gerar tráfego de teste autorizado | Captura datada de painéis com dados reais, sem dados pessoais |
| 6. Falhas | Verificar transição de `up`, erros 5xx e recuperação do alvo em ensaio seguro | Sequência temporal e observações de recuperação |
| 7. Desempenho | Comparar medições direcionadas da API com RNF01 | Distribuição, cenários, carga, ambiente e datas |
| 8. Persistência | Conferir retenção, volumes, reinício, acesso e eventual restauração | Teste documentado com logs e resultado |
| 9. AWS | Verificar rede privada, serviço, permissão, TLS e política de segredos antes de ativação | Checklist de implantação autorizado e revisão de infraestrutura |

**Não executar `docker compose up`, liberar portas, ativar métricas, modificar Security Groups ou instalar coletores na EC2 apenas para produzir a documentação.** A Wiki descreve a configuração existente; qualquer mudança operacional é uma atividade separada.

## 10. Métricas, KPIs e interpretação dos resultados

Os KPIs do RFC e as métricas de processo atendem a propósitos diferentes:

- **Métricas técnicas:** contadores de tráfego, erros, latência HTTP, concorrência, CPU e memória. Indicadas para diagnóstico e acompanhamento temporal quando o coletor está ativo.
- **KPIs funcionais:** completude de inventários, resposta das operações prioritárias, geração correta de relatórios, experiência offline e adoção pelas equipes. Exigem cenários, população e critérios de aceitação próprios.

Na investigação sintética local anteriormente documentada, o limite de resposta de 2 s foi atendido para **180/180 requisições sequenciais**, com máximo de **276,28 ms**. A geração/disponibilidade de PDF ficou abaixo de 5 s para **60/60 execuções**, com máximo de **1.017,53 ms**. Porém, os documentos avaliados ainda exibiam **“RASCUNHO”** e ausência de data de emissão — problemas funcionais que a métrica de tempo não detecta.

Da mesma forma, um dashboard com `up=1` não comprova a funcionalidade offline: o teste real no iPhone em modo avião falhou ao salvar uma campanha, conforme [PWA e Funcionamento Offline](PWA-e-Funcionamento-Offline).


## 11. Rastreabilidade com as demais páginas da Wiki

| Página | Relação com observabilidade |
| --- | --- |
| [RFC e Requisitos](RFC-e-Requisitos) | RNF01 (menos de 2 s), RNF02 (24×7) e KPIs de resposta e PDF |
| [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias) | API, Nginx, PostgreSQL e componentes de instrumentação |
| [Casos de Uso e Fluxos](Casos-de-Uso-e-Fluxos) | Operações de negócio a observar: campanhas, locais, checklist e relatórios |
| [Banco de Dados e Multi-Tenant](Banco-de-Dados-e-Multi-Tenant) | Persistência, isolamento e restrição de informações observáveis |
| [PWA e Funcionamento Offline](PWA-e-Funcionamento-Offline) | Limites do monitoramento de API para aferir operações sem conexão |
| [Segurança e Controle de Acesso](Seguranca-e-Controle-de-Acesso) | Proteção da coleta e ausência de dados sensíveis nas métricas |
| [Testes, TDD e Qualidade](Testes-TDD-e-Qualidade) | Testes de instrumentação, CI e distinção entre métricas e cobertura |
| [CI/CD e Implantação AWS](CI-CD-e-Implantacao-AWS) | Separação entre implementação no repositório e evidência de deploy |

## 12. Referências técnicas e evidências

- [Instrumentação HTTP e do processo — `metricas.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/observabilidade/metricas.js)
- [Aplicação Express — `app.js`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/src/app.js)
- [README de observabilidade](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/README.md)
- [Docker Compose local](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/compose.yml)
- [Configuração do Prometheus](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/prometheus/prometheus.yml)
- [Dashboard do Grafana](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/grafana/dashboards/nr33.json)
- [Provisionamento do datasource Grafana](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/grafana/provisioning/datasources/prometheus.yml)
- [Testes automatizados de observabilidade](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/backend/tests/observabilidade.test.js)
- [Workflow de CI](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/.github/workflows/ci.yml)
- [CI aprovado na `main`, execução #45053002252](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45053002252)

## 13. Conclusão

O projeto dispõe de **instrumentação técnica de observabilidade** para a API e de uma **pilha local de monitoramento preparada** com Prometheus e Grafana, incluindo sete métricas, configuração de coleta, dashboard com oito painéis e testes de comportamento e segurança do endpoint. Isso constitui uma base verificável para o acompanhamento operacional.

No entanto, **não foi demonstrado um monitoramento contínuo e ativo na AWS nem o cumprimento de disponibilidade 24×7**. A documentação separa intencionalmente implementação, testes isolados, preparação operacional e evidência de execução, para apresentar resultados acadêmicos rastreáveis sem extrapolar as provas disponíveis.

---

### Navegação

[← CI/CD e Implantação AWS](CI-CD-e-Implantacao-AWS) | [Demonstração dos Fluxos de Negócio →](Demonstracao-dos-Fluxos-de-Negocio)

*Inventário de Espaços Confinados NR-33 — Engenharia de Software — Católica SC.*
