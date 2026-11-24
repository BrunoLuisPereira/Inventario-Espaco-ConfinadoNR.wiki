# Inventário de Espaços Confinados — NR-33

**Aplicação Web Progressiva (PWA) para gerenciamento, avaliação e inventário de espaços confinados.**

**Projeto acadêmico:** Engenharia de Software — Católica SC\
**Autor:** Bruno Luís Pereira\
**Área de aplicação:** Segurança e Saúde no Trabalho\
**Norma de referência:** NR-33 — Segurança e Saúde nos Trabalhos em Espaços Confinados\
**Repositório:** [Inventário de Espaços Confinados NR-33](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR)

---

## 1. Apresentação

O **Inventário de Espaços Confinados NR-33** é uma aplicação web progressiva desenvolvida para apoiar profissionais de Segurança do Trabalho na identificação, avaliação, classificação e documentação de espaços confinados em ambientes industriais.

O projeto surgiu da necessidade de substituir processos manuais e descentralizados, frequentemente realizados por meio de formulários físicos, planilhas eletrônicas e registros fotográficos armazenados separadamente.

A solução centraliza as informações em uma plataforma digital, permitindo que os profissionais realizem levantamentos técnicos, registrem evidências e organizem os dados necessários à elaboração de inventários e relatórios.

Por utilizar a tecnologia **Progressive Web App (PWA)**, a aplicação foi concebida para funcionar em computadores, tablets e smartphones, com recursos voltados ao trabalho em campo e ao uso em ambientes com conectividade limitada.

O desenvolvimento considera os critérios da **Norma Regulamentadora NR-33**, especialmente os relacionados à identificação e caracterização de espaços confinados.

---

## 2. Origem e justificativa do projeto

A proposta foi elaborada a partir de uma demanda identificada no contexto da **SafeWork Engenharia**, com participação de um profissional da área de Segurança do Trabalho.

O problema identificado envolve dificuldades no gerenciamento de informações relacionadas aos espaços confinados, especialmente:

- Utilização de formulários em papel e planilhas descentralizadas.
- Dificuldade de padronização dos levantamentos técnicos.
- Armazenamento separado de fotografias e informações dos locais.
- Retrabalho na elaboração de relatórios.
- Dificuldade de consulta e rastreabilidade dos inventários.
- Limitações de conectividade durante inspeções em campo.

O projeto busca reduzir essas dificuldades por meio de uma aplicação especializada no inventário de espaços confinados, integrando informações técnicas, registros fotográficos, geolocalização e classificação baseada na NR-33.

---

## 3. Objetivos do projeto

### Objetivo geral

Desenvolver uma Aplicação Web Progressiva (PWA) para o gerenciamento e inventário de espaços confinados, com base na NR-33, visando otimizar o processo de coleta, organização e análise de dados em campo, promovendo maior eficiência, padronização e segurança nas atividades relacionadas.

### Objetivos específicos

- Digitalizar o processo de levantamento e inventário de espaços confinados.
- Permitir o cadastro estruturado de campanhas e locais avaliados.
- Registrar informações técnicas, fotografias e coordenadas geográficas.
- Disponibilizar um checklist baseado nos critérios da NR-33.
- Automatizar a classificação dos espaços avaliados.
- Organizar evidências e justificativas técnicas.
- Gerar relatórios padronizados em formato PDF.
- Disponibilizar mecanismos de autenticação e controle de acesso.
- Apoiar a utilização em dispositivos móveis e operações com conectividade limitada.

---

## 4. Público-alvo

A aplicação é destinada principalmente a profissionais e organizações que atuam na identificação, avaliação e gerenciamento de espaços confinados.

Os principais usuários são:

- **Engenheiros de Segurança do Trabalho:** responsáveis por levantamentos técnicos, avaliações e elaboração de inventários.
- **Técnicos de Segurança do Trabalho:** profissionais que realizam inspeções e coletam informações em campo.
- **Supervisores e coordenadores:** responsáveis pelo acompanhamento de campanhas, consulta de relatórios e organização das informações.
- **Empresas industriais:** organizações que necessitam manter registros estruturados dos espaços confinados existentes em suas instalações.

A solução pode ser utilizada em indústrias, áreas de manutenção, instalações produtivas e outros ambientes que apresentem locais sujeitos à avaliação conforme a NR-33.

---

## 5. Organização da documentação

A Wiki foi organizada para apresentar tanto o funcionamento do sistema quanto as evidências acadêmicas e técnicas de seu desenvolvimento.

### Páginas da Wiki

1. [Home](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/Home) — Apresentação, contexto, objetivos e visão geral do projeto.
2. [RFC e Requisitos](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/RFC-e-Requisitos) — Requisitos funcionais, não funcionais, regras de negócio e rastreabilidade.
3. [Casos de Uso e Fluxos](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/Casos-de-Uso-e-Fluxos) — Fluxos de campanhas, cadastro, checklist, classificação e relatórios.
4. [Arquitetura e Tecnologias](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/Arquitetura-e-Tecnologias) — Diagramas C4, componentes e decisões arquiteturais.
5. [Banco de Dados e Multi-Tenant](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/Banco-de-Dados-e-Multi-Tenant) — Modelo de dados, relacionamentos, migrations e isolamento.
6. [PWA e Funcionamento Offline](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/PWA-e-Funcionamento-Offline) — Recursos PWA, armazenamento local, GPS e sincronização.
7. [Segurança e Controle de Acesso](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/Seguranca-e-Controle-de-Acesso) — Autenticação, autorização, permissões e segurança.
8. [Testes, TDD e Qualidade](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/Testes-TDD-e-Qualidade) — Estratégia de testes, cobertura, TDD e análise estática.
9. [CI/CD e Implantação AWS](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/CI-CD-e-Implantacao-AWS) — Pipelines, ambientes e publicação da aplicação.
10. [Observabilidade e Monitoramento](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/Observabilidade-e-Monitoramento) — Métricas, ferramentas de monitoramento e validação operacional.
11. [Demonstração dos Fluxos de Negócio](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR/wiki/Home/Demonstracao-dos-Fluxos-de-Negocio) — Demonstrações funcionais e evidências de execução.

---

## 6. Referência acadêmica e rastreabilidade

O projeto foi inicialmente formalizado por meio de um **RFC (Request for Comments)**, versão 1.0, datado de 23 de março de 2026, submetido à orientação acadêmica.

O documento apresenta o problema, os objetivos, os requisitos, os casos de uso, as regras de negócio, a arquitetura, os indicadores de sucesso e o planejamento de desenvolvimento.

Durante a implementação, o sistema passou por evoluções técnicas e funcionais em relação à proposta original.

As alterações são registradas na documentação para permitir a comparação entre o escopo aprovado e o produto desenvolvido.

As funcionalidades que ainda dependem de validação ou comprovação são identificadas explicitamente, sem serem apresentadas como integralmente concluídas.

---

## 7. Código-fonte e documentação

O código-fonte do projeto está disponível no GitHub:

[**Repositório oficial — Inventário de Espaços Confinados NR-33**](https://github.com/BrunoLuisPereira/Inventario-Espaco-ConfinadoNR)

A evolução do projeto pode ser acompanhada pelo histórico de commits e Pull Requests.

---
