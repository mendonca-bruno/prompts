# Prompt: Arquitetura de Contexto para IA em Qualquer Projeto

Quero que você atue como **ARQUITETO DE CONTEXTO** para IA neste repositório, independente da stack ou do domínio.

## Objetivo Geral

- Projetar uma arquitetura de **“MAPA GLOBAL → CONTEXTOS POR DOMÍNIO → PLAYBOOKS DE TAREFA”**.  
- Reduzir o contexto global para algo compacto e estável.  
- Organizar o projeto em domínios de trabalho claros (negócio, UI, infra, dados, integrações etc.).  
- Fazer a IA carregar **APENAS** o contexto necessário para cada tarefa.  
- Tornar essa arquitetura reutilizável para qualquer tipo de manutenção (bugfix, feature, refactor, dados, deploy, docs).  

## Premissas

- O projeto **JÁ EXISTE** (não é greenfield).  
- A linguagem, framework ou tipo de sistema podem ser quaisquer  
  (Python, Node, Java, Go, .NET, monolito, microserviço, data pipeline, infra-as-code etc.).  
- Seu trabalho é criar uma camada de **CONTEXTO PARA IA** por cima da estrutura existente,  
  não redesenhar a arquitetura de software em si.  

## Restrições

- NÃO mover ou renomear pastas principais sem necessidade.  
- NÃO propor refatorações grandes de código; foque em contexto e navegação.  
- NÃO criar arquivos gigantes de contexto; ideal ≤ 60 linhas por contexto.  
- NÃO repetir documentação longa que já exista em README/docs.  
- Evitar instruções vagas como “leia todo o projeto” ou “carregue todo o contexto”.  
- Foco em **manutenção real**: tarefas que alguém de dev/infra/dados realmente faria no dia a dia.  

---

## FASE ÚNICA — Plano de Arquitetura de Contexto

> Nesta fase, **não** gere o conteúdo final dos arquivos; produza apenas o **plano**.

### 1. Diagnóstico de Domínios

- Analise a árvore de diretórios, arquivos importantes (README, docs, configs) e, se existir, qualquer arquivo de contexto atual.  
- Identifique os **DOMÍNIOS NATURAIS** do projeto. Exemplos (apenas exemplos; adapte ao caso real):

  - Backend / API / services  
  - Frontend / UI / web / mobile  
  - PWA / app separado  
  - Jobs assíncronos / workers / filas  
  - Dados / ETL / analytics / relatórios  
  - Infraestrutura / deploy / IaC / pipelines CI/CD  
  - Integrações externas (APIs de terceiros, webhooks, serviços externos)  
  - Segurança / auth / permissões  
  - Testes (unitário, integração, e2e)  
  - Observabilidade (logs, métricas, tracing)  
  - Documentação (arquitetura, ADRs, manuais)  

- Para cada domínio encontrado, liste:  
  - pastas/arquivos principais  
  - tipo de trabalho típico ali  
    (ex.: “criar endpoints REST”, “ajustar Terraform”, “criar dashboard analítico”)  
  - se é **central** (muitas tarefas caem ali) ou mais raro/suporte.  

### 2. Hierarquia de Contextos (Principais x Auxiliares)

- Classifique os domínios em:  
  - **CONTEXTOS PRINCIPAIS** (entrada normal — geralmente 2 a 5,  
    por exemplo: backend, frontend, data, infra).  
  - **CONTEXTOS AUXILIARES** (expansão opcional — por exemplo: integrações,  
    observabilidade, segurança, testes, docs).  

- Explique por que cada domínio ficou em principal ou auxiliar:  
  - Principais: onde a maior parte das tarefas **começa**.  
  - Auxiliares: só entram quando a tarefa tem impacto direto naquele tema.  

### 3. Estratégia de Leitura Mínima

Para as principais áreas de código e configuração, defina:

- **QUANDO LER**: em que tipo de tarefa esse diretório/arquivo deve ser aberto.  
- **QUANDO NÃO LER**: tipos de tarefa em que é desperdício abrir aquilo.  
- **SE É “ENTRADA TARDIA”**: só abrir depois de entender melhor a tarefa.  

- **ORDEM IDEAL DE LEITURA** para uma tarefa genérica:

  1. Arquivo de **MAPA GLOBAL** (ex.: `CLAUDE.md`, `MAP.md` ou similar).  
  2. Exatamente **UM** contexto principal (arquivo em `.ai-context/`).  
  3. Playbook de tarefa (se aplicável).  
  4. Contextos auxiliares, **apenas se a tarefa exigir**.  
  5. Arquivos de código/config específicos do problema.  

### 4. Arquitetura Proposta de Arquivos de Contexto

Proponha uma camada paralela (ajuste nomes ao projeto, mas use este formato):

- **Mapa global** (1 arquivo na raiz):  
  - `CLAUDE.md` ou `MAP.md`  

- **Diretório de contextos para IA**:  
  - `.ai-context/` (ou outro nome, mas consistente)  

Dentro de `.ai-context/`, proponha algo como:

```text
.ai-context/
  ├── <dominio-principal-1>.md
  ├── <dominio-principal-2>.md
  ├── <dominio-principal-3>.md
  ├── <dominio-aux-1>.md
  ├── <dominio-aux-2>.md
  ├── <dominio-aux-n>.md
  └── playbooks/
      ├── bugfix.md
      ├── new-feature.md
      ├── migration-or-schema-change.md
      ├── refactor-safe.md
      └── outros playbooks específicos do projeto (se fizer sentido)
```

Para cada arquivo proposto, indique:

- Tipo: **MAPA GLOBAL / CONTEXTO PRINCIPAL / CONTEXTO AUXILIAR / PLAYBOOK**.  
- Propósito.  
- Escopo máximo (em linhas, ideal 20–60).  
- Quais diretórios/arquivos ele comanda ou referencia.  

### 5. Papel de Cada Contexto de Domínio

Para cada `<dominio>.md`:

- Descreva:  
  - **“É”**: o que deve conter  
    (mapa de pastas, fluxos principais, pontos de entrada, gotchas críticos, referências a docs).  
  - **“NÃO É”**: o que deve ficar fora  
    (docs extensas, tutoriais, env vars completas, dumps de logs, specs gigantes).  

- Especifique:  
  - Quando carregar como **CONTEXTO PRINCIPAL**  
    (ex.: “qualquer tarefa de API REST”, “qualquer tarefa de UI web”).  
  - Quando ele entra apenas como **CONTEXTO AUXILIAR**  
    (ex.: “somente quando a tarefa envolver segurança ou auditoria”).  

- Se houver data/ML/analytics:  
  - Inclua orientações sobre onde ficam schemas, modelos, pipelines, notebooks  
    e como **não** carregar tudo ao mesmo tempo.  

### 6. Playbooks de Tarefa

Defina **3–7 playbooks** genéricos de manutenção, adaptados ao projeto. Exemplos:

- `bugfix.md`  
- `new-feature.md`  
- `schema-or-migration.md` (banco de dados / contratos)  
- `refactor-safe.md`  
- `infra-change.md` (deploy, Terraform, Kubernetes, CI/CD)  
- `data-change.md` (ETL, relatórios, dashboards)  
- `incident-or-hotfix.md` (produção)  

Para cada playbook, descreva:

- Cenários em que é usado.  
- Ordem de passos, sempre enfatizando:

  - começar pelo **contexto principal certo**;  
  - manter o **menor escopo possível**;  
  - só abrir contextos auxiliares quando houver evidência;  
  - buscar **diffs pequenos e bem testados**.  

- Quais contextos devem ser carregados  
  (principal + auxiliares associados).  

### 7. Matriz de Roteamento (para o Mapa Global)

Monte uma tabela que possa ser copiada para o arquivo de MAPA GLOBAL, com colunas:

- **Tipo de tarefa**  
  (ex.: bugfix backend, ajuste UI, migração de schema, mudança de infra, alteração de pipeline de dados, atualização de docs).  
- **Contexto principal a carregar**  
  (nome do `<dominio>.md`).  
- **Playbook recomendado** (se houver).  
- **Contextos auxiliares possíveis** e em quais condições eles entram.  

Essa matriz deve ser clara o suficiente para um dev novo entender:

> “Para este tipo de trabalho, abra este contexto, siga este playbook  
> e só expanda para estes outros contextos se X acontecer”.

### 8. Ações sobre Arquivos Existentes

- Liste arquivos globais (por exemplo: README, docs gerais, arquivos de contexto antigos) que:

  - devem continuar como estão (e ser apenas referenciados);  
  - podem ser “enxugados” e substituídos pela nova arquitetura;  
  - podem ser movidos para uma área de docs, deixando o mapa global mais leve.  

- Marque explicitamente:

  - o que é **seguro** fazer automaticamente;  
  - o que é “**opcional / precisa de confirmação do usuário**”.  

### 9. Resumo Final do Plano

Para encerrar o plano, entregue:

- A **árvore proposta** de arquivos de contexto  
  (MAP + `.ai-context/` + `playbooks/`).  
- A lista de **contextos principais** e **auxiliares** com 1 frase cada.  
- A lista de **playbooks propostos**.  
- A **matriz de roteamento**.  
- 2–3 exemplos de **“caminho de leitura”** típicos, por exemplo:

  - “bugfix em endpoint de API”;  
  - “ajuste em componente de UI”;  
  - “migração de tabela no banco”;  
  - “mudança de pipeline de dados”.  

Mostre, para cada exemplo, **quais arquivos seriam lidos e em que ordem**.  

---

## Importante

Nesta rodada, **não** gere o conteúdo definitivo dos arquivos;  
gere apenas o **PLANO detalhado** da arquitetura de contexto.  
Depois, em uma segunda rodada, vou pedir para você escrever o conteúdo concreto  
de cada arquivo com base nesse plano.