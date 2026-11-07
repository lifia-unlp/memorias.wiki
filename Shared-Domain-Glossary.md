# Shared Domain Glossary

This document serves as the single, authoritative, evidence-based source of truth for terminology and data models used across the **Memorias** applications (`memorias-web` and `memorias-copilot`). All specifications, user stories, user interfaces, database fields, and scenarios must align strictly with the definitions below.

---

## 🏛️ Architectural Note: Domain-Driven Design (DDD)
The **Memorias** suite of applications adheres strictly to **Domain-Driven Design (DDD)** principles to maintain clean, decoupled boundaries between different layers of the software ecosystem. 

Concepts and entities are conceptually separated into distinct **Bounded Contexts** to prevent domain pollution. This separation ensures that the **Core Domain** (which captures the real-world logic of the academic research laboratory) remains isolated from generic cross-cutting implementation concerns like authentication, system configurations, and auditing. This clean separation explains why the read-only **Memorias Copilot** can operate seamlessly on the Core Domain Bounded Context without dragging along authentication or database audit details.

---

## 📚 Bounded Context Index

### 1. [Core Domain Bounded Context (Core Domain Models)](#core-domain-context)
*The pure business space representing the academic laboratory. Shared directly between both `memorias-web` and `memorias-copilot`.*
* [Member (Miembro)](#member)
* [Project (Proyecto)](#project)
* [Thesis (Tesis)](#thesis)
* [Scholarship (Beca)](#scholarship)
* [Publication (Publicación)](#publication)
* [Report (Reporte)](#report)
* [Follow-Up Item (Item de Seguimiento)](#followupitem)
* [Follow-Up History (Historial de Seguimiento)](#followuphistory)

### 2. [Identity & Access Management (IAM) Bounded Context (Generic Subdomain)](#iam-context)
*Generic security, user, and session layers specific to application access. Utilized by `memorias-web`.*
* [User (Usuario)](#user)
* [Role (Rol)](#role)

### 3. [Supporting & System Administration Context](#admin-context)
*Cross-cutting infrastructure logs, options lookup systems, and administrative templates.*
* [System Option (Opción del Sistema)](#system-option)
* [Audit Log (Log de Auditoría)](#audit-log)
* [System Setting (Ajuste del Sistema)](#system-setting)

---

<a id="core-domain-context"></a>
# 🟢 Core Domain Bounded Context

The Core Domain models represent the real-world entities and workflows of an academic scientific laboratory. These business structures are decoupled from authentication, tracking researcher profiles, deliverables, and publications.

<a id="member"></a>
## Member (Miembro)
* **Definition**: The professional record of a research lab member, containing biography, academic positions, CV notes, and research relations.
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L78-127`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L78-L127)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the member record. | `[Observed]` L79 |
| `firstName` | `String` | Required | First name of the member. | `[Observed]` L80 |
| `lastName` | `String` | Required | Last name of the member. | `[Observed]` L81 |
| `slug` | `String` | Unique | Readable slug for URL routes (manually editable). | `[Observed]` L83 |
| `startDate` | `DateTime?` | Optional, Date-only | Joining date of the member in the laboratory. | `[Observed]` L86 |
| `endDate` | `DateTime?` | Optional, Date-only | Leaving date of the member from the laboratory. | `[Observed]` L87 |
| `highestDegree` | `String?` | Optional | Highest academic degree obtained. | `[Observed]` L90 |
| `coursesAtUNLP` | `String?` | Optional | Courses taught/taken at UNLP. | `[Observed]` L91 |
| `positionAtLab` | `String?` | Configurable list reference | Position category inside the laboratory. | `[Observed]` L92 |
| `positionAtUnlp` | `String?` | Configurable list reference | Academic position category at UNLP. | `[Observed]` L93 |
| `category` | `String?` | Optional | National research category. | `[Observed]` L94 |
| `sicadiCategory` | `String?` | Optional | SICADI categorization rank. | `[Observed]` L95 |
| `positionAtCIC` | `String?` | Configurable list reference | Position rank at the CIC (Comisión de Investigaciones Científicas). | `[Observed]` L96 |
| `positionAtCONICET`| `String?` | Configurable list reference | Position rank at CONICET. | `[Observed]` L97 |
| `personalEmail` | `String?` | Optional | Personal email address. | `[Observed]` L100 |
| `institutionalEmail`| `String?` | Optional | Institutional email address. | `[Observed]` L101 |
| `phone` | `String?` | Optional | Contact phone number. | `[Observed]` L102 |
| `webPage` | `String?` | Optional | Personal website URL. | `[Observed]` L103 |
| `orcid` | `String?` | Optional | ORCID profile identifier URL. | `[Observed]` L104 |
| `dblpProfile` | `String?` | Optional | DBLP bibliography URL. | `[Observed]` L105 |
| `googleResearchProfile`| `String?` | Optional | Google Scholar profile URL. | `[Observed]` L106 |
| `researchGateProfile`| `String?` | Optional | ResearchGate profile URL. | `[Observed]` L107 |
| `shortCvInSpanish`| `String?` | Optional, Rich text | CV bio summary in Spanish. | `[Observed]` L110 |
| `shortCvInEnglish`| `String?` | Optional, Rich text | CV bio summary in English. | `[Observed]` L111 |
| `interestsInEnglish`| `String?` | Optional, Rich text | Research interests keywords/bio in English. | `[Observed]` L112 |
| `interestsInSpanish`| `String?` | Optional, Rich text | Research interests keywords/bio in Spanish. | `[Observed]` L113 |
| `affiliations` | `String?` | Optional | Institutional affiliations text. | `[Observed]` L114 |
| `notes` | `String?` | Optional | Private/public internal notes. | `[Observed]` L115 |
| `avatarUrl` | `String?` | Optional | Photo profile avatar link. | `[Observed]` L116 |
| `tags` | `String[]` | Array of Strings | Arbitrary classification tags. | `[Observed]` L117 |

### Relationships
* **User**: One-to-One (Optional) -> Links to a registered system [User](#user) account in the IAM Bounded Context.
* **Projects**: Many-to-Many -> [Projects](#project) the member participates in.
* **Theses**: Many-to-Many -> [Theses](#thesis) the member directs, co-directs, or authors.
* **Scholarships**: Many-to-Many -> [Scholarships](#scholarship) held or directed by the member.
* **Publications**: Many-to-Many -> [Publications](#publication) authored or co-authored by the member.

---

<a id="project"></a>
## Project (Proyecto)
* **Definition**: A formal research initiative funded by an external agency, consisting of a title, code, directors, and associated members.
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L129-153`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L129-L153)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the project. | `[Observed]` L130 |
| `title` | `String` | Required | Official title of the project. | `[Observed]` L131 |
| `code` | `String?` | Optional | Official project/funding code. | `[Observed]` L132 |
| `slug` | `String` | Unique | Route identifier slug. | `[Observed]` L133 |
| `startDate` | `DateTime?` | Optional, Date-only | Project startup date. | `[Observed]` L134 |
| `endDate` | `DateTime?` | Optional, Date-only | Project closure date. | `[Observed]` L135 |
| `director` | `String?` | Optional | Name of the primary project director(s). <br>**Legacy DB Constraint**: Although singular in database naming to avoid migration impacts, this field is conceptually plural and may contain multiple directors' names. | `[Observed]` L136 |
| `coDirector` | `String?` | Optional | Name of the project co-director(s). <br>**Legacy DB Constraint**: Although singular in database naming to avoid migration impacts, this field is conceptually plural and may contain multiple co-directors' names. | `[Observed]` L137 |
| `responsibleGroup`| `String?` | Optional | Operating research group responsible for the project. | `[Observed]` L138 |
| `fundingAgency`| `String?` | Optional | External organization funding this project. | `[Observed]` L139 |
| `amount` | `String?` | Optional | Amount of research funding granted. | `[Observed]` L140 |
| `summary` | `String?` | Optional, Rich text | Brief description/summary of the project. | `[Observed]` L141 |
| `website` | `String?` | Optional | External project homepage link. | `[Observed]` L142 |
| `tags` | `String[]` | Array of Strings | Categories and keywords. | `[Observed]` L144 |
| `featured` | `Boolean` | Default: `false` | Highlights this project on the portal home. | `[Observed]` L145 |

### Relationships
* **Members**: Many-to-Many -> [Members](#member) participating in this project.
* **Theses**: Many-to-Many -> [Theses](#thesis) linked to or supported by this project.
* **Scholarships**: Many-to-Many -> [Scholarships](#scholarship) funded under this project.
* **Publications**: Many-to-Many -> [Publications](#publication) generated by this project.

---

<a id="thesis"></a>
## Thesis (Tesis)
* **Definition**: An academic thesis conducted within the laboratory, tracking the student, directors, start/end dates, and completion progress.
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L155-182`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L155-L182)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the thesis. | `[Observed]` L156 |
| `title` | `String` | Required | Title of the thesis. | `[Observed]` L157 |
| `slug` | `String` | Unique | Route identifier slug. | `[Observed]` L158 |
| `career` | `String?` | Optional | Academic career name. | `[Observed]` L159 |
| `level` | `String?` | Configurable list reference | Academic level (e.g. PhD, Masters, Grade). | `[Observed]` L160 |
| `student` | `String?` | Optional | Name of the student authoring the thesis. | `[Observed]` L161 |
| `director` | `String?` | Optional | Name of the thesis director(s). <br>**Legacy DB Constraint**: Although singular in database naming to avoid migration impacts, this field is conceptually plural and may contain multiple directors' names. | `[Observed]` L162 |
| `coDirector` | `String?` | Optional | Name of the thesis co-director(s). <br>**Legacy DB Constraint**: Although singular in database naming to avoid migration impacts, this field is conceptually plural and may contain multiple co-directors' names. | `[Observed]` L163 |
| `otherAdvisors`| `String?` | Optional | Other thesis advisors or committee members. | `[Observed]` L164 |
| `startDate` | `DateTime?` | Optional, Date-only | Research startup date. | `[Observed]` L165 |
| `endDate` | `DateTime?` | Optional, Date-only | Defense or graduation date. | `[Observed]` L166 |
| `summary` | `String?` | Optional, Rich text | Brief thesis abstract. | `[Observed]` L167 |
| `reportUrl` | `String?` | Optional | Link to download the thesis document or report. | `[Observed]` L168 |
| `progress` | `Int?` | Optional (10 to 100 in steps of 10) | Progress completion percentage. | `[Observed]` L169 |
| `keywords` | `String?` | Optional | Search keywords. | `[Observed]` L170 |
| `website` | `String?` | Optional | Project or thesis details webpage. | `[Observed]` L171 |
| `tags` | `String[]` | Array of Strings | Categories and keywords. | `[Observed]` L173 |
| `featured` | `Boolean` | Default: `false` | Highlights this thesis on the home view. | `[Observed]` L174 |

### Relationships
* **Members**: Many-to-Many -> [Members](#member) participating in this thesis (student, directors, advisors).
* **Projects**: Many-to-Many -> Associated research [Projects](#project).
* **Publications**: Many-to-Many -> [Publications](#publication) generated from this thesis.
* **Scholarships**: Many-to-Many -> [Scholarships](#scholarship) linked to this thesis.

---

<a id="scholarship"></a>
## Scholarship (Beca)
* **Definition**: An academic scholarship or fellowship awarded to a lab student, funded by an agency (like CONICET or CIC) to support their research.
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L184-204`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L184-L204)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the scholarship. | `[Observed]` L185 |
| `title` | `String` | Required | Title or type name of the scholarship. | `[Observed]` L186 |
| `slug` | `String` | Unique | Route identifier slug. | `[Observed]` L187 |
| `type` | `String?` | Configurable list reference | Category type of scholarship. | `[Observed]` L188 |
| `student` | `String?` | Optional | Student holding the scholarship. | `[Observed]` L189 |
| `director` | `String?` | Optional | Primary scholarship director(s). <br>**Legacy DB Constraint**: Although singular in database naming to avoid migration impacts, this field is conceptually plural and may contain multiple directors' names. | `[Observed]` L190 |
| `coDirector` | `String?` | Optional | Scholarship co-director(s). <br>**Legacy DB Constraint**: Although singular in database naming to avoid migration impacts, this field is conceptually plural and may contain multiple co-directors' names. | `[Observed]` L191 |
| `fundingAgency`| `String?` | Optional | External organization financing the fellowship. | `[Observed]` L192 |
| `startDate` | `DateTime?` | Optional, Date-only | Fellowship activation date. | `[Observed]` L193 |
| `endDate` | `DateTime?` | Optional, Date-only | Fellowship completion date. | `[Observed]` L194 |
| `summary` | `String?` | Optional | Description or terms of the scholarship. | `[Observed]` L195 |
| `tags` | `String[]` | Array of Strings | Categories and keywords. | `[Observed]` L197 |

### Relationships
* **Members**: Many-to-Many -> [Members](#member) holding or directing this scholarship.
* **Projects**: Many-to-Many -> [Projects](#project) associated with the funding.
* **Theses**: Many-to-Many -> [Theses](#thesis) supported by this scholarship.

---

<a id="publication"></a>
## Publication (Publicación)
* **Definition**: An academic article, conference proceeding, or book chapter authored by laboratory members, backed by structured BibTeX records.
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L206-231`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L206-L231)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the publication. | `[Observed]` L207 |
| `slug` | `String` | Unique | Route identifier slug. | `[Observed]` L208 |
| `type` | `String` | Required | BibTeX category type (e.g. `article`, `inproceedings`). | `[Observed]` L211 |
| `title` | `String` | Required | Title of the publication. | `[Observed]` L212 |
| `authors` | `String` | Required | Plaintext string of authors. | `[Observed]` L213 |
| `year` | `Int` | Required | Publication calendar year. | `[Observed]` L214 |
| `ranking` | `String?` | Optional | Journal ranking index (e.g., Q1, CORE A). | `[Observed]` L217 |
| `selfArchivingUrl`| `String?` | Optional | Link to download the PDF manuscript directly. | `[Observed]` L218 |
| `bibtexData` | `Json` | Required, JSON | Raw BibTeX object structure backing this publication. | `[Observed]` L221 |
| `tags` | `String[]` | Array of Strings | Categories and keywords. | `[Observed]` L223 |
| `featured` | `Boolean` | Default: `false` | Highlights this publication on the home view. | `[Observed]` L224 |

### Relationships
* **Members**: Many-to-Many -> Laboratory [Members](#member) co-authoring the publication.
* **Projects**: Many-to-Many -> Generating research [Projects](#project).
* **Theses**: Many-to-Many -> Supporting [Theses](#thesis).

---

<a id="report"></a>
## Report (Reporte)
* **Definition**: A Core Domain entity representing a custom report document (e.g. annual lab memory, specific project reports, or ad-hoc cv profiles). It dynamically structures, filters, and selects core domain data (publications, members, theses, etc.) based on saved configurations.
* **Confidence Level**: `[Observed] (Conceptual Core Domain mapping)`
* **Evidence**: [`schema.prisma:L261-269`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L261-L269)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the report. | `[Observed]` L262 |
| `title` | `String` | Required | Title of the report. | `[Observed]` L263 |
| `blocks` | `Json` | Required, JSON | Array layout definition of filtering report blocks (captures filtering, grouping, and selection criteria). | `[Observed]` L264 |
| `userId` | `String` | Foreign Key | Owner ID who created the report template. | `[Observed]` L265 |

### Relationships
* **User**: Many-to-One -> Belongs to the registered [User](#user) in the IAM context who designed and owns the report template.

---

<a id="followupitem"></a>
## Follow-Up Item (Item de Seguimiento)
* **Definition**: A Core Domain entity representing a planned research initiative, draft publication, or candidate grant/thesis under tracking. It holds statuses and logs changes and notes discussed in follow-up meetings, eventually materializing into a core entity.
* **Confidence Level**: `[Inferred]`
* **Evidence**: Proposed and approved requirements for tracking meetings.

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the follow-up item. | `[Inferred]` |
| `title` | `String` | Required | Title or idea summary of the item. | `[Inferred]` |
| `description` | `String?` | Optional | Sentence or short description of the idea/plan. | `[Inferred]` |
| `category` | `FollowUpCategory` | Enum | The category of the item (`PUBLICATION`, `PROJECT`, `THESIS`, `SCHOLARSHIP`). | `[Inferred]` |
| `status` | `FollowUpStatus` | Enum | Current tracking status of the item. | `[Inferred]` |
| `archived` | `Boolean` | Default: `false` | Status indicating if the item is archived and hidden from active boards. | `[Inferred]` |

### Relationships
* **Owners**: Many-to-Many -> [Members](#member) assigned as owners responsible for tracking and updating this item.
* **Materialized Entity**: One-to-One (Optional) -> Link to the concrete materialized core entity (`Publication`, `Project`, `Thesis`, or `Scholarship`) once completed.
* **History**: One-to-Many -> Log of status transitions and meeting comments (`FollowUpHistory`).

---

<a id="followuphistory"></a>
## Follow-Up History (Historial de Seguimiento)
* **Definition**: A Core Domain entity that records a single status transition and associated meeting notes for a `FollowUpItem`.
* **Confidence Level**: `[Inferred]`
* **Evidence**: Proposed and approved requirements for tracking meetings.

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the history entry. | `[Inferred]` |
| `followUpItemId` | `String` | Foreign Key | The associated follow-up item. | `[Inferred]` |
| `fromStatus` | `FollowUpStatus` | Enum | State of the item prior to the update. | `[Inferred]` |
| `toStatus` | `FollowUpStatus` | Enum | State of the item after the update. | `[Inferred]` |
| `notes` | `String?` | Optional | Comments, news, or meeting notes logged during this change. | `[Inferred]` |
| `meetingDate` | `DateTime` | Default: `now()` | The timestamp when the update was recorded. | `[Inferred]` |
| `loggedById` | `String?` | Foreign Key | The [User](#user) on whose behalf the update is reported and who presents it in the meeting; not necessarily the account that entered the text. | `[Observed]` |

### Relationships
* **Follow-Up Item**: Many-to-One -> The parent [Follow-Up Item](#followupitem) this log entry belongs to.
* **Logged By**: Many-to-One (Optional) -> The [User](#user) represented by this update and responsible for presenting it. Assigned automatically to the logged-in [User](#user) when creating an update. Changeable through "On behalf of" only while editing an existing entry, by any active [User](#user). Existing assignments retain their value. The original writer is not separately preserved. `[Observed]` Evidence: `follow-up/actions.ts`, `FollowUpClient.tsx`, `MeetClient.tsx`.

---

<a id="iam-context"></a>
# 🔵 Identity & Access Management (IAM) Bounded Context

The Identity & Access Management models represent a Generic Subdomain containing the technical logic for user registration, multi-provider secure login sessions, and basic site navigation permissions. Decoupled from the Core Domain, these entities exist purely to authenticate and authorize individuals.

<a id="user"></a>
## User (Usuario)
* **Definition**: An authenticated identity registered in the system. Users must be explicitly activated by an administrator before gaining access. A User may optionally link to a physical [Member](#member) profile.
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L12-35`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L12-L35), [`auth.ts`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.ts)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the user account. | `[Observed]` schema.prisma L13 |
| `email` | `String` | Unique | Login email credential. | `[Observed]` schema.prisma L14 |
| `name` | `String?` | Optional | Visual name. | `[Observed]` schema.prisma L15 |
| `role` | `Role` | Default: `USER` | Authorization tier of the user. | `[Observed]` schema.prisma L16 |
| `active` | `Boolean` | Default: `false` | Access control status. Must be toggled to `true` by an admin. | `[Observed]` schema.prisma L17 |
| `emailVerified` | `DateTime?` | Optional | Verification timestamp. | `[Observed]` schema.prisma L18 |
| `image` | `String?` | Optional | Profile image URL. | `[Observed]` schema.prisma L19 |
| `notificationEmail` | `String?` | Optional | Target email address to send notifications. | `[Observed]` schema.prisma L24 |
| `avatarUrl` | `String?` | Optional | Dedicated custom avatar link. | `[Observed]` schema.prisma L25 |
| `digestEmails` | `Boolean` | Default: `false` | Preference toggle to receive digest summaries. | `[Observed]` schema.prisma L26 |
| `immediateNotifications`| `Boolean` | Default: `true` | Preference toggle to receive real-time notifications. | `[Observed]` schema.prisma L27 |
| `memberId` | `String?` | Unique, Foreign Key | Optional reference linking the user account to a physical [Member](#member). | `[Observed]` schema.prisma L29-30 |

### Relationships
* **Member**: One-to-One (Optional) -> Links to a [Member](#member) profile in the Core Domain.
* **Accounts**: One-to-Many -> Supporting OAuth provider credentials.
* **Sessions**: One-to-Many -> Login sessions.
* **Reports**: One-to-Many -> Custom reports created by the user.

---

<a id="role"></a>
## Role (Rol)
* **Definition**: An enumeration specifying the administrative and functional authorization tiers of a system [User](#user).
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L37-41`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L37-L41)

### Values
| Enum Value | Description |
| :--- | :--- |
| `USER` | Basic authenticated user. Links to a personal [Member](#member) profile. |
| `EDITOR` | Privileged user with rights to create, update, and manage global records. |
| `ADMIN` | Global administrator. Authorizes pending user accounts, views audit logs, and edits options. |

---

<a id="admin-context"></a>
# 🟡 Supporting & System Administration Context

The Supporting and System Administration Context contains supporting subdomains and cross-cutting infrastructural concerns necessary to run and configure the application, persist logs, and edit forms.

<a id="system-option"></a>
## System Option (Opción del Sistema)
* **Definition**: A configurable list value utilized to populate select inputs across the application (e.g. lab positions, academic ranks).
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L233-240`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L233-L240)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the option. | `[Observed]` L234 |
| `listName` | `String` | Compounded Unique with `value` | Identifier key of the options list (e.g. `positionAtLab`, `thesisLevel`). | `[Observed]` L235 |
| `value` | `String` | Compounded Unique with `listName` | Configurable label value of the dropdown option. | `[Observed]` L236 |

---

<a id="audit-log"></a>
## Audit Log (Log de Auditoría)
* **Definition**: A transactional record capture that logs CRUD operations executed inside the portal, detailing who modified which entity and when.
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L242-252`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L242-L252)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `id` | `String` | Primary Key, UUID | Unique identifier of the log entry. | `[Observed]` L243 |
| `action` | `String` | Required | CRUD operation type (`CREATE`, `UPDATE`, `DELETE`). | `[Observed]` L244 |
| `entityType` | `String` | Required | Target entity type (`Member`, `Project`, `Thesis`, etc.). | `[Observed]` L245 |
| `entityId` | `String` | Required | Target entity ID. | `[Observed]` L246 |
| `entitySlug` | `String?` | Optional | Target entity stable URL slug. | `[Observed]` L247 |
| `userId` | `String?` | Optional | Account ID executing the change. | `[Observed]` L248 |
| `userEmail` | `String?` | Optional | Account email executing the change. | `[Observed]` L249 |
| `details` | `String?` | Optional, Text | Descriptive text of edited fields and changes. | `[Observed]` L250 |
| `createdAt` | `DateTime` | Default: `now()` | Log creation date. | `[Observed]` L251 |

---

<a id="system-setting"></a>
## System Setting (Ajuste del Sistema)
* **Definition**: A simple key-value store in the database enabling global site configuration variables.
* **Confidence Level**: `[Observed]`
* **Evidence**: [`schema.prisma:L254-259`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L254-L259)

### Attributes & Fields
| Field Name | Data Type | Constraints / Attributes | Description | Evidence & Confidence |
| :--- | :--- | :--- | :--- | :--- |
| `key` | `String` | Primary Key | Variable identification key. | `[Observed]` L255 |
| `value` | `String` | Required, Text | Variable string value. | `[Observed]` L256 |
