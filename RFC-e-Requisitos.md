# RFC e Requisitos — Inventário de Espaços Confinados NR-33


## 1. Apresentação

Esta página apresenta a especificação de requisitos do projeto Inventário de Espaços Confinados NR-33, desenvolvido como Trabalho de Conclusão de Curso de Engenharia de Software da Católica SC.

A documentação tem como referência o RFC (Request for Comments) original, versão 1.0, datado de 23 de março de 2026, submetido aos orientadores do projeto.

O objetivo é manter a rastreabilidade entre os requisitos propostos, as funcionalidades desenvolvidas e as evidências disponíveis no repositório.

Durante o desenvolvimento, o projeto passou por evoluções funcionais e arquiteturais. Essas alterações são documentadas separadamente, preservando a identificação dos requisitos originalmente definidos.


**Informações do projeto**


| Campo | Informação |
| --- | --- |
| Projeto | Inventário de Espaços Confinados NR-33 |
| Curso | Engenharia de Software |
| Instituição | Católica SC |
| Autor | Bruno Luís Pereira |
| Documento de referência | RFC — Request for Comments |
| Versão original | 1.0 |
| Data da proposta | 23/03/2026 |
| Modalidade | Aplicação Web Progressiva (PWA) |
| Área | Segurança e Saúde no Trabalho |
| Repositório | [GitHub — Inventário NR-33](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR) |


---


## 2. Contexto e problema identificado

A gestão de espaços confinados exige a organização de informações técnicas relacionadas à identificação, caracterização e avaliação dos ambientes.

O RFC identificou dificuldades associadas à utilização de formulários em papel, planilhas eletrônicas e registros fotográficos descentralizados.

Entre os principais problemas levantados estão:


- Falta de padronização dos levantamentos.
- Dificuldade de organização das informações técnicas.
- Registros fotográficos separados dos dados dos ambientes.
- Retrabalho na elaboração de relatórios.
- Dificuldade de consulta ao histórico de avaliações.
- Limitações de conectividade durante inspeções em campo.

O projeto propõe uma aplicação digital especializada para centralizar essas informações, apoiar a classificação de espaços confinados conforme a NR-33 e facilitar a geração de documentação técnica.


---


## 3. Objetivos e escopo


### 3.1 Objetivo geral

Desenvolver uma Aplicação Web Progressiva para o gerenciamento e inventário de espaços confinados, com base na NR-33, visando otimizar a coleta, a organização e a análise de dados em campo.


### 3.2 Objetivos específicos


1. Digitalizar o levantamento de espaços confinados.
2. Permitir o cadastro estruturado de campanhas e locais.
3. Registrar fotografias, informações técnicas e geolocalização.
4. Disponibilizar checklist baseado na NR-33.
5. Automatizar a classificação dos espaços avaliados.
6. Organizar evidências e justificativas.
7. Gerar relatórios técnicos padronizados.
8. Apoiar a utilização em dispositivos móveis e ambientes com conectividade limitada.


### 3.3 Delimitação do escopo

O sistema tem como finalidade apoiar o inventário e a documentação de espaços confinados.

Conforme o RFC, a versão inicial não contempla:


- Monitoramento de gases em tempo real por sensores.
- Emissão oficial de Permissão de Entrada e Trabalho (PET).
- Integração com equipamentos externos ou dispositivos IoT.
- Gerenciamento completo da Segurança do Trabalho da empresa.
- Comunicação em tempo real entre usuários.
- Análises avançadas de risco além da classificação prevista.
- Gestão financeira ou contratual.

Autenticação multifator e suporte multilíngue também não eram exigências da versão inicial. O suporte a português e inglês foi posteriormente incorporado como evolução.


---


## 4. Requisitos funcionais (RF)

Os requisitos funcionais representam os comportamentos e operações que o sistema deve disponibilizar aos usuários.

A identificação abaixo preserva a numeração do RFC assinado.


**Legenda de rastreabilidade**


- Implementado: há evidências de implementação da funcionalidade.
- Implementado — validar: existe implementação relacionada, mas falta comprovar integralmente o comportamento exigido.
- A verificar: as evidências disponíveis ainda não permitem concluir o atendimento.
- Evolução: funcionalidade acrescentada ou ampliada durante o desenvolvimento.


### 4.1 Requisitos RF01 a RF15


| ID | Requisito do RFC | Situação |
| --- | --- | --- |
| RF01 | Criar campanha de levantamento | Implementado |
| RF02 | Definir responsável pela campanha | Implementado |
| RF03 | Cadastrar espaço avaliado (local) | Implementado |
| RF04 | Registrar setor, descrição e observações | Implementado |
| RF05 | Anexar fotografias ao cadastro | Implementado |
| RF06 | Preencher checklist baseado na NR-33 | Implementado |
| RF07 | Registrar evidências e justificativas para os critérios | Implementado |
| RF08 | Classificar automaticamente como EC ou não EC | Implementado |
| RF09 | Salvar informações do levantamento | Implementado |
| RF10 | Consultar espaços cadastrados | Implementado |
| RF11 | Visualizar detalhes, fotos e informações do local | Implementado |
| RF12 | Gerar relatório técnico em PDF | Implementado |
| RF13 | Gerar relatório da campanha | Implementado |
| RF14 | Registrar justificativa para classificação não EC | Implementado |
| RF15 | Confirmar eletronicamente a responsabilidade técnica antes do relatório final | Não Implementado |


### 4.2 Requisitos adicionais de controle de acesso

O RFC contém dois requisitos adicionais identificados novamente como RF12 e RF13.

Para evitar ambiguidades nesta Wiki, eles são apresentados como RF12-AC e RF13-AC, mantendo a referência à numeração original.


| Referência | Requisito | Situação |
| --- | --- | --- |
| RF12-AC | Controlar o acesso às funcionalidades conforme o perfil autenticado | Implementado |
| RF13-AC | Impedir alterações em registros de outros responsáveis, exceto usuários autorizados como Administrador | Implementado |

O sistema evoluiu para uma arquitetura com isolamento entre ambientes e permissões configuráveis por usuário.

Essa evolução não elimina a necessidade de comprovar as restrições originais de autoria e responsabilidade previstas no RFC.

**Nota de rastreabilidade:** a duplicidade dos identificadores RF12 e RF13 está presente no documento original. Os sufixos -AC são utilizados somente nesta Wiki para diferenciar os requisitos, sem modificar o RFC assinado.


---


## 5. Requisitos não funcionais (RNF)

Os requisitos não funcionais estabelecem critérios de qualidade, desempenho, segurança e comportamento operacional.


| ID | Requisito | Critério previsto | Situação |
| --- | --- | --- | --- |
| RNF01 | Desempenho | Principais operações abaixo de 2 segundos | A verificar por medição |
| RNF02 | Disponibilidade | Acesso 24 horas por dia, exceto manutenção | Implantado; disponibilidade contínua a comprovar |
| RNF03 | Funcionamento offline | Cadastro e consulta sem conexão, com sincronização posterior | Não implementado |
| RNF04 | Autenticação | Login e senha com proteção de acesso | Implementado |
| RNF05 | Segurança dos dados | Confidencialidade e integridade | Controles implementados; |
| RNF06 | Usabilidade | Interface simples e adequada ao uso móvel | Implementado |
| RNF07 | Responsividade | Smartphones, tablets e desktops | Implementado; validação visual final |
| RNF08 | Escalabilidade | Crescimento sem perda significativa de desempenho | A verificar por testes de carga |
| RNF09 | Compatibilidade | Chrome, Edge e Firefox | A verificar por testes entre navegadores |
| RNF10 | Persistência | Armazenamento e recuperação segura dos dados | Implementado |


### 5.1 Desempenho

O RFC estabelece tempo de resposta inferior a dois segundos para as principais operações.

A comprovação deve considerar medições de login, cadastro, consulta, salvamento e demais operações definidas no plano de testes.

A existência de uma aplicação implantada não comprova, isoladamente, o atendimento ao requisito de desempenho.


### 5.2 Funcionamento offline

O RFC prevê armazenamento local, sincronização posterior e tratamento explícito de conflitos.

Os recursos desenvolvidos devem ser validados considerando perda de conexão, retomada, registros pendentes, erros e alterações concorrentes.


### 5.3 Segurança

O projeto utiliza autenticação JWT, mecanismos de autorização, controle de permissões e isolamento de dados.

O atendimento integral ao requisito de segurança depende também de testes e verificações que demonstrem o comportamento efetivo dos controles.


---


## 6. Regras de negócio (RN)

As regras de negócio estabelecem as condições necessárias para manter a consistência técnica e operacional dos inventários.


| ID | Regra de negócio | Situação |
| --- | --- | --- |
| RN01 | Classificar como EC somente quando os três critérios A, B e C forem atendidos | Implementado |
| RN02 | Exigir justificativa técnica quando um critério for marcado como “Sim” | Implementado |
| RN03 | Calcular automaticamente a classificação com base no checklist | Implementado |
| RN04 | Exigir os dados mínimos do cadastro, incluindo nome, setor, descrição e checklist | Implementado |
| RN05 | Permitir evidência fotográfica e/ou descritiva para cada critério | Implementado |
| RN06 | Exigir justificativa quando o espaço não for classificado como EC | Implementado |
| RN07 | Herdar automaticamente o responsável da campanha nos registros associados | Não implementado |
| RN08 | Restringir a alteração do responsável a usuários autorizados e registrar log | Parcialmente |
| RN09 | Gerar relatório somente quando os dados necessários estiverem completos | Implementado |
| RN10 | Preservar consistência entre checklist, evidências e classificação | Implementado |
| RN11 | Exigir confirmação eletrônica do responsável técnico antes da emissão do relatório | Não implementado |


### 6.1 Classificação de espaços confinados

A classificação prevista no RFC considera a combinação dos três critérios:

**Critério A:** ambiente não projetado para ocupação humana contínua.

**Critério B:** meios limitados de entrada e saída.

**Critério C:** existência ou possibilidade de atmosfera perigosa.

A classificação automática deve seguir a lógica definida nas regras do projeto, sem substituir a avaliação técnica do profissional responsável.


### 6.2 Responsabilidade técnica

O RFC prevê o registro das informações do responsável técnico, incluindo identificação profissional, CREA, ART e confirmação eletrônica.

A confirmação deve estar vinculada ao usuário autenticado e ser registrada antes da emissão do relatório final.

A validação deve demonstrar a persistência dessas informações e sua apresentação na documentação gerada.


### 6.3 Rastreabilidade

O sistema deve preservar a associação entre campanhas, locais, checklists, evidências, responsáveis e relatórios.

As operações sujeitas a autorização ou auditoria precisam manter registros que permitam identificar a ação realizada e seu responsável.


---


## 7. Requisitos de funcionamento offline e sincronização

O RFC dedica uma seção específica à estratégia de utilização offline.


### 7.1 Funcionalidades críticas previstas


- Consulta de campanhas previamente carregadas.
- Cadastro de locais.
- Preenchimento do checklist NR-33.
- Registro de evidências textuais.
- Captura de fotografias.
- Registro de dados técnicos.
- Armazenamento temporário das informações.

O documento também estabelece que determinadas operações, como login inicial, sincronização com o banco e geração definitiva de relatórios no servidor, dependem de conexão.


### 7.2 Armazenamento local

A proposta original prevê utilização de IndexedDB.

Cada registro criado ou alterado offline deve possuir informações que permitam identificar sua origem, versão e situação de sincronização.


### 7.3 Estados de sincronização


| Estado | Significado |
| --- | --- |
| Pendente | Alteração local ainda não confirmada pelo servidor |
| Sincronizado | Dados enviados e confirmados |
| Conflito | Divergência entre versões local e remota |
| Erro | Falha no processo de sincronização |


### 7.4 Tratamento de conflitos

O RFC estabelece que conflitos não devem ser resolvidos simplesmente pela última alteração realizada.

O comportamento esperado inclui:


- Identificar a divergência entre versões.
- Impedir sobrescrita automática.
- Marcar o registro como conflito.
- Apresentar as versões envolvidas.
- Permitir decisão por usuário autorizado.
- Registrar a decisão para auditoria.

**Situação de conformidade:** existem recursos de sincronização no projeto, mas a comprovação integral desse tratamento de conflitos permanece pendente.


---


## 8. Controle de acesso e perfis


### 8.1 Modelo original

O RFC definiu dois perfis principais:


**Administrador**
Responsável pelo gerenciamento de usuários, campanhas, permissões e consulta de registros.


**Engenheiro de Segurança**
Responsável pela execução de inventários, preenchimento de checklists, registro de evidências e emissão de relatórios vinculados às suas responsabilidades.

O documento também estabelece restrições para impedir alterações indevidas em registros de outros responsáveis.


### 8.2 Evolução implementada

Durante o desenvolvimento, o controle de acesso foi ampliado com:


- Modelos adicionais de perfis.
- Permissões individuais por usuário.
- Separação de ambientes organizacionais.
- Isolamento de dados entre ambientes.
- Mecanismos de autenticação e autorização.
- Recursos administrativos de gestão de usuários.

A ampliação do modelo permite maior flexibilidade operacional, mas deve preservar as restrições de segurança e responsabilidade previstas no RFC.


---


## 9. Privacidade e proteção de dados

O RFC prevê tratamento de dados pessoais e operacionais considerando a Lei Geral de Proteção de Dados Pessoais (LGPD).


### 9.1 Categorias de dados

Dados dos usuários: nome, e-mail, credenciais protegidas e perfil de acesso.

Dados técnicos: responsável, CREA, ART, informações de assinatura e localização.

Dados operacionais: campanhas, locais, fotografias, checklists e relatórios.


### 9.2 Requisitos previstos


- Proteção das credenciais.
- Restrição de acesso a usuários autorizados.
- Integridade dos registros.
- Armazenamento protegido.
- Possibilidade de solicitação de remoção de dados pessoais.
- Registro das solicitações para fins de auditoria.

**Situação:** há mecanismos de segurança e controle de acesso implementados. O processo completo de atendimento e registro de solicitações de titulares ainda precisa de comprovação específica.

A existência de controles técnicos não representa, isoladamente, certificação de conformidade integral com a LGPD.


---


## 10. Indicadores de sucesso (KPIs)

O RFC estabelece indicadores mensuráveis para avaliar o resultado do projeto.

| **Indicador** | **Meta definida** | **Resultado obtido** | **Situação** |
| --- | --- | --- | --- |
| Preenchimento completo | Pelo menos 90% dos registros | 72 de 72 inventários sintéticos completos (**100%**) | **Validado em ambiente sintético** |
| Tempo de resposta | Inferior a 2 segundos | 180 de 180 medições aprovadas. Maior tempo registrado: **276,28 ms** | **Aprovado em ambiente local** |
| Geração de relatórios PDF | Menos de 5 segundos após solicitação | 60 de 60 medições abaixo de 5 segundos. Tempo máximo: **1.017,53 ms** | **Desempenho aprovado; conteúdo com ressalvas** |

*Nota: os resultados foram obtidos em ambiente local isolado, com dados sintéticos. 


---


## 11. Plano de testes e critérios de aceitação

O RFC prevê testes funcionais, de usabilidade, desempenho, funcionamento offline e geração de relatórios.


### 11.1 Testes funcionais

Devem validar o funcionamento de cadastro, login, campanhas, locais, fotografias, checklist, classificação, dados técnicos, relatórios e consultas.


### 11.2 Testes de usabilidade

O plano original prevê cinco participantes:


- Dois técnicos de Segurança do Trabalho.
- Um engenheiro de Segurança do Trabalho.
- Um supervisor de campo.
- Um usuário com menor familiaridade tecnológica.

Os participantes devem executar o fluxo completo de inventário, permitindo registrar tempo de execução, dificuldades, erros e percepção de facilidade de uso.

**Situação:** não há comprovação suficiente, nesta revisão, da realização integral dessas sessões.


### 11.3 Testes de desempenho

Devem verificar o tempo das operações principais e comparar os resultados com as metas estabelecidas.


### 11.4 Testes offline

Devem avaliar a utilização sem conexão, a persistência local, a sincronização após reconexão e o tratamento de conflitos.


### 11.5 Testes de relatórios

Devem verificar se os PDFs incluem as informações exigidas, como dados da campanha e do local, checklist, classificação, fotografias, GPS, responsável técnico, CREA, ART, confirmação de responsabilidade e data de emissão.


---


## 12. Evoluções em relação ao RFC original

Durante o desenvolvimento, o projeto incorporou melhorias e alterações técnicas.


| Área | RFC original | Evolução do projeto |
| --- | --- | --- |
| Infraestrutura | Arquitetura web sem plataforma de nuvem obrigatória | Implantação AWS com domínio próprio e HTTPS |
| Controle de acesso | Administrador e Engenheiro | Modelos adicionais e permissões individuais |
| Organização de dados | Usuários, campanhas e registros | Arquitetura multi-tenant |
| Checklist | Critérios A, B e C | Caracterização e campos técnicos adicionais |
| Relatórios | jsPDF como tecnologia prevista | Geração de PDF no backend |
| Estilização | Tailwind CSS | Estilos próprios e gerenciamento de temas |
| Idiomas | Fora do escopo inicial | Português e inglês |
| Autenticação | Login e senha | Recuperação de senha e proteções adicionais |
| Entrega | Git e GitHub | CI/CD com GitHub Actions e AWS |
| Gestão | Funcionalidades operacionais previstas | Dashboard e indicadores |

Essas evoluções devem ser interpretadas como mudanças no produto ou nas decisões técnicas, e não automaticamente como alterações dos objetivos acadêmicos.

A comprovação de conformidade continua baseada nos comportamentos e critérios estabelecidos pelo RFC.


---


## 13. Matriz resumida de rastreabilidade


| Grupo | Referência | Evidência principal | Situação geral |
| --- | --- | --- | --- |
| Campanhas | RF01, RF02 | Módulo de campanhas e API | Implementado; |
| Cadastro de locais | RF03–RF05 | Frontend, API e persistência | Implementado |
| Checklist e classificação | RF06–RF08, RF14, RN01–RN06 | Checklist, regras e testes | Implementado; |
| Persistência e consulta | RF09–RF11, RN10 | PostgreSQL e módulos de consulta | Implementado |
| Relatórios | RF12, RF13, RN09 | Serviço de geração de PDF | Implementado |
| Responsabilidade técnica | RF15, RN11 | Dados técnicos e geração de relatório | Implementado parcial |
| Controle de acesso | RF12-AC, RF13-AC | Autenticação, RBAC e multi-tenant | Implementado; |
| Responsável da campanha | RN07, RN08 | Módulo de campanhas e autorização | Implementado parcial |
| Offline | RNF03 e estratégia de sincronização | Recursos PWA e sincronização | Implementado |
| Segurança e LGPD | RNF04, RNF05 e seção 6 | Autenticação, autorização e proteção de dados | Implementação parcial; |
| Desempenho e usabilidade | RNF01, RNF06–RNF09 | Testes e validação com usuários | Medições complementares pendentes |

Esta matriz representa o estado das evidências disponíveis, não um certificado de conformidade.


---


## 14. Evidências disponíveis no repositório

A rastreabilidade pode ser acompanhada pelos seguintes recursos:


**Código-fonte**
[Repositório principal](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR)


**Documentação de cobertura**
[Relatório de cobertura de testes](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/docs/testes/COBERTURA-DE-TESTES.md)


**Documentação de observabilidade**
[Observabilidade — README](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/blob/main/infra/observabilidade/README.md)


**Histórico de implementação**
[Pull Requests do projeto](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/pulls?q=is%3Apr+is%3Aclosed)


**Automação**
[GitHub Actions](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/actions)

O relatório de cobertura de 17/11/2026 registra 75,97% no backend e 30,31% no frontend em uma medição auditada e isolada.

Esses percentuais não devem ser interpretados como cobertura automaticamente reproduzida no commit atual da branch main.


---


## 15. Considerações finais

A implementação do Inventário de Espaços Confinados NR-33 preserva a finalidade principal definida no RFC: digitalizar o levantamento, a avaliação e a documentação de espaços confinados.

O projeto evoluiu com funcionalidades de segurança, administração, multi-tenant, internacionalização e infraestrutura em nuvem.

A rastreabilidade entre requisitos e implementação permite demonstrar o progresso do desenvolvimento e identificar os compromissos que ainda dependem de validação.

Esta página será utilizada como referência para as demais seções da Wiki, especialmente casos de uso, arquitetura, testes e evidências acadêmicas.


---


### Navegação

[← Home](Home) | [Casos de Uso e Fluxos →](Casos-de-Uso-e-Fluxos)

*Inventário de Espaços Confinados NR-33 — Engenharia de Software — Católica SC*
