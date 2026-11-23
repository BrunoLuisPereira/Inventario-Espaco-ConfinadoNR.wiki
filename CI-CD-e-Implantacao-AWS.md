# CI/CD e Implantação AWS — Inventário de Espaços Confinados NR-33

## Integração contínua, entrega contínua e implantação

Esta página documenta o processo de integração contínua (CI), entrega e implantação controlada (CD) do projeto **Inventário de Espaços Confinados NR-33**, desenvolvido como Trabalho de Conclusão de Curso de Engenharia de Software da Católica SC.

O código-fonte é mantido no [GitHub](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR), com workflows do **GitHub Actions**. O ambiente de homologação utiliza serviços da **AWS**, incluindo **EC2 (Ubuntu)**, **PostgreSQL 17** e recursos de distribuição/publicação de artefatos. O domínio utilizado pela aplicação é [inventarionr33.com.br](https://inventarionr33.com.br).

O pipeline diferencia validação de código, preparação de artefatos e implantação. Uma execução de CI aprovada não significa, por si só, autorização de publicação.

## 1. Estrutura e ambientes

| Componente | Tecnologia ou serviço | Finalidade |
| --- | --- | --- |
| Repositório | Git e GitHub | Versionamento, revisão e histórico das mudanças |
| CI | GitHub Actions, Ubuntu 24.04 e Node.js 24 | Validação de backend, frontend e dependências |
| Backend | Node.js e Express | API do inventário, autenticação e regras de negócio |
| Frontend | React e Vite | Interface web responsiva |
| Banco de homologação | PostgreSQL 17 na AWS EC2 | Persistência dos dados de homologação |
| Servidor | AWS EC2, Ubuntu 24.04 | Execução da aplicação em homologação |
| CD | GitHub Actions, AWS IAM/OIDC, S3 e Systems Manager (SSM) | Promoção supervisionada de artefatos e execução remota controlada |
| Domínio | inventarionr33.com.br; DNS pelo Route 53 | Endereço público da aplicação |

A arquitetura e os controles de publicação descritos correspondem ao estado verificado do repositório em **23/11/2026**. A presença dos recursos de infraestrutura não equivale, isoladamente, a uma garantia de disponibilidade contínua ou de aprovação de todos os fluxos funcionais.

## 2. CI — integração contínua comprovada

O workflow [`ci.yml`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/.github/workflows/ci.yml) é acionado em **pushes para `main`** e em **Pull Requests direcionadas à `main`**. Ele possui quatro jobs:

| Job | Verificações previstas no workflow | Resultado na execução da `main` |
| --- | --- | --- |
| Backend | Instalação reproduzível (`npm ci`), verificação de sintaxe e testes unitários selecionados | Aprovado |
| Frontend | Instalação reproduzível, ESLint, testes unitários selecionados e build Vite | Aprovado |
| Segurança (backend) | Auditoria de dependências com nível mínimo `high` | Aprovado |
| Segurança (frontend) | Auditoria de dependências com nível mínimo `high` | Aprovado |

Em **22/11/2026**, a [PR #75](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/pull/75), referente à correção da publicação condicional de objetos no S3, foi integrada à `main` no commit [`df9f8653e96f420c80e108e57c017cba23cae7d5`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/commit/df9f8653e96f420c80e108e57c017cba23cae7d5).

| Execução | Referência | Resultado |
| --- | --- | --- |
| [CI #45051252906](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45051252906) | PR #75, commit da branch de correção | Aprovado |
| [CI #45053002252](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45053002252) | `main`, commit `df9f865` | Aprovado |

As duas execuções concluíram os quatro jobs com sucesso. Os testes executados pelo workflow são **selecionados**; não devem ser descritos como execução de toda a suíte de testes do projeto. Os resultados quantitativos dos KPIs obtidos em ambiente descartável constituem evidência separada e não são contagem de testes do CI.

## 3. CD — implantação automatizada em homologação

O workflow [`cd-homologacao.yml`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/.github/workflows/cd-homologacao.yml) é **acionado manualmente** (`workflow_dispatch`). Ele exige a identificação da release e separa duas operações: construir um candidato **sem implantar** e promover um artefato já ensaiado para homologação.

Para a implantação, o fluxo inclui validação do commit e do CI correspondente, verificação do pacote original por SHA-256, controles de ambiente e aprovação, obtenção de credenciais temporárias por **OIDC**, publicação de objeto imutável no **Amazon S3** e execução restrita pelo **AWS Systems Manager**.

### Execução comprovada

| Execução | Data | Referência | Resultado |
| --- | --- | --- | --- |
| [CD #45083221155](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45083221155) | 22/11/2026 | Workflow acionado pela `main`, commit `df9f865` | **Aprovado** |

A execução do CD apresentou os seguintes jobs:

| Job | Resultado |
| --- | --- |
| Validar origem e CI sem implantação | Aprovado |
| Selecionar pacote original ensaiado sem reconstruir | Aprovado |
| Construir candidato sem credenciais AWS | Ignorado intencionalmente na modalidade de implantação |
| Implantar homologação mediante aprovação | Aprovado |

**Detalhe relevante para a rastreabilidade:** a execução de CD foi disparada sob o commit de controle `df9f865`, mas promoveu um **artefato original previamente construído e ensaiado**, associado à release `cbe7ee2e3963474ac66c8c15de08eec630c0dafb`, proveniente da [execução de preparação #45014900734](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45014900734). O pacote não foi reconstruído durante a promoção. O registro do CD confirmou a verificação de SHA-256 antes da operação AWS.

Isso permite distinguir o **commit que executou o controle do pipeline** da **release efetivamente promovida**.

### Limites das evidências

A conclusão `success` do CD comprova a execução aprovada dos jobs e das etapas automatizadas previstas no workflow. Não demonstra, por si só, que todos os fluxos do inventário foram verificados manualmente após a implantação, nem substitui testes com usuários, dispositivos e condições reais de conectividade.

Nos logs da implantação, a action de autenticação AWS também apresentou um **aviso de parâmetro não reconhecido** (`allowed-account-ids`). A etapa de autenticação por OIDC e o job de implantação ainda terminaram com sucesso, mas o aviso deve ser tratado como observação técnica, não omitido da documentação operacional.

## 4. Procedimento de publicação controlada

1. Identificar a release aprovada, o commit e a execução de CI correspondente.
2. Conferir os jobs obrigatórios e a correspondência entre commit, branch e workflow.
3. Preparar e testar o pacote candidato, registrando o identificador e o SHA-256.
4. Solicitar a promoção manual para homologação e submeter-se aos controles do ambiente.
5. Verificar o pacote original antes de obter acesso temporário à AWS.
6. Executar a publicação controlada via serviços AWS previstos no workflow.
7. Registrar os jobs, a execução de CD e as verificações posteriores de disponibilidade e funcionamento.
8. Manter a possibilidade de reversão e a rastreabilidade da release anterior.

A presença de CI verde não libera automaticamente a implantação. A publicação permanece condicionada às verificações e aprovações próprias do CD.

## 5. Rastreabilidade e links

- [Repositório principal](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR)
- [GitHub Actions — histórico de execuções](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions)
- [Workflow de CI](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/.github/workflows/ci.yml)
- [Workflow de CD](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/.github/workflows/cd-homologacao.yml)
- [PR #75 — correção de publicação S3](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/pull/75)
- [CI aprovado da `main`](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45053002252)
- [CD aprovado de homologação](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions/runs/45083221155)

## 6. Considerações finais

O projeto possui um fluxo verificável de integração contínua, com validações automatizadas de backend, frontend e dependências, e um processo de implantação em homologação que utiliza artefatos rastreáveis e controles explícitos de aprovação.

---


