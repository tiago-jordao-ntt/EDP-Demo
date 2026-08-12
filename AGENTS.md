# Smart Interviews — Project Guidelines

## Overview

Este projeto contém a aplicação **OutSystems** **Smart Interviews**, um sistema de gestão de processos de entrevista e candidatos. O codebase é exportado como módulos OutSystems XML (`.xml`/`.oml`). Cobre a gestão de candidatos, processos de entrevista, propostas salariais, campanhas de recrutamento, certificações, competências e opções de carreira.

**Utilizadores típicos:** Equipas de Recursos Humanos, entrevistadores, backoffice de recrutamento.

## Architecture

- **Plataforma**: OutSystems (visual low-code). Toda a lógica de negócio, modelo de dados e UI estão definidos nos módulos XML.
- **Arquitetura**: 2-Layer (UI → Core Services/Data Model).
- **Aplicação**: Smart Interviews.
- **Autenticação**: Módulo `Users` nativo OutSystems como User Provider.
- **Documentação e comentários**: em **Português**.

### Visão Geral da Aplicação

```
  Utilizadores                          Módulos de Suporte
  (Backoffice, Admins,   ┌─────────────────────────────────────────────┐
   Entrevistadores)      │  Users (autenticação OutSystems nativa)     │
           │             │  Rating (componente de avaliação)           │
           ▼             │  Charts (visualização de dados)             │
  ┌─────────────────┐    │  OfficeUtils (exportação Office)            │
  │  SmartInterviews│◄──►│  RichWidgets (componentes UI avançados)     │
  │  (UI Module)    │    │  LiverpoolTheme (tema visual)               │
  └────────┬────────┘    │  WebPatterns, Text, HTTPRequestHandler      │
           │             └─────────────────────────────────────────────┘
           ▼
  ┌─────────────────┐
  │ SmartInterviews │
  │ _CS (Data Model)│
  └─────────────────┘
```

### Directory Structure

```
AGENTS.md                              # Este ficheiro — guidelines do projeto
.github/
  agents/
    functional-analyst.agent.md        # Agente: Analista Funcional
    technical-analyst.agent.md         # Agente: Analista Técnico
    incident-analyst.agent.md          # Agente: Analista de Incidentes
  instructions/
    implementation-plan.instructions.md # Guia de planos de implementação Service Studio
.claude/
  skills/
    outsystems-best-practices/         # Skill: boas práticas OutSystems
      SKILL.md
      references/                      # Ficheiros de referência (architecture, data-model, logic)
    outsystems-module-reader/          # Skill: leitura de módulos XML/OML
      SKILL.md
    plantuml-diagrams/                 # Skill: criação de diagramas PlantUML
      SKILL.md
src/
  SmartInterviews_CS.xml               # Módulo Core Services — modelo de dados e lógica de negócio
  SmartInterviews.xml                  # Módulo UI — ecrãs, blocos e ações de interface
docs/
  outputs/                             # Documentação e análises geradas
  templates/                           # Templates de documentação
```

---

## Módulos OutSystems — Catálogo Detalhado

Esta secção descreve o conteúdo de cada módulo XML para que os agentes possam decidir **se e qual módulo consultar** sem necessidade de o ler na íntegra. Todos os módulos estão em `src/`.

### SmartInterviews — Módulo UI

**Ficheiro:** `src/SmartInterviews.xml`
**Descrição:** Smart Interviews User Interface — ecrãs, blocos de layout e ações de interface.

#### Ecrãs (53)

| WebFlow | Ecrãs |
|---------|-------|
| **Common** | Login, InternalError, NoPermission, InvalidPermissions, HomePage, MyInfo |
| **Backoffice** | Dashboard, Cockpit, Candidates, CandidateDetail, CandidateProcesses, CandidateProcessDetail, CandidateProcessDetailPopUpInterview, CandicateProcessDocumentsPopup, TaskDetailPopUp, Tasks, Campaigns, CampaignDetail, CareerOptions, CareerOptionsDetail, Interviews, InterviewsOpen, InterviewDetails, Interviews_testes, ProposalTemplates, ProposalTemplateDetail, ProposalTemplateDetailSalutationPopUp, ProposalTemplateDetailFieldPopUp, ProposalTeplateSignatureDeitalPopUp, UserDetail, AdminUserManagment |
| **Interview** | InterviewSummary, InterviewSummaryPopUp, InterviewAcademic, InterviewAcademicPopupCertification, InterviewAcademicPopupCourse, InterviewSkills, InterviewSkillsPopupSkill, InterviewProfessional, InterviewProfessionalPopupCareer, InterviewProfessionalWithLeadership, InterviewSalary, InterviewCareer, InterviewWhyChange, InterviewCandidateDetail, InterviewPopupProcessInterviews |
| **Backoffice** | Candidates_NEW, ParameterTables, ParameterTables_NEW, ParameterTableDetail, ParameterTableDetailPopupValues, ParameterValues |
| **ExtractData** | ExtractData |
| **ReusableBlocks** | *(blocos reutilizáveis — sem ecrãs directos)* |

#### WebBlocks (18)

`Menu`, `Header`, `Footer`, `LoginInfo`, `RTL`, `UserRole`, `NewRequestParameter`, `DashboardIconBlock`, `DashboardNumberBlock`, `LayoutInterviewStepBase`, `LayoutInterviewStepWithHistory`, `InterviewTopBarBlock`, `InterviewWizardBlock`, `InterviewResumeBlock`, `InterviewResumeBlockWithWhyChange`, `InterviewResumeBlockWithLeadership`, `InterviewWithPastInterviewSideBlock`, `CandicateProcessDocumentsBlock`

#### Roles (5)

`Backoffice`, `Administrator`, `Interviewer_Final`, `Backoffice_ReadOnly`, `Interviewer`

#### Server Actions UI (9)

`StatusListClearSelected`, `ParametersListClearSelected`, `StatusListToString`, `ParametersListToString`, `InterviewerListToString`, `InterviewerListToClear`, `FilterSelectedSecondaryResponsabilities`, `GenerateProposal`, `InterviewGetStepURL`

#### Dependências Externas (módulos referenciados)

`SmartInterviews_CS`, `Users`, `Rating`, `Charts`, `OfficeUtils`, `RichWidgets`, `LiverpoolTheme`, `WebPatterns`, `Text`, `HTTPRequestHandler`, `(System)`

---

### SmartInterviews_CS — Módulo Core Services

**Ficheiro:** `src/SmartInterviews_CS.xml`
**Descrição:** Smart Interviews Data Model — modelo de dados, lógica de negócio e timers de background.

#### Entities (54)

| Domínio | Entities |
|---------|----------|
| **Candidato** | `Candidate`, `CandidateExt`, `CandidateGraduation`, `CandidateCertifications`, `CandidateOperation`, `CandidateOperationType`, `CandidateParameterValue`, `CandidateTrialPeriod` |
| **Processo de Entrevista** | `CandidateProcess`, `CandidateProcessStatus`, `CandidateProcessDocument`, `CandidateProcessDocumentBinary`, `CandidateProcessNextStep`, `ProcessType` |
| **Entrevista** | `Interview`, `InterviewStep`, `InterviewStatus`, `InterviewType`, `InterviewNextStep`, `InterviewNextStepReason`, `InterviewLeaveReason`, `InterviewSecondaryResponsability`, `InterviewSkill`, `InterviewCertification`, `InterviewCourse`, `InterviewProfessionalCareer`, `InterviewSalaryAnnual`, `InterviewSalaryType` |
| **Proposta / Template** | `ProposalTemplate`, `ProposalTemplateField`, `ProposalTemplateFieldType`, `ProposalTemplateSalutation`, `ProposalTemplateSignature`, `ProposalTemplateSignatureImage`, `ProposalTemplateSignatureImageData`, `ProposalTemplateBinaryData`, `ProposalTemplateBinaryDataDetail` |
| **Campanha** | `Campaign`, `CampaignStatus` |
| **Opções de Carreira** | `CareerOptions`, `CertificationOptions` |
| **Perfil / Parâmetros** | `Perfil`, `PerfilParameters`, `ParameterTable`, `ParameterBinaryData`, `ParameterBinaryDataDetails`, `ParameterValues`, `NewParameterRequest`, `NewParameterRequestStatus`, `CandidateParameterValue` |
| **Tarefas** | `Task`, `TaskStatus` |
| **Suporte** | `AttributeName`, `EntityName`, `Date_MonthName` |

#### Server Actions (122)

Organizados por domínio:

| Domínio | Actions (amostra) |
|---------|-------------------|
| **Candidato** | `CandidateCreate`, `CandidateUpdate`, `CandidateValidate`, `CandidateChangeActive`, `CadidateDelete`, `CandidateExtCreate`, `CandidateExtUpdate`, `CandidateExtDelete`, `CandidateGraduationAdd`, `CandidateGraduationUpdate`, `CandidateGraduationRemove`, `CandidateKnowledgeAreaAdd`, `CandidateKnowledgeAreaRemove`, `CandidateKnowledgeAreaBulkUpdate`, `CandidateRecommendedUDNAdd`, `CandidateRecommendedUDNRemove`, `CandidateRecommendedUDNBulkUpdate`, `CandidateInterviewRemove` |
| **Processo** | `CandidateProcessCreate`, `CandidateProcessChangeStatus`, `CandidateProcessChangePreQualificationStatus`, `CandidateProcessAdministrativeClosing`, `CandidateProcessDocumentAdd`, `CandidateProcessDocumentDelete`, `CandidateProcessHiringCreateUpdate` |
| **Entrevista** | `InterviewCreate`, `InterviewCanUpdate`, `InterviewChangeStatus`, `InterviewComplete`, `InterviewCopyOldInterviewData`, `InterviewValidate`, `InterviewHasPreviousInterviews`, `InterviewIsStepAllowed`, `InterviewIsNotificationMarkAsRead`, `InterviewScheduleUpdate` |
| **Passos de Entrevista** | `InterviewStepCareerUpdate`, `InterviewStepSkillsUpdate`, `InterviewStepSkillsUpdateComments`, `InterviewStepSalaryUpdate`, `InterviewStepAcademicUpdate`, `InterviewStepProfessionalUpdate`, `InterviewStepWhyChangeUpdate` |
| **Validações** | `InterviewCareerValidation`, `InterviewCareerValidationFinal`, `InterviewCertificationValidate`, `InterviewProfessionalValidation`, `InterviewSalaryValidation`, `InterviewSkillValidation`, `TaskValidate`, `ParameterValueValidate`, `CandidateValidate` |
| **Certificações / Cursos** | `CertificateOptionsCreate`, `CertificateOptionsUpdate`, `CertificationOptionsDelete`, `CertificationCandidateCreate`, `CertificationCandidateUpdate`, `CertificationCandidateDelete`, `InterviewCertificationCreate`, `InterviewCertificationUpdate`, `InterviewCertificationDelete`, `InterviewCourseCreate`, `InterviewCourseUpdate`, `InterviewCourseDelete` |
| **Competências** | `InterviewSkillCreate`, `InterviewSkillUpdate`, `InterviewSkillDelete`, `InterviewSecondaryResponsabilityCreateOrUpdate`, `InterviewSecondaryResponsabilityDelete` |
| **Carreira** | `InterviewProfessionalCareerCreate`, `InterviewProfessionalCareerUpdate`, `InterviewProfessionalCareerDelete`, `CareerOptionsCreate`, `CareerOptionsUpdate`, `CareerOptionsDelete`, `CareerOptionsUploadFromFile` |
| **Proposta Template** | `ProposalTemplateCreateSave`, `ProposalTemplateUpdate`, `ProposalTemplateDelete`, `ProposalTemplateBinaryDataCreate`, `ProposalTemplateFieldCreateUpdate`, `ProposalTemplateFieldsDelete`, `ProposalTemplateSalutationCreateUpdate`, `ProposalTemplateSalutationDelete`, `ProposalTemplateSignatureCreateSave`, `ProposalTemplateEntityList`, `ProposalTemplateEntityAttrList`, `ProposalTemplateEntityRecord`, `ProposalTemplateEntityAttrRecord` |
| **Campanhas** | `CampaignsCreate`, `CampaignsUpdate`, `CampaignsDelete`, `DeactivateOldCampaigns` |
| **Perfil / Parâmetros** | `PerfilCreate`, `PerfilCreateCandidate`, `PerfilUpdate`, `PerfilParametersCreate`, `PerfilParametersUpdate`, `PerfilParametersDelete`, `PefilDelete`, `ChangePerfilActiveStatus`, `NewParameterValueFromRequest`, `ApproveNewParameterRequest`, `RejectNewParameterRequest`, `DeleteParameterRequest`, `ChangeNewParameterRequest` |
| **Tarefas** | `TaskCreate`, `TaskUpdate`, `TaskValidate` |
| **Status / Workflow** | `ChangeStatusToConclude`, `ChangeStatusToPending`, `ChangeStatusToInExecution`, `ChangeStatusToAssigned`, `ChangeStatusToCancelled`, `ChangeActiveStatus` |
| **Utilitários** | `Date_GetMonthName`, `GetEntityByName`, `GetEntityAttrByName`, `GetAnalisysDeadline`, `GetIgnoredCandidateListDeadline`, `LanguageLocalPT`, `LanguageLocalES`, `LanguageLocalEN`, `ClearTestValues` |
| **Timer Action** | `CandidateOperationsTimer` |

#### Timers (2)

| Timer | Descrição | Schedule |
|-------|-----------|----------|
| **Timer 1** | Verifica se candidatos têm entrevista submetida há mais de X dias e marca `IsAvailableForAnalisys = True`. Cria entrada em `CandidateOperation` com tipo `AvailableForAnalisys`. | 00:15 |
| **Timer 2** | Encerramento administrativo de processos — executa `CandidateProcessAdministrativeClosing`. | 01:00 |

#### Structures (2)

`ProposalTemplateEntity`, `ProposalTemplateEntityAttr`

#### Site Properties

`TenantId`, `TenantName`, `AnalisysDeadline`, `MaximumCandidateProcessDocumentSize`

#### Session Variables (CS)

`Username`, `Locale`, `TerminalType`, `MobilePhone`

---

### Quando Consultar Cada Módulo

| Tarefa | Módulo(s) a consultar |
|--------|-----------------------|
| Modelo de dados (entities, atributos, FKs) | `SmartInterviews_CS.xml` |
| Lógica de negócio de candidatos e processos | `SmartInterviews_CS.xml` |
| Server Actions de negócio | `SmartInterviews_CS.xml` |
| Timers e processos background | `SmartInterviews_CS.xml` |
| Ecrãs e fluxos de interface | `SmartInterviews.xml` |
| Blocos de layout e componentes visuais | `SmartInterviews.xml` |
| Roles e permissões | `SmartInterviews.xml` |
| Server Actions utilitárias de UI | `SmartInterviews.xml` |
| Fluxo de entrevista (steps, wizard) | `SmartInterviews.xml` + `SmartInterviews_CS.xml` |
| Geração de proposta salarial | `SmartInterviews.xml` (GenerateProposal) + `SmartInterviews_CS.xml` (ProposalTemplate*) |
| Configurações e parâmetros de sistema | `SmartInterviews_CS.xml` (SiteProperties, ParameterTable) |

---

## Code Style

- **Server Actions**: Use `Entity + Action` naming convention (e.g., `CandidateCreate`, `InterviewStepSkillsUpdate`, `ProposalTemplateCreateSave`).
- **CSS Classes**: Follow OutSystems utility class patterns (`OSFillParent`, `ThemeGrid_Width`, `OSInline`).
- **XML Edits**: When modifying OutSystems XML, preserve the existing structure, namespaces, and key ordering. Never reformat the entire XML — only change the targeted elements.
- **Naming**: Nomes técnicos (entities, atributos, actions, variables) em Inglês. Labels, mensagens ao utilizador e ErrorMessage em Português.

## Conventions

- Always preserve OutSystems XML metadata (version, hash, environment keys). These are critical for re-importing modules.
- Entity relationships use OutSystems foreign key references — do not manually alter `RecordDefinition` or `EntityAttribute` IDs.
- When suggesting logic changes, describe them in terms of OutSystems constructs (Server Actions, Client Actions, Aggregates, Screen Actions) rather than raw code.
- Documentation and comments should be in **Portuguese** to match the team's working language.
- Todas as entidades de negócio devem incluir atributos de auditoria: `CreatedOn`, `CreatedBy`, `UpdatedOn`, `UpdatedBy`, `IsActive`.

## Build and Test

- This project is built and deployed via **OutSystems Service Studio / Service Center**. There is no CLI build or test command.
- To validate changes, import the modified XML back into Service Studio and publish.

---

## Agents, Skills e Instruções

Este projeto disponibiliza agentes especializados, skills e instruções para suportar a manutenção e evolução da aplicação.

### Agentes (`.github/agents/`)

| Agente | Invocação | Propósito | Ferramentas | Quando Usar |
|--------|-----------|-----------|-------------|-------------|
| **Analista Funcional** | `@functional-analyst` | Análise funcional de User Stories: requisitos, regras de negócio, critérios de aceitação | read, search, web, agent | User Stories novas, pedidos de evolução funcional, levantamento de requisitos |
| **Analista Técnico** | `@technical-analyst` | Análise técnica e plano de implementação mapeado a construtos OutSystems | read, search, web, agent, edit | Após análise funcional, criar plano de implementação, design técnico |
| **Analista de Incidentes** | `@incident-analyst` | Diagnóstico de erros, triagem (bug vs regra de negócio), plano de correção | read, search, web, agent, edit | Bugs reportados, comportamentos inesperados, diagnóstico de problemas |

#### Workflow: Evolução (User Stories)
1. Invocar `@functional-analyst` com a User Story
2. O Analista Funcional produz a análise funcional (requisitos, regras, impacto)
3. Automaticamente invoca `@technical-analyst` para a análise técnica (entities, actions, screens, plano de tarefas)
4. Ambos validam com a skill `outsystems-best-practices`

#### Workflow: Incidentes (Erros)
1. Invocar `@incident-analyst` com a descrição do erro
2. O Analista de Incidentes diagnostica e classifica (erro vs regra de negócio)
3. Se for erro, produz plano de correção validado com boas práticas OutSystems

### Skills (`.claude/skills/`)

| Skill | Ficheiro | Propósito | Quando é Necessária | Dependências |
|-------|----------|-----------|---------------------|--------------|
| **outsystems-best-practices** | `.claude/skills/outsystems-best-practices/SKILL.md` | Boas práticas OutSystems (arquitetura, data model, lógica, performance). Inclui sub-referências em `references/` (architecture.md, data-model.md, logic-and-performance.md). Referência externa: [OutSystems docs-product](https://github.com/OutSystems/docs-product) | Validação de soluções técnicas, revisão de código, análise técnica | Usada pelo Analista Técnico e Analista de Incidentes |
| **outsystems-module-reader** | `.claude/skills/outsystems-module-reader/SKILL.md` | Leitura e navegação de módulos OutSystems exportados em XML/OML. Define XPath patterns e estrutura XML para localizar entities, actions, screens, structures, queries, roles, traduções | Sempre que é preciso consultar o código dos módulos em `src/` | Usada por todos os agentes ao analisar código existente |
| **plantuml-diagrams** | `.claude/skills/plantuml-diagrams/SKILL.md` | Criação de diagramas técnicos em PlantUML (sequência, classes, atividades, componentes, estados, ER, deployment). Inclui regras específicas para diagramas de fluxo de Server/Client Actions OutSystems (condições completas nos Ifs, atribuições nos Assigns) | Quando é pedido um diagrama técnico ou documentação visual | Independente |

### Instruções (`.github/instructions/`)

| Instrução | Ficheiro | Propósito | Aplicada a |
|-----------|----------|-----------|------------|
| **Planos de Implementação** | `.github/instructions/implementation-plan.instructions.md` | Terminologia OutSystems em Service Studio, formato de tarefas, operações comuns (criar entity, action, etc.), naming conventions, documentação de entidades e contratos de Server Actions, processo de traduções | `.github/agents/**` (Analista Técnico e Analista de Incidentes) |

### Documentação Existente (`docs/outputs/`)

A pasta `docs/outputs/` está disponível para documentação gerada (análises funcionais, planos de implementação, análises de incidentes). Atualmente vazia — os documentos são criados à medida que os agentes produzem análises.
