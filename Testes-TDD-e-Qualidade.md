# Testes, TDD e Qualidade — Inventário de Espaços Confinados NR-33

> **Documento acadêmico e técnico — referência: 23/11/2026.** Fundamentado no RFC do projeto, na documentação e nos arquivos do repositório, nas medições registradas em `docs/testes/COBERTURA-DE-TESTES.md` (17/11/2026) e nos logs do GitHub Actions. Código de referência: [`df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5), `main` em 22/11/2026. **Aprovação automatizada, cobertura e validação funcional são evidências distintas.**

## 1. Objetivo e estratégia de qualidade

A estratégia de testes procura verificar o comportamento dos fluxos críticos do **Inventário de Espaços Confinados NR-33**: autenticação, perfis e autorização, isolamento entre ambientes (*multi-tenant*), criação de campanhas e locais, checklist e caracterização NR-33, dados técnicos, fotos/GPS, geração de PDF e sincronização. A proposta do RFC valoriza consistência dos registros, segurança, rastreabilidade, desempenho e uso em campo.

São empregadas verificações em diferentes níveis: testes de regras e serviços, contratos HTTP e componentes, simulações e laboratórios isolados, verificações estáticas, auditoria de dependências, build do frontend, integração contínua e testes funcionais direcionados. **Os resultados dependem de qual seleção, versão do código e ambiente foram efetivamente medidos.**

## 2. Tipos de testes presentes no projeto

| Tipo | Objetivo | Evidência no repositório ou nas medições |
| --- | --- | --- |
| Unitários | Verificar regras, funções e validadores isoladamente | `backend/tests/regrasCaracterizacaoNr33.test.js`, `backend/tests/adaptadorCamposNr33.test.js`, `frontend/tests/camposNr33.test.js` |
| Serviços e repositórios | Testar autorização, transações, contratos e comportamentos de persistência | Testes de campanhas, locais, checklist, usuários, relatórios e sincronização em `backend/tests/` |
| Integração controlada | Exercitar fluxos com dependências simuladas ou PostgreSQL descartável | Laboratórios e suítes específicas; não equivalem automaticamente a testes no banco AWS |
| Segurança e regressão | Proteger contra acesso indevido, falhas de sessão, alterações destrutivas e exposição de dados | Testes de isolamento multi-tenant, JWT, RBAC, uploads, recuperação de senha e arquivos PDF |
| Interface | Validar adaptadores, traduções, estado e componentes | `frontend/tests/`, inclusive testes de renderização estática nas medições de cobertura |
| Navegador e campo | Exercitar navegação, dispositivos, GPS e conectividade real | Scripts de verificação no frontend e teste manual no iPhone em 23/11/2026; não fazem todos parte do CI principal |
| Desempenho/KPIs | Comparar tempos de resposta e relatórios às metas do RFC | Medições locais controladas, descritas na página [RFC e Requisitos](RFC-e-Requisitos) |

A presença de um arquivo de teste demonstra que existe uma especificação automatizada, mas **não garante** que ela tenha sido executada no último CI. Os casos executados pelo workflow são explicitamente selecionados.

## 3. Organização da automação de testes

| Local | Organização e comandos encontrados |
| --- | --- |
| `backend/tests/` | Testes Node.js (`node:test`), incluindo validação de regras NR-33, autorização e integrações simuladas |
| `frontend/tests/` | Testes Node.js e verificações de funções/componentes da interface |
| `tests/cd/` | Testes em Python para componentes do processo de implantação |
| `backend/package.json` | `npm test` chama `node --test` |
| `frontend/package.json` | `npm test` chama `node --test`; `npm run lint` executa ESLint; `npm run build` executa Vite |
| `frontend/scripts/` | Comandos específicos de verificação de interface e navegador; dependem de preparação própria |

Exemplos de arquivos relevantes: [testes do backend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/tests), [testes do frontend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/frontend/tests) e [testes do CD](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/tests/cd).

## 4. TDD — Test-Driven Development

O **TDD** organiza o desenvolvimento em três momentos: escrever um teste que inicialmente falha (*Red*), implementar a menor alteração suficiente para fazê-lo passar (*Green*) e melhorar o código sem perder o comportamento validado (*Refactor*).

```mermaid
flowchart LR
    A["Red: definir comportamento e obter teste falhando"] --> B["Green: implementar a solução mínima"]
    B --> C["Refactor: melhorar estrutura mantendo testes verdes"]
    C --> A
```

No Inventário NR-33 existem testes automatizados, revisões incrementais e correções de regressão, práticas **compatíveis com desenvolvimento orientado por testes**. Contudo, o relatório de cobertura ressalva expressamente que **não é possível comprovar um ciclo histórico Red–Green–Refactor apenas pela existência dos testes ou por percentuais de cobertura**. Uma alegação formal de TDD praticado em determinada funcionalidade exigiria histórico de commits, PRs ou registros de execução que demonstrassem o teste falhando antes da implementação, passando após a correção e preservado no refactor.

Assim, esta Wiki descreve **a abordagem TDD como método e referência de qualidade**, sem afirmar que todos os módulos foram construídos com TDD comprovado.

## 5. Cobertura de testes — auditoria de 17/11/2026

A documentação oficial de cobertura registra medições instrumentadas com **Istanbul** e executadas em **cópia isolada do projeto**, usando `node:test` e seleções específicas. Os arquivos de produção não executados permaneceram no denominador, com zero linhas cobertas.

| Indicador | Backend | Frontend |
| --- | ---: | ---: |
| Linhas cobertas | 5.300 | 674 |
| Linhas instrumentáveis | 6.976 | 2.224 |
| Linhas não cobertas | 1.676 | 1.550 |
| **Cobertura de linhas** | **75,97%** | **30,31%** |
| Arquivos de produção contabilizados | 118 | 72 |
| Arquivos com execução registrada | 101 | 42 |
| Arquivos sem execução incluídos com zero | 17 | 30 |
| Arquivos de testes selecionados | 92 | 29 |
| Testes aprovados na seleção acumulada | **5.082** | **421** |
| Falhas e testes ignorados nas execuções incorporadas | **0** | **0** |

**Metas declaradas nessa auditoria:** backend ≥75%, frontend ≥25% e meta ampliada frontend ≥30% — todas alcançadas no escopo medido.

**Fórmula:** cobertura de linhas = (linhas instrumentáveis executadas ÷ total de linhas instrumentáveis) × 100.

**Limitações importantes:** a instrumentação foi executada em uma cópia isolada com alterações locais e testes auxiliares; os percentuais **não foram produzidos pelo CI da `main` nem comprovam a cobertura exata do commit `df9f865`**. O repositório não contém todos os auxiliares e artefatos necessários para reproduzir integralmente aquela medição. Cobertura de linhas também não é sinônimo de cobertura de decisões, regras, integrações ou requisitos.

Fonte: [COBERTURA-DE-TESTES.md](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/docs/testes/COBERTURA-DE-TESTES.md).

## 6. Integração contínua — GitHub Actions

O arquivo [`.github/workflows/ci.yml`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/.github/workflows/ci.yml) executa o CI em *pull requests* destinados à `main` e em *pushes* na própria `main`, com Node.js 24 em runners Ubuntu 24.04.

### 6.1 Jobs e verificações

| Job | Verificações automatizadas |
| --- | --- |
| **Backend** | `npm ci`, verificação sintática via `node --check` e testes selecionados de adaptador e caracterização NR-33 |
| **Frontend** | `npm ci`, ESLint, testes selecionados de auditoria CSV, campos NR-33 e indicadores do dashboard, mais `vite build` |
| **Segurança (backend)** | `npm audit --package-lock-only --ignore-scripts --audit-level=high` |
| **Segurança (frontend)** | Mesmo comando de auditoria das dependências de produção e desenvolvimento |

O workflow fixa versões de ações por SHA, utiliza instalação com lockfile e estabelece limites de duração. **Não executa toda a suíte disponível, não coleta a cobertura de linhas documentada na seção 5 e não implanta a aplicação.** A implantação é tratada na página [CI/CD e Implantação](CI-CD-e-Implantacao).

### 6.2 Execuções verificadas

| Evidência | Referência | Resultado |
| --- | --- | --- |
| CI de PR | [Execução #45051252906](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45051252906) | Quatro jobs aprovados |
| CI da `main` — 22/11/2026 | [Execução #45053002252](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45053002252) | Quatro jobs aprovados |
| Commit referenciado | [`df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5) | Código de referência da `main` |

Nos **logs do CI da `main`**, os dois jobs de testes selecionados registraram:

| Seleção | Testes | Aprovados | Falhas |
| --- | ---: | ---: | ---: |
| Backend | 313 | 313 | 0 |
| Frontend | 59 | 59 | 0 |
| **Total das duas seleções** | **372** | **372** | **0** |

Esses **372 testes** pertencem especificamente ao CI de 22/11/2026. **Não devem ser confundidos ou somados aos 5.082 + 421 testes da auditoria de cobertura**, que utilizaram outro ambiente, seleções e período.

## 7. Análise estática, dependências e build

| Controle | Evidência | Interpretação |
| --- | --- | --- |
| Sintaxe do backend | `node --check` em fontes, testes e scripts JS/CJS no CI | Aprovado na execução de 22/11 |
| Lint do frontend | `eslint .`, com regras recomendadas JavaScript, React Hooks e React Refresh | Aprovado na execução de 22/11 |
| Dependências | `npm audit` com nível `high` nos dois componentes | Jobs aprovados na execução de 22/11; é uma verificação de dependências, não auditoria completa de segurança |
| Compilação do frontend | `vite build` | Build aprovado na execução de 22/11 |
| Tamanho do bundle | Aviso do Vite de *chunk* acima de 500 kB após minificação | **Alerta de otimização**, sem reprovação do build |
| SonarCloud | [Relato de correção da PR #72](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/docs/cd/correcao-sonar-pr72.md) | Evidência histórica de análise; não é prova do Quality Gate atual da `main` |

A nota da PR #72 registra um Quality Gate **reprovado na análise histórica** do commit `5a43810d…` pela classificação E em segurança no código novo, apesar de outros indicadores aprovados; documenta também correções e testes direcionados. **Não se transfere esse resultado ao commit atual nem se presume que o Quality Gate atual esteja aprovado** sem consultar a execução correspondente.

Também não foi identificado no workflow de CI consultado um job geral de SonarCloud/CodeQL ou um limiar obrigatório de cobertura de linhas. Portanto, cobertura, lint, auditoria de dependências e resultados de analisadores externos devem ser relatados separadamente.

## 8. Testes de requisitos e KPIs do RFC

A avaliação de qualidade inclui requisitos funcionais e não funcionais definidos no RFC: completude dos registros, tempos de resposta, emissão de PDF e operação offline. Em laboratório local isolado, usando dados sintéticos, foram relatados:

| Indicador | Meta do RFC | Resultado observado | Limitação |
| --- | --- | --- | --- |
| Preenchimento completo | ≥90% | 72 de 72 inventários sintéticos completos (**100%**) | Não substitui validação com participantes humanos |
| Tempo de resposta | Menos de 2 s | 180 de 180 medições aprovadas; máximo **276,28 ms** | API local; não representa latência real de todos os usuários na AWS |
| Geração/disponibilidade de PDF | Menos de 5 s | 60 de 60 medições aprovadas; máximo **1.017,53 ms** | Desempenho aprovado, mas PDFs apresentaram conteúdo incorreto |
| Offline | 100% dos recursos críticos | Testes de contrato e ensaio no iPhone detectaram bloqueio de salvamento | **Meta não atingida** nos cenários testados |

**Falhas funcionais preservadas como evidência:** PDFs testados exibiram status **“RASCUNHO”** e não mostraram data de emissão. Em 23/11/2026, com iPhone em **Modo Avião**, o cadastro de campanha apresentou erro de conexão, não persistiu localmente e precisou ser repetido após reconexão. O protocolo de sincronização no backend não comprova uma fila offline funcional no frontend.

Os indicadores de redução de tempo de levantamento e adoção por equipe dependem de estudo com participantes; não foram declarados aprovados. Consulte [RFC e Requisitos](RFC-e-Requisitos) e [PWA e Funcionamento Offline](PWA-e-Funcionamento-Offline).

## 9. Testes de segurança e multi-tenant

Os testes do backend cobrem verificações relevantes a segurança e integridade:

- Identificação e revalidação de usuário/ambiente autenticado, JWT, estados de sessão e controle de tentativas de login.
- Permissões por perfil e capacidades declaradas em `shared/permissoes.json`.
- Isolamento entre ambientes nas consultas e gravações de campanhas, locais, checklists, evidências, dados técnicos, relatórios e sincronização.
- Autorização transacional, consistência de vínculos e cenários negativos de acesso cruzado.
- Validação de uploads, acesso autorizado a PDFs, integridade de arquivos e recuperação de senha.

Esses testes permitem afirmar que há **controles implementados e exercitados nos cenários cobertos**. Não constituem prova de ausência de vulnerabilidades, certificação de segurança ou conformidade integral à LGPD. A auditoria de dependências e os testes de autorização têm objetivos diferentes.

## 10. Pirâmide e integração das evidências

```mermaid
flowchart TB
    MAN["Campo e aceitação\nDispositivo real, fluxos críticos, requisitos"]
    INT["Integração e contratos\nHTTP, repositórios, transações, laboratórios"]
    UNI["Unidade e funções\nValidações, regras NR-33, componentes"]
    UNI --> INT --> MAN
    CI["CI: lint, sintaxe, testes selecionados, build e dependências"]
    CI -.-> UNI
    CI -.-> INT
```

A figura organiza os níveis de teste de forma conceitual. Não representa contagem nem percentual de testes em cada camada; os resultados exatos devem ser associados aos relatórios respectivos.

## 11. Qualidade e critérios de aceite

Um fluxo deve ser considerado validado apenas quando sua evidência é compatível com a exigência testada. Por exemplo: passar em teste unitário de regra NR-33 não prova uma inspeção completa no celular; um PDF gerado em menos de cinco segundos não prova que seu status ou data estão corretos; um CI aprovado não garante que todas as rotas foram testadas contra PostgreSQL real; e um protocolo de sincronização no servidor não comprova gravação offline no dispositivo.

O processo recomendado de registro inclui **requisito avaliado, ambiente, versão/commit, massa de dados, procedimento, resultado, limitações e evidência rastreável**. Falhas devem aparecer no relatório junto dos sucessos, sem serem convertidas em aprovação parcial não explicada.

## 12. Rastreabilidade com as outras páginas

| Página | Relação com testes e qualidade |
| --- | --- |
| [RFC e Requisitos](RFC-e-Requisitos) | Metas, critérios de aceite e KPIs |
| [Casos de Uso e Fluxos](Casos-de-Uso-e-Fluxos) | Cenários positivos, alternativos e erros |
| [Arquitetura e Tecnologias](Arquitetura-e-Tecnologias) | Componentes e fronteiras que orientam testes |
| [Banco de Dados e Multi-Tenant](Banco-de-Dados-e-Multi-Tenant) | Constraints, relacionamentos, isolamento e migrations |
| [PWA e Funcionamento Offline](PWA-e-Funcionamento-Offline) | GPS, conectividade e teste de campo reprovado |
| [Segurança e Controle de Acesso](Seguranca-e-Controle-de-Acesso) | JWT, RBAC, autorização e proteção de dados |
| [CI/CD e Implantação](CI-CD-e-Implantacao) | Integração contínua e publicação controlada |

## 13. Limitações e próximos critérios de verificação

1. **Cobertura atual da `main`:** a medição publicada em 17/11 pertence a uma cópia isolada, não ao CI da `main` em 22/11; exige nova medição reproduzível caso se queira afirmar percentual atual do commit.
2. **TDD histórico:** sem prova documentada de falha inicial (*Red*), sucesso posterior (*Green*) e refatoração (*Refactor*) para cada funcionalidade, não afirmar adoção integral comprovada.
3. **Funcionalidade offline:** persistência durável no cliente, fila e sincronização automática ainda necessitam implementação e teste de reconexão.
4. **Relatórios PDF:** corrigir e revalidar status e data de emissão, apesar das medições de desempenho aprovadas.
5. **Testes de campo e aceitação:** complementar os testes sintéticos com participantes e dispositivos reais, quando autorizado e viável.
6. **Análise estática externa:** documentar o Quality Gate do commit exato antes de declarar aprovação ou reprovação atual.

## 14. Referências e evidências

- [Repositório Inventário NR-33](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR)
- [Commit de referência `df9f865`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5)
- [Workflow de CI](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/.github/workflows/ci.yml)
- [CI da `main` — #45053002252](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45053002252)
- [CI da PR — #45051252906](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45051252906)
- [Relatório auditado de cobertura de linhas — 17/11/2026](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/docs/testes/COBERTURA-DE-TESTES.md)
- [Histórico de correção SonarCloud — PR #72](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/docs/cd/correcao-sonar-pr72.md)
- [Testes do backend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/backend/tests)
- [Testes do frontend](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/frontend/tests)
- [Testes de implantação](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/tree/main/tests/cd)

---

### Navegação

[← Segurança e Controle de Acesso](Seguranca-e-Controle-de-Acesso) | [CI/CD e Implantação →](CI-CD-e-Implantacao)

*Inventário de Espaços Confinados NR-33 — Engenharia de Software — Católica SC.*
