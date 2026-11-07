# Requirements Specification for Memorias Web

This document outlines the authoritative, evidence-based requirements specification for the **Memorias Web** application. All details are reverse-engineered directly from observable user interfaces, source code models, configuration schemas, and server-side components.

---

## 🏛️ Adherence to Domain-Driven Design (DDD)
The **Memorias** ecosystem adheres to Domain-Driven Design (DDD) principles. The requirements and data models in this document distinguish clearly between:
* **Core Bounded Context**: Core research assets (`Member`, `Project`, `Thesis`, `Scholarship`, `Publication`, `Report`) shared with the Copilot companion.
* **Identity & Access Management (IAM) Bounded Context**: Generic security, authentication, and user access models (`User`, `Role`).
* **Supporting System Context**: Dynamic configurations and administrative tracking tools (`SystemOption`, `AuditLog`, `SystemSetting`).

---

## 📚 Module A: Authentication, Access Control, and Preferences

This module covers the registration, OAuth sign-in, admin authorization check, role enforcement, and personalization preferences of the portal.

---

### 1. Application Overview (Module A)
The system manages secure user sessions using the NextAuth engine, supporting OAuth providers (GitHub, Google, Microsoft, and ORCID) alongside a local credentials backdoor strictly reserved for local development environments. It isolates security profiles from actual laboratory member profiles, enforcing a pending review gate for newly registered users before granting them access to system assets.

---

### 2. User Roles
The following roles are programmatically defined and enforced within the IAM Context:
* **`[Observed]` ADMIN (Administrador)**:
  * **Permissions**: Accesses all management screens, reviews and activates pending accounts, edits configurable list options (`SystemOption`), edits global `SystemSetting` keys, and views the complete `AuditLog` history.
  * **Default Allocation**: Automatically assigned to the first registered user in the database.
* **`[Observed]` EDITOR (Editor)**:
  * **Permissions**: Privileged database curator. Allowed to view, create, edit, and link core research entities (`Member`, `Project`, `Thesis`, `Scholarship`, `Publication`, `Report`).
* **`[Observed]` USER (Usuario)**:
  * **Permissions**: Standard user profile. Once activated, allows viewing dashboards and managing personal preferences (linking their login account to an official `Member` profile, updating notifications, etc.).
  * **Default Allocation**: Assigned to all subsequent user registrations (after the first user).

---

### 3. Bounded Models & Glossary Alignment
All entities mapped in this specification correspond strictly to the definitions and anchors located on the authoritative Wiki [**Shared Domain Glossary**](Shared-Domain-Glossary):
* **[User (Usuario)](Shared-Domain-Glossary#user)**: Represents an authenticated identity.
* **[Role (Rol)](Shared-Domain-Glossary#role)**: Authorization tier identifier.
* **[Member (Miembro)](Shared-Domain-Glossary#member)**: Professional profile matching a researcher.
* **[System Setting (Ajuste del Sistema)](Shared-Domain-Glossary#system-setting)**: Global system settings.

---

### 4. Screen Inventory

#### Screen A1: Sign In Page (`/auth/signin`)
* **Purpose**: Secure entry point for authentication and session initiation.
* **Observable Interface Widgets**:
  * **System Logo**: Dynamically loaded from the `SystemSetting` key `logo_url` (or placeholder if empty).
  * **OAuth Provider Buttons**: Google, GitHub, Microsoft Entra ID.
  * **Recommended Provider Callout**: High-profile ORCID login callout (highly recommended for researchers).
  * **Development Backdoor Form**: (Visible only in local development mode) input field for `Dev Email` and dropdown selector for `Dev Role` (ADMIN, EDITOR, USER).
  * **Approval Notice Panel**: Dynamic warning displaying whether admin review is active based on the `SystemSetting` `require_user_activation`.
* **Flows & Navigation**:
  * Clicking an OAuth button redirects the user to the provider's sign-in screen, returning them to the dashboard (`/`) upon success.
  * Security errors or account linking issues redirect back to `/auth/signin` with specific URL query parameters (e.g. `?error=OAuthAccountNotLinked`).

#### Screen A2: Pending Activation Page (`/pending-activation`)
* **Purpose**: Access control gate blocking inactive users from accessing private routes.
* **Observable Interface Widgets**:
  * **Pulsing Hourglass Icon**: A visual warning showing the account is in a pending queue.
  * **Authenticated User Card**: Displays the user's name, email address, and avatar image.
  * **Warning Message**: Informs the user that their account was successfully registered and is waiting for administrator review.
  * **Sign Out Button**: Logs the user out of the inactive session.
* **Flows & Navigation**:
  * If an unauthenticated client visits, they are redirected to `/auth/signin`.
  * If an activated [User](Shared-Domain-Glossary#user) visits, they are redirected to `/`.
  * Clicking "Sign Out" terminates the session and redirects to `/auth/signin`.

#### Screen A3: User Preferences Page (`/preferences`)
* **Purpose**: Self-service management panel for customization and email notifications.
* **Observable Interface Widgets**:
  * **Identity Card (Read-Only)**: Displays Display Name and Primary Login Email (fetched from NextAuth provider metadata).
  * **Notification Email**: Text input field (defaults to login email if empty).
  * **Custom Avatar URL**: Text input field to override the OAuth avatar image.
  * **Linked Profile (Read-Only)**: Text field displaying the mapped [Member](Shared-Domain-Glossary#member) profile name (or *"None (Unassociated)"*).
  * **Theme Mode Selector**: Dropdown menu containing LIFIA Institutional Style, Light Mode, Dark Mode, and Custom Palette.
  * **Custom Color Pickers**: (Visible only if *Custom Palette* is selected) input widgets to select primary and secondary HEX colors.
  * **Digest Toggle**: Switch to opt-in to digest email updates.
  * **Immediate Notifications Toggle**: Switch to opt-in to instant email alerts for changes on linked assets.
* **Flows & Navigation**:
  * Clicking "Cancel" redirects the user to `/`.
  * Clicking "Save Preferences" invokes the backend Server Action, updates the database, reloads the browser, and refreshes the NextAuth session.

---

### 5. Requirements-Analysis Scenarios

#### Scenario A1: Authenticate User via ORCID (OIDC)
* **Actor**: [User](Shared-Domain-Glossary#user) (Researcher)
* **Goal**: Log into the dashboard using their institutional ORCID account.
* **Preconditions**:
  * The user is on the `/auth/signin` page.
  * The ORCID OAuth credentials are validly configured in `.env`.
* **Trigger**: The actor clicks the "Continue with ORCID" recommended sign-in button.
* **Main Flow**:
  1. The system redirects the actor to the secure ORCID login gateway.
  2. The actor enters their ORCID credentials and authorizes the application.
  3. ORCID returns a validated OpenID Connect token containing sub, name, and email details.
  4. The system validates the token and matches the email against existing database users.
  5. The system creates/reloads the session cookie and redirects the actor to the home dashboard (`/`).
* **Alternative Flows**:
  * **First-Time Sign-In with Active Activation Rule**:
    * If no database record exists for the email and `require_user_activation` setting is `"true"`, the system registers the [User](Shared-Domain-Glossary#user) as `active = false` and redirects them to the `/pending-activation` screen.
  * **First-Time Sign-In on Empty Database**:
    * If the database contains no users, the system registers the [User](Shared-Domain-Glossary#user) as `role = ADMIN` and `active = true`, logging them directly into the home dashboard.
* **Error or Empty States**:
  * **ORCID No-Email Fallback**: If ORCID does not return an email, the system falls back to `<orcid-sub-id>@orcid.org` as the login email.
* **Postconditions**: The actor has a secure JWT token cookie containing their user information, and is logged into the home view or blocked on the pending gate.
* **Involved Screens**: [Sign In Page (`/auth/signin`)](#screen-a1), [Pending Activation Page (`/pending-activation`)](#screen-a2).
* **Involved Entities**: [User (Usuario)](Shared-Domain-Glossary#user), [Role (Rol)](Shared-Domain-Glossary#role), [System Setting (Ajuste del Sistema)](Shared-Domain-Glossary#system-setting).
* **Evidence**: [`auth.config.ts:L21-53`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.config.ts#L21-L53), [`auth.ts:L119-146`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.ts#L119-L146).
* **Confidence**: `[Observed]`

#### Scenario A2: Request Account Activation
* **Actor**: Inactive [User](Shared-Domain-Glossary#user)
* **Goal**: Log out or view activation queue status.
* **Preconditions**:
  * The actor is logged into an account that is not yet active (`active = false`).
* **Trigger**: The actor navigates to any private system path (e.g. `/preferences`).
* **Main Flow**:
  1. The system detects the inactive JWT cookie configuration.
  2. The system redirects the actor to `/pending-activation`.
  3. The screen renders the actor's profile details and requests them to wait for administrator approval.
  4. The actor decides to leave and clicks "Sign Out".
  5. The system terminates the active session, deletes the session cookies, and redirects the actor to `/auth/signin`.
* **Error or Empty States**:
  * If the system's auth token is invalidated/deleted from the database during review, the next page reload redirects immediately to `/auth/signin`.
* **Postconditions**: The actor's session is securely terminated, and they are returned to the sign-in portal.
* **Involved Screens**: [Pending Activation Page (`/pending-activation`)](#screen-a2), [Sign In Page (`/auth/signin`)](#screen-a1).
* **Involved Entities**: [User (Usuario)](Shared-Domain-Glossary#user).
* **Evidence**: [`pending-activation/page.tsx:L8-200`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/pending-activation/page.tsx#L8-L200).
* **Confidence**: `[Observed]`

#### Scenario A3: Bypass Login in Development Mode
* **Actor**: Developer
* **Goal**: Instantly log into the dashboard with a custom role for local testing.
* **Preconditions**:
  * The application is running in local development mode (`process.env.NODE_ENV === "development"`).
  * The actor is on the `/auth/signin` page.
* **Trigger**: The actor fills out the `Dev Email` input, selects a `Dev Role` (e.g. EDITOR), and clicks the "Dev Backdoor Login" button.
* **Main Flow**:
  1. The system bypasses external OAuth providers and invokes the local `Credentials` provider handler.
  2. The system queries the local database for a user with the provided email.
  3. If not found, the system auto-creates a new user with `active = true` and the selected role.
  4. If found, the system updates the existing user's database role to the selected role and forces `active = true`.
  5. The system generates a valid JWT token, signs the actor in, and redirects to `/`.
* **Error or Empty States**:
  * If the system is running in production mode, the Credentials authorize method returns `null`, rejecting the login.
* **Postconditions**: The developer is securely signed in with the requested mock permissions on the local database.
* **Involved Screens**: [Sign In Page (`/auth/signin`)](#screen-a1).
* **Involved Entities**: [User (Usuario)](Shared-Domain-Glossary#user), [Role (Rol)](Shared-Domain-Glossary#role).
* **Evidence**: [`auth.ts:L14-61`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.ts#L14-L61).
* **Confidence**: `[Observed]`

#### Scenario A4: Update Personal Preferences
* **Actor**: Activated [User](Shared-Domain-Glossary#user)
* **Goal**: Update their contact avatar, notification email, and subscription switches.
* **Preconditions**:
  * The actor is logged into an active session.
  * The actor is on the `/preferences` page.
* **Trigger**: The actor edits their preferences and clicks the "Save Preferences" button.
* **Main Flow**:
  1. The client-side form captures the fields: `notificationEmail`, `avatarUrl`, `digestEmails`, and `immediateNotifications`.
  2. The system invokes the secure `updateUserPreferences` server action.
  3. The server action validates the user's active session ID.
  4. The server executes a database `UPDATE` query on the `User` table for the matching ID.
  5. The server revalidates the `/preferences` layout cache.
  6. The client receives a success status and triggers a page reload (`window.location.reload()`).
  7. During reload, the NextAuth JWT callback queries the database, refreshes the JWT cookie with updated values, and displays a success alert.
* **Alternative Flows**:
  * **Optional Member Linking**: If the user's account has been linked to a physical [Member](Shared-Domain-Glossary#member) profile by an administrator, the screen displays the researcher's name as a read-only confirmation.
* **Error or Empty States**:
  * **Session Timeout**: If the user's session expires before submission, the server action rejects the query with an "Unauthorized" message, and the client displays a red error banner.
* **Postconditions**: The user's preferences are permanently updated in the database, and the active session cookie contains the new preferences.
* **Involved Screens**: [User Preferences Page (`/preferences`)](#screen-a3).
* **Involved Entities**: [User (Usuario)](Shared-Domain-Glossary#user), [Member (Miembro)](Shared-Domain-Glossary#member).
* **Evidence**: [`preferences/actions.ts:L7-34`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/preferences/actions.ts#L7-L34), [`preferences/PreferencesClient.tsx:L52-78`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/preferences/PreferencesClient.tsx#L52-L78), [`auth.ts:L72-101`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.ts#L72-L101).
* **Confidence**: `[Observed]`

---

### 6. Business Rules

#### Rule A1: Administrative Backdoor Inaccessibility (Credentials Isolation)
* **Constraint**: The `Credentials` provider (Dev Backdoor) must be rejected immediately unless `process.env.NODE_ENV` is `"development"`.
* **Evidence**: [`auth.ts:L21-23`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.ts#L21-L23)
* **Confidence**: `[Observed]`

#### Rule A2: First-User Admin Bootstrap
* **Constraint**: The very first user registering in the system is automatically granted the `ADMIN` role and marked as `active = true`, bypassing activation limits. All subsequent registrations default to the `USER` role.
* **Evidence**: [`auth.ts:L122-126`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.ts#L122-L126)
* **Confidence**: `[Observed]`

#### Rule A3: Admin Approval Enforcement Gate
* **Constraint**: If `SystemSetting` key `require_user_activation` is `"true"`, all new users (excluding the first bootstrap admin) are created as `active = false` and blocked from private routes until modified in the DB.
* **Evidence**: [`auth.ts:L127-133`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.ts#L127-L133)
* **Confidence**: `[Observed]`

#### Rule A4: Real-time JWT Session Synchronization
* **Constraint**: During every JWT callback, the system must perform a database query against the `User` table to fetch the latest authorization values (`role`, `active`, `memberId`, preferences) to ensure administrative status updates are applied instantly without requiring users to log out.
* **Evidence**: [`auth.ts:L72-101`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.ts#L72-L101)
* **Confidence**: `[Observed]`

#### Rule A5: Deleted Account Session Destruction
* **Constraint**: If a user is deleted from the database, the JWT token callback must instantly nullify their session variables (`sub = undefined`, `role = undefined`) to force logout upon their next page click.
* **Evidence**: [`auth.ts:L94-100`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/auth.ts#L94-L100)
* **Confidence**: `[Observed]`

---

### 7. Data and API Contracts

#### Server Action: `updateUserPreferences`
* **Contract Endpoint**: Server Action call in `/preferences` page.
* **Input Parameters (FormData)**:
  * `notificationEmail` (String / Null): Optional target email address.
  * `avatarUrl` (String / Null): Custom profile photo link.
  * `digestEmails` (Boolean string, "true"/"false"): Weekly summary opt-in.
  * `immediateNotifications` (Boolean string, "true"/"false"): Immediate change opt-in.
* **Outputs**:
  * Success JSON: `{ success: true }`
  * Error JSON: `{ success: false, error: string }`
* **Evidence**: [`preferences/actions.ts:L7-34`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/preferences/actions.ts#L7-L34)
* **Confidence**: `[Observed]`

---

### 8. Negative Findings
* **No Database Passwords**: Standard username/password registration or login forms are **not observed** anywhere in the code. The system relies entirely on secure OAuth providers or the local dev credentials backdoor.
* **No Self-Deactivation**: In the preferences panel, a user self-deletion or self-deactivation button is **not observed**.

---

### 9. Open Questions
* **OAuth Account Linking Policies**: If a user logs in with Google first, and then tries to log in with GitHub using the same email address, the system throws `OAuthAccountNotLinked`. We should document the exact manual merge/linking process for administrators.

---

## 📚 Module B: Member Profiles and CV Management

This module covers the public researcher directory, detailed bilingual CV resumes, profile creation, edits, dynamic dropdown academic roles, and strict referential deletion checks.

---

### 1. Application Overview (Module B)
The system exposes a public researcher directory with pagination, search tags, and a dynamic "Hide former members" filter. Behind the scenes, privileged actors (`EDITOR` and `ADMIN` roles) can create, update, and delete [Member](Shared-Domain-Glossary#member) records. Deletions are strictly governed by a referential integrity protection rule that blocks profiles from being deleted if they are linked to active research deliverables.

---

### 2. Screen Inventory

#### Screen B1: Researchers Directory Page (`/members`)
* **Purpose**: Directory catalog listing all research laboratory members.
* **Observable Interface Widgets**:
  * **Hero Banner**: Displays high-contrast title and description. Contains the "Add Researcher" button (visible only to `EDITOR` or `ADMIN`).
  * **Search Keywords Input**: Textbox filtering cards in real-time by name, position, or tags.
  * **Hide Former Members Switch**: Toggles inclusion/exclusion of past members (defined as having an `endDate` in the past). Checked by default.
  * **Position Select Dropdown**: Filters cards by dynamic laboratory roles (e.g. Director, Assistant). Options are populated directly from active positions in the database.
  * **Paging Limit Selector**: Configures pagination size (10, 20, 30, 100 items per page).
  * **Researcher Cards Grid**: Displays summaries for each researcher:
    * Avatar image (or initials fallback).
    * Name and Lab Position (linking to `/members/[slug]`).
    * Academic credentials (highest degree, CONICET rank, institutional email).
    * Tag Badge Chips: Up to 3 categorization interest badges (e.g., `#AI`, `#HCI`).
* **Flows & Navigation**:
  * Changing search inputs or dropdown selects updates URL query parameters via transitions and resets page offsets.
  * Clicking a card navigates to `/members/[slug]`.

#### Screen B2: Member Detail Page (`/members/[slug]`)
* **Purpose**: Public profile page displaying a researcher's complete curriculum summary, contacts, and linked research records.
* **Observable Interface Widgets**:
  * **Sidebar Profile Card**: Renders profile photo, name, lab position, degree details, CONICET/CIC ranks, active links (institutional/personal emails, personal website, ORCID ID), and tags.
  * **Administrative Actions Panel**: (Visible only to `EDITOR` or `ADMIN`) contains "Edit Profile" button and "Delete Member" button.
  * **Bilingual CV Tabs**: Interactive tabs (`English` and `Spanish`) switching the rendered CV bio text and research interests.
  * **Linked Assets Directories**:
    * **Related Projects**: List of linked active or past research [Projects](Shared-Domain-Glossary#project).
    * **Related Theses**: Directory of supervised or authored student [Theses](Shared-Domain-Glossary#thesis).
    * **Related Scholarships**: List of awarded student [Scholarships](Shared-Domain-Glossary#scholarship).
    * **Related Publications**: Complete bibliography of co-authored academic [Publications](Shared-Domain-Glossary#publication) sorted by year.

#### Screen B3: Member Form Page (`/members/new` & `/members/[slug]/edit`)
* **Purpose**: Curator interface to create new or modify existing researcher profiles.
* **Observable Interface Widgets**:
  * **Bilingual Name Fields**: `First Name` (Required) and `Last Name` (Required).
  * **SEO Slug Field**: Normalized slug path (Auto-generated from name inputs by default, with a status Chip and a manual override "Reset Auto" button).
  * **Accreditation Select Dropdowns**: Dropdown menus for *Position at Lab*, *UNLP Academic Position*, *CONICET Category*, and *CIC Position* (dynamic list values loaded from `SystemOption` configurations).
  * **Classification Tag Widget**: A tagging selector allowing adding/deleting multiple keywords.
  * **Bilingual CV textareas**: Rich description input boxes for CV summary and research interests in both English and Spanish.
  * **Bilingual General Notes**: Administrative internal metadata notes.
* **Flows & Navigation**:
  * Clicking "Cancel" returns to `/members/[slug]` or `/members`.
  * Submitting invokes Server Actions, revalidates caches, and redirects to the profile page.

---

### 3. Requirements-Analysis Scenarios

#### Scenario B1: Search and Filter Researchers
* **Actor**: [User](Shared-Domain-Glossary#user) (Visitor)
* **Goal**: Search the laboratory directory for AI specialists who are currently active.
* **Preconditions**:
  * The actor is on the `/members` directory page.
* **Trigger**: The actor types keywords into the search box and filters by position.
* **Main Flow**:
  1. The actor types `"Machine Learning"` into the search box.
  2. The system filters cards by matching keywords in name, position, or tags.
  3. The actor checks the "Hide former members" toggle.
  4. The system evaluates the `endDate` of all researchers and filters out profiles where the date is in the past.
  5. The actor selects `"Doctoral Fellow"` from the Position dropdown.
  6. The system pushes parameters (`?query=machine-learning&position=Doctoral+Fellow`) via transitions and paginates the matched cards.
* **Postconditions**: The matching researcher cards are rendered in alphabetical order (by last name, then first name).
* **Involved Screens**: [Researchers Directory Page (`/members`)](#screen-b1).
* **Involved Entities**: [Member (Miembro)](Shared-Domain-Glossary#member).
* **Evidence**: [`members/page.tsx:L33-88`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/page.tsx#L33-L88), [`members/MemberFilters.tsx:L25-62`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/MemberFilters.tsx#L25-L62).
* **Confidence**: `[Observed]`

#### Scenario B2: Create Researcher Profile
* **Actor**: `EDITOR` or `ADMIN`
* **Goal**: Register a new scientific collaborator in the directory.
* **Preconditions**:
  * The actor is authenticated and authorized as an Editor or Administrator.
  * The actor has navigated to `/members/new`.
* **Trigger**: The actor fills out the profile form and clicks "Create Profile".
* **Main Flow**:
  1. The actor inputs First Name `"Alejandro"` and Last Name `"Fernandez"`.
  2. The system automatically populates the SEO Slug to `alejandro-fernandez`.
  3. The actor selects the Lab Position and CONICET Rank from the dropdown options.
  4. The actor inputs professional links, registers two tag keywords, and types CV summaries in English and Spanish.
  5. The actor clicks "Create Profile".
  6. The system executes the `createMember` server action.
  7. The system normalizes tags, generates safe URL values, inserts the record into the `Member` database table, and appends a `CREATE` action record to the `AuditLog` table.
  8. The system revalidates the `/members` path cache and redirects the actor to the directory list.
* **Alternative Flows**:
  * **Custom SEO Slug**: The actor overrides the default slug and enters `dr-alejandro-fernandez` to set a custom URL.
* **Error or Empty States**:
  * **Duplicate Slug**: If another member already has the slug `alejandro-fernandez`, the server action rejects the insertion with a duplicate error banner.
* **Postconditions**: The new member profile is permanently saved in the database, logged in the audit log, and instantly rendered in the directory.
* **Involved Screens**: [Member Form Page (`/members/new`)](#screen-b3), [Researchers Directory Page (`/members`)](#screen-b1).
* **Involved Entities**: [Member (Miembro)](Shared-Domain-Glossary#member), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`members/actions.ts:L20-94`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L20-L94), [`members/MemberForm.tsx:L47-87`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/MemberForm.tsx#L47-L87).
* **Confidence**: `[Observed]`

#### Scenario B3: Delete Researcher Profile with Active References (Referential Block)
* **Actor**: `EDITOR` or `ADMIN`
* **Goal**: Attempt to delete a member profile that has active project or thesis relations.
* **Preconditions**:
  * The target member has active many-to-many references (e.g. is linked as a co-author on 3 [Publications](Shared-Domain-Glossary#publication) and is a member of 1 [Project](Shared-Domain-Glossary#project)).
  * The actor is on the target `/members/[slug]` page.
* **Trigger**: The actor clicks the "Delete Member" button and clicks "Confirm Delete" inside the verification dialog.
* **Main Flow**:
  1. The system invokes the `deleteMember` server action.
  2. The server queries the database to find many-to-many associations linking the member's ID to `Project`, `Thesis`, `Scholarship`, and `Publication` tables.
  3. The server detects active references, cancels the deletion request, and returns a referential block status code (`REFERENTIAL_BLOCK`) alongside the complete, grouped list of conflicting records.
  4. The client-side button catches the referential block, closes the standard confirmation dialog, and opens the **Referral Block Dialog**.
  5. The dialog warns the actor that deletion is blocked and renders a categorized list of all conflicting projects and publications.
  6. The actor reads the warning and clicks one of the linked publications to navigate and resolve the reference.
* **Postconditions**: The database record is safely preserved, and the administrator is provided with direct, clickable navigation paths to resolve references.
* **Involved Screens**: [Member Detail Page (`/members/[slug]`)](#screen-b2), [DeleteMemberButton Dialogs](#screen-b2).
* **Involved Entities**: [Member (Miembro)](Shared-Domain-Glossary#member), [Project (Proyecto)](Shared-Domain-Glossary#project), [Publication (Publicación)](Shared-Domain-Glossary#publication).
* **Evidence**: [`members/actions.ts:L163-212`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L163-L212), [`members/[slug]/DeleteMemberButton.tsx:L120-272`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/%5Bslug%5D/DeleteMemberButton.tsx#L120-L272).
* **Confidence**: `[Observed]`

#### Scenario B4: Perform Safe Clean Deletion
* **Actor**: `EDITOR` or `ADMIN`
* **Goal**: Safely delete a member profile that has no references.
* **Preconditions**:
  * The target member profile has no active many-to-many associations in projects, publications, fellowships, or theses.
* **Trigger**: The actor clicks the "Delete Member" button and confirms deletion.
* **Main Flow**:
  1. The system invokes the `deleteMember` server action.
  2. The server verifies that no database tables contain relations referencing this member.
  3. The server executes a database `DELETE` query on the `Member` table.
  4. The server appends a `DELETE` audit log entry with details to the `AuditLog` table.
  5. The server revalidates path caches and returns success.
  6. The client redirects the actor back to the directory list page `/members`.
* **Postconditions**: The database record is permanently removed, logged in audit tracking, and omitted from active screens.
* **Involved Screens**: [Member Detail Page (`/members/[slug]`)](#screen-b2), [Researchers Directory Page (`/members`)](#screen-b1).
* **Involved Entities**: [Member (Miembro)](Shared-Domain-Glossary#member), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`members/actions.ts:L214-224`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L214-L224), [`members/[slug]/DeleteMemberButton.tsx:L45-51`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/%5Bslug%5D/DeleteMemberButton.tsx#L45-L51).
* **Confidence**: `[Observed]`

---

### 4. Business Rules

#### Rule B1: Active Editor or Admin Authorization Tier
* **Constraint**: All mutate actions (`CREATE`, `UPDATE`, `DELETE`) on researcher profiles must be rejected immediately unless the user has an active authenticated session and holds either the `EDITOR` or `ADMIN` role.
* **Evidence**: [`members/actions.ts:L9-18`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L9-L18)
* **Confidence**: `[Observed]`

#### Rule B2: Strict Referential Integrity Protection
* **Constraint**: A member profile cannot be deleted if it is linked to any active record in the database (`Project`, `Thesis`, `Scholarship`, or `Publication`). The deletion must be programmatically blocked, and the admin must be prompted with details of the blocking references.
* **Evidence**: [`members/actions.ts:L196-212`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L196-L212)
* **Confidence**: `[Observed]`

#### Rule B3: Automatic Normalized SEO Slug Generation
* **Constraint**: When creating or editing a profile, if a custom slug is not provided, the system must automatically generate a safe slug from `firstName` and `lastName` by converting characters to lowercase, stripping accents/diacritics, replacing non-alphanumeric characters with hyphens, and removing leading/trailing hyphens. Slug uniqueness is strictly enforced in the database.
* **Evidence**: [`members/actions.ts:L32-46`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L32-L46), [`members/MemberForm.tsx:L55-66`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/MemberForm.tsx#L55-L66)
* **Confidence**: `[Observed]`

#### Rule B4: Former Member Exclusion Default
* **Constraint**: In directory lists, if a member's `endDate` is set and is prior to the current system date (excluding hours), the member is classified as "former" and omitted by default from all list rendering, unless the user explicitly unchecks the "Hide former members" filter toggle.
* **Evidence**: [`members/page.tsx:L58-71`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/page.tsx#L58-L71)
* **Confidence**: `[Observed]`

#### Rule B5: Mandatory Audit Logging Accountability
* **Constraint**: Every successful profile mutation (Create, Update, or Delete) must immediately execute a write log into the `AuditLog` database table, capturing the action type, the target member profile ID, the slug, and details of the executing user.
* **Evidence**: [`members/actions.ts:L90`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L90), [`members/actions.ts:L156`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L156), [`members/actions.ts:L220`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L220)
* **Confidence**: `[Observed]`

---

### 5. Data and API Contracts

#### Server Action: `createMember`
* **Contract Endpoint**: Server Action call in `MemberForm` on `/members/new` page.
* **Input Parameters (FormData)**:
  * `firstName` (String, Required), `lastName` (String, Required), `slug` (String, Optional).
  * `startDate` / `endDate` (ISO Date Strings, Optional).
  * Professional dropdown options (`positionAtLab`, `positionAtUnlp`, `positionAtCONICET`, `positionAtCIC`).
  * Text credentials (`highestDegree`, `sicadiCategory`, `category`).
  * Contact and URLs (`personalEmail`, `institutionalEmail`, `phone`, `webPage`, `orcid`, `dblpProfile`, `googleResearchProfile`, `researchGateProfile`, `avatarUrl`).
  * Rich descriptions (`shortCvInEnglish`, `shortCvInSpanish`, `interestsInEnglish`, `interestsInSpanish`, `affiliations`, `notes`).
  * `tags` (Comma-separated strings, Optional).
* **Outputs**:
  * Success JSON: `{ success: true }`
  * Throws `Error` upon validation failure.
* **Evidence**: [`members/actions.ts:L20-94`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L20-L94)
* **Confidence**: `[Observed]`

#### Server Action: `deleteMember`
* **Contract Endpoint**: Server Action call in `DeleteMemberButton`.
* **Input Parameters**: `memberId` (String).
* **Outputs**:
  * Success JSON: `{ success: true }`
  * Referential Block JSON: `{ success: false, error: "REFERENTIAL_BLOCK", references: { projects, theses, scholarships, publications } }`
  * Throws `Error` upon unauthorized access.
* **Evidence**: [`members/actions.ts:L163-224`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/members/actions.ts#L163-L224)
* **Confidence**: `[Observed]`

---

### 6. Negative Findings
* **No Bulk Profile Import**: Bulk researcher uploads or CSV parsing tools are **not observed** in the codebase. Profiles must be created individually via the manual editor.
* **No Hard Cascade Deletes**: Hard cascade deactivations or automated relational cleanup options are **not observed** on deletion. Active relations must always be removed manually.

---

### 7. Open Questions
* **Member to User Account Mapping**: We observed that while a system `User` links to a `Member` profile via `User.memberId`, there is no explicit UI screen to manage this linking for standard editors. We should examine the administrator dashboard (`/admin`) to confirm if admins manage this context mapping.

---

## 📚 Module C: Projects & Funding Management

This module covers the public research projects catalog, dynamic search and filtering, detailed project abstracts, related research deliverables (theses, scholarships, publications), curator mutations, and strict referential integrity checks during deletion.

---

### 1. Application Overview (Module C)
The system exposes a public directory of academic research projects with pagination, keyword search, and associated lab members. Curators (users holding [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) roles) can create, edit, and delete [Project](Shared-Domain-Glossary#project) profiles. Project records track critical academic parameters such as funding agencies, budgets, timelines, and directors. To protect database consistency, the deletion of projects is strictly governed by a referential integrity protection system that blocks deletion if any active [Thesis](Shared-Domain-Glossary#thesis), [Scholarship](Shared-Domain-Glossary#scholarship), or [Publication](Shared-Domain-Glossary#publication) is associated with the project.

---

### 2. Screen Inventory

#### Screen C1: Research Projects Directory Page (`/projects`)
* **Purpose**: Directory catalog listing all research laboratory projects.
* **Observable Interface Widgets**:
  * **Hero Banner**: Displays high-contrast title "Research Projects" and a description over a styled gradient backdrop (`linear-gradient(135deg, var(--mui-palette-primary-main) 0%, var(--mui-palette-primary-dark) 100%)`) with an overlay wave SVG element. Contains the "Add Project" button (visible only to [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) roles).
  * **Search Keywords Input**: Textbox named `q` that filters project cards in real-time by title, code, summary, director/co-director names, funding agency, or tags.
  * **Paging Limit Selector**: Select dropdown (`limit`) configuring pagination size (10, 20, 30, or 100 items per page).
  * **Filter Button**: Triggers the search query and page refresh with matching parameters.
  * **Clear Button**: (Visible only if a query is active or limit is customized) resets search parameters.
  * **Project Cards Grid**: Renders card items containing:
    * Project Title (underlined and colored primary on hover, clicking it or the card navigates to `/projects/[slug]`).
    * Project Code Chip (rendered with label `Code: {code}` as a border-outlined metadata badge).
    * Timeline Box: Displays `Timeline: {startDate} - {endDate}` (with dates formatted in `"en-US"` format as `Jan Year`, or displaying `"Ongoing"` if `endDate` is null).
    * Directors Block: Lists the names of the `Director` and `Co-Director` if set.
    * Summary Snippet: Renders up to 3 lines of the project summary abstract.
    * Associated Members: Commas-separated list of clickable names linking to their respective `/members/[slug]` profiles.
    * Research Tags: High-contrast badge chips displaying `#tag` (up to 4 tags are rendered).
  * **Pagination Component**: Bottom controls to navigate across pages.
* **Flows & Navigation**:
  * Clicking any card navigates to `/projects/[slug]`.
  * Clicking an associated member's name navigates to `/members/[slug]`.
  * Clicking "Add Project" navigates to `/projects/new`.

#### Screen C2: Project Detail Page (`/projects/[slug]`)
* **Purpose**: Public detail view of a project, detailing its abstract, parameters, research area keywords, and linked lab deliverables.
* **Observable Interface Widgets**:
  * **Gradient Header Banner**: Renders code chip, project title, and timeline dates.
  * **Curator Actions Panel**: (Visible only to [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) roles) "Edit Project" button (navigates to `/projects/[slug]/edit`) and "Delete Project" button.
  * **Left Content Column**:
    * **Project Abstract Card**: Renders the full `summary` text (respecting white space formatting), or a placeholder italic text if empty.
    * **Related Theses Card**: (Rendered only if there are associated theses) list of student theses referencing the project.
    * **Related Scholarships Card**: (Rendered only if associated scholarships exist) grid layout showing scholarships funded under the project.
    * **Related Publications Card**: (Rendered only if associated publications exist) directory listing of all papers generated from the project sorted by year.
  * **Right Metadata Sidebar**:
    * **Project Details Card**: Lists the `Director`, `Co-Director`, `Funding Agency`, `Funding Amount` (budget), `Responsible Group`, and a `Visit Website` button (enabled only if the project website URL is configured).
    * **Involved Lab Members Card**: Renders a list displaying each associated member's photo avatar (or initials fallback), full name (clicking the card navigates to `/members/[slug]`), and lab position.
    * **Research Areas Card**: (Rendered only if tags exist) tag cloud displaying all project tags.
* **Flows & Navigation**:
  * Clicking "Edit Project" navigates to `/projects/[slug]/edit`.
  * Clicking "Delete Project" triggers the Delete Confirmation Dialog.
  * Clicking any involved member's card or related deliverables navigates directly to their details.

#### Screen C3: Project Form Page (`/projects/new` & `/projects/[slug]/edit`)
* **Purpose**: Content management interface allowing authorized curators to register new or modify existing research projects.
* **Observable Interface Widgets**:
  * **Project Title TextField**: Standard text input (Required).
  * **SEO Slug TextField**: Route URL path input (Required). Displays an "Auto-Generated" green badge chip if the slug is set to automatically track the title, or a "Reset Auto" button if the actor has overridden the slug.
  * **Featured Project Switcher**: Highlights this project in the dashboard feeds. Rendered in a highlighted Box container.
  * **Metadata TextFields**: `Project Code` (e.g. `I110`) and `Responsible Group`.
  * **Timeline DatePickers**: `Start Date` (Required) and `End Date` (Required).
  * **Funding & Leadership TextFields**: `Director Name`, `Co-Director Name`, `Funding Agency`, `Funding Amount`, and `Project Website Link`.
  * **Summary textarea**: Multiline text editor (rendered with 6 rows).
  * **Research Topics Widget**: Dynamic tag creator (`TagWidget`) managing project keywords.
  * **Involved Lab Members Selector**: A specialized component (`MemberSelector`) rendering a grid of laboratory member cards with a search textfilter, letting curators add or remove associated researchers.
* **Flows & Navigation**:
  * Typing in `Project Title` auto-generates the lowercase URL-safe slug unless the user manually edits the `SEO Slug` field (marking it as overridden).
  * Clicking "Reset Auto" deletes manual overrides and syncs the slug back to the title's input.
  * Clicking "Cancel" returns the actor to `/projects/[slug]` or `/projects`.
  * Clicking "Create Project" or "Save Changes" submits the form to the backend server.
  * If a duplicate title warning is returned, a confirm dialog is shown asking the user whether they want to bypass validation.

---

### 3. Requirements-Analysis Scenarios

#### Scenario C1: Register Project
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Create a new research project record in the portal directory.
* **Preconditions**:
  * The actor has an active authenticated session holding Curator permissions.
  * The actor is on the `/projects/new` page.
* **Trigger**: The actor inputs project parameters and clicks "Create Project".
* **Main Flow**:
  1. The actor inputs Project Title `"Distributed Ledger Technology in Smart Cities"`.
  2. The system automatically normalizes and sets the SEO Slug value to `"distributed-ledger-technology-in-smart-cities"`.
  3. The actor inputs Code `"DLT-2026"`, Start/End dates, leadership, and funding agency `"ANPCyT"`.
  4. The actor adds three keyword tags using the topics widget.
  5. The actor selects two researchers in the involved member selector grid.
  6. The actor clicks "Create Project".
  7. The system queries the database to ensure no matching project title exists case-insensitively.
  8. The system invokes the `createProject` Server Action, inserting the new record into the `Project` database table, establishing many-to-many connections with selected member profiles, writing a `CREATE` log to the [Audit Log](Shared-Domain-Glossary#audit-log) table, revalidating the `/projects` cache, and redirecting back to `/projects`.
* **Alternative Flows**:
  * **Bypassing Duplicate Title Interceptor**:
    * If the title match check detects a duplicate title record, the server returns a duplicate error.
    * The client form catches the status and displays a browser confirmation modal: `"A project titled 'Distributed Ledger Technology in Smart Cities' already exists. Do you want to save this project entry anyway?"`.
    * The actor clicks "OK" to bypass.
    * The client appends `"ignoreDuplicateCheck" = "true"` to the form data and resubmits.
    * The server action receives the bypass parameter, ignores the title check, and successfully registers the project.
* **Error or Empty States**:
  * **Missing Required Fields**: If start/end dates are empty, the form displays the validation warning `"Start Date and End Date are required fields."` and halts the submission.
  * **Duplicate Slug Clash**: If another project already uses the slug `"distributed-ledger-technology-in-smart-cities"`, the action fails with the warning `"The slug 'distributed-ledger-technology-in-smart-cities' is already taken. Please customize it."`
* **Postconditions**: The new project profile is successfully inserted, related members are linked, an audit entry is captured, and the directory lists the project.
* **Involved Screens**: [Project Form Page (`/projects/new`)](#screen-c3), [Research Projects Directory Page (`/projects`)](#screen-c1).
* **Involved Entities**: [Project (Proyecto)](Shared-Domain-Glossary#project), [Member (Miembro)](Shared-Domain-Glossary#member), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`projects/actions.ts:L20-109`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L20-L109), [`projects/ProjectForm.tsx:L80-129`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/ProjectForm.tsx#L80-L129).
* **Confidence**: `[Observed]`

#### Scenario C2: Associate Project Members
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Modify the list of participating laboratory researchers associated with a project.
* **Preconditions**:
  * The target project profile exists.
  * The actor is on the `/projects/[slug]/edit` form screen.
* **Trigger**: The actor changes member checkboxes and saves changes.
* **Main Flow**:
  1. The actor views the `MemberSelector` widget.
  2. The actor types `"Alejandro"` in the selector search bar to filter cards.
  3. The actor clicks the checkbox on Alejandro's member card to add him as a participant.
  4. The actor unchecks another researcher's card to remove their association.
  5. The actor clicks "Save Changes".
  6. The system executes the `updateProject` Server Action.
  7. The server uses Prisma's `set` operation to overwrite the many-to-many member relationships with the new array of selected member IDs.
  8. The system logs an `UPDATE` event to the [Audit Log](Shared-Domain-Glossary#audit-log) table, revalidates `/projects` and `/projects/[slug]` paths, and redirects back to `/projects/[slug]`.
* **Postconditions**: The member linkages are updated in the database and immediately display in the project's detail sidebar.
* **Involved Screens**: [Project Form Page (`/projects/[slug]/edit`)](#screen-c3), [Project Detail Page (`/projects/[slug]`)](#screen-c2).
* **Involved Entities**: [Project (Proyecto)](Shared-Domain-Glossary#project), [Member (Miembro)](Shared-Domain-Glossary#member), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`projects/actions.ts:L153-181`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L153-L181), [`projects/ProjectForm.tsx:L402-407`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/ProjectForm.tsx#L402-L407).
* **Confidence**: `[Observed]`

#### Scenario C3: Toggle Featured Project
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Mark a project as featured to display it in high-profile sections of the portal.
* **Preconditions**:
  * The target project profile exists.
  * The actor is on the `/projects/[slug]/edit` form screen.
* **Trigger**: The actor toggles the "Featured Project" switch and submits the form.
* **Main Flow**:
  1. The actor checks the "Featured Project" checkbox.
  2. The actor clicks "Save Changes".
  3. The system executes the `updateProject` Server Action setting the database field `featured = true`.
  4. The system logs an `UPDATE` action to the [Audit Log](Shared-Domain-Glossary#audit-log), revalidates paths, and redirects back to the project detail view.
* **Postconditions**: The project's featured flag is updated to `true` in the database, qualifying it for high-visibility home feeds.
* **Involved Screens**: [Project Form Page (`/projects/[slug]/edit`)](#screen-c3), [Project Detail Page (`/projects/[slug]`)](#screen-c2).
* **Involved Entities**: [Project (Proyecto)](Shared-Domain-Glossary#project), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`projects/actions.ts:L155`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L155), [`projects/ProjectForm.tsx:L217-250`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/ProjectForm.tsx#L217-L250).
* **Confidence**: `[Observed]`

#### Scenario C4: Search & Filter Projects
* **Actor**: [User](Shared-Domain-Glossary#user) (Visitor)
* **Goal**: Find research projects associated with specific keywords or funding bodies.
* **Preconditions**:
  * The actor is on the `/projects` directory page.
* **Trigger**: The actor inputs a search keyword and clicks "Filter".
* **Main Flow**:
  1. The actor inputs `"CONICET"` in the search textfield.
  2. The actor clicks "Filter".
  3. The system reloads the page with URL parameters `?q=CONICET`.
  4. The server queries all projects ordered by `endDate desc`.
  5. The server filters the results in-memory by verifying case-insensitive matches in `title`, `code`, `director`, `coDirector`, `summary`, `fundingAgency`, or `tags`.
  6. The server paginates the filtered list using the page and limit parameters.
  7. The client displays the matched cards.
* **Postconditions**: Only projects containing `"CONICET"` are rendered in the project cards catalog.
* **Involved Screens**: [Research Projects Directory Page (`/projects`)](#screen-c1).
* **Involved Entities**: [Project (Proyecto)](Shared-Domain-Glossary#project).
* **Evidence**: [`projects/page.tsx:L54-70`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/page.tsx#L54-L70).
* **Confidence**: `[Observed]`

#### Scenario C5: Delete Project with Active References (Referential Block)
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Attempt to delete a project record that is linked to active research theses or publications.
* **Preconditions**:
  * The target project is linked to at least 1 [Thesis](Shared-Domain-Glossary#thesis) or [Publication](Shared-Domain-Glossary#publication) in the database.
  * The actor is on the target project's `/projects/[slug]` detail page.
* **Trigger**: The actor clicks "Delete Project" and clicks "Confirm Delete" inside the verification modal.
* **Main Flow**:
  1. The system invokes the `deleteProject` Server Action.
  2. The server queries the database to find matching relationships in `Thesis`, `Scholarship`, and `Publication` tables pointing to this project's ID.
  3. The server detects active associations, blocks the database deletion, and returns a JSON response containing `{ success: false, error: "REFERENTIAL_BLOCK", references }`.
  4. The client component catches the referential block code.
  5. The client closes the delete confirmation dialog and opens the **Referral Block Dialog**.
  6. The dialog displays an error warning and lists all blocking academic theses, scholarships, or publications as clickable links.
  7. The actor clicks one of the linked theses to navigate directly to its page and resolve the project link.
* **Postconditions**: The project record is safely preserved in the database, preventing orphans, and the actor is provided with navigation paths to resolve associations.
* **Involved Screens**: [Project Detail Page (`/projects/[slug]`)](#screen-c2), Delete Dialogs.
* **Involved Entities**: [Project (Proyecto)](Shared-Domain-Glossary#project), [Thesis (Tesis)](Shared-Domain-Glossary#thesis), [Scholarship (Beca)](Shared-Domain-Glossary#scholarship), [Publication (Publicación)](Shared-Domain-Glossary#publication).
* **Evidence**: [`projects/actions.ts:L199-230`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L199-L230), [`projects/[slug]/DeleteProjectButton.tsx:L50-55`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/%5Bslug%5D/DeleteProjectButton.tsx#L50-L55), [`projects/[slug]/DeleteProjectButton.tsx:L117-239`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/%5Bslug%5D/DeleteProjectButton.tsx#L117-L239).
* **Confidence**: `[Observed]`

---

### 4. Business Rules

#### Rule C1: Curator Authorization Tier
* **Constraint**: All mutating operations (`CREATE`, `UPDATE`, `DELETE`) on project profiles must be rejected immediately unless the user has an active authenticated session holding either the [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) role.
* **Evidence**: [`projects/actions.ts:L9-18`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L9-L18)
* **Confidence**: `[Observed]`

#### Rule C2: Strict Referential Deletion Protection
* **Constraint**: A project record cannot be deleted from the database if there are active many-to-many associations linking it to any [Thesis](Shared-Domain-Glossary#thesis), [Scholarship](Shared-Domain-Glossary#scholarship), or [Publication](Shared-Domain-Glossary#publication) record. The deletion must be intercepted, blocked, and the curator prompted with navigation paths to resolve references.
* **Evidence**: [`projects/actions.ts:L199-230`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L199-L230)
* **Confidence**: `[Observed]`

#### Rule C3: Mandatory Date Limits
* **Constraint**: Registering or updating a project requires setting both a `startDate` and an `endDate` in the database.
* **Evidence**: [`projects/actions.ts:L67-69`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L67-L69), [`projects/actions.ts:L149-151`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L149-L151)
* **Confidence**: `[Observed]`

#### Rule C4: Duplicate Title Warning Interceptor
* **Constraint**: Unless explicitly bypassed by sending `ignoreDuplicateCheck = true`, the system must prevent the registration of multiple projects with identical titles (compared case-insensitively). The client-side form captures this block and prompts the user with a browser confirmation modal to allow the bypass.
* **Evidence**: [`projects/actions.ts:L31-46`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L31-L46), [`projects/ProjectForm.tsx:L100-117`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/ProjectForm.tsx#L100-L117)
* **Confidence**: `[Observed]`

#### Rule C5: Dynamic SEO Slug Generation
* **Constraint**: If a custom SEO Slug is not supplied, the system must automatically normalize the project's title into a lowercase, URL-safe string by clearing diacritics/accents, dropping non-alphanumeric characters, replacing whitespace with hyphens, and trimming leading/trailing hyphens. Slug uniqueness is strictly checked and enforced.
* **Evidence**: [`projects/actions.ts:L48-62`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L48-L62), [`projects/ProjectForm.tsx:L58-69`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/ProjectForm.tsx#L58-L69)
* **Confidence**: `[Observed]`

#### Rule C6: Mandatory Audit Log Tracking
* **Constraint**: Every successful project creation, modification, or deletion must instantly generate an entry in the transactional [Audit Log](Shared-Domain-Glossary#audit-log) table, recording the action type, entity type `"Project"`, project ID, slug, and curator details.
* **Evidence**: [`projects/actions.ts:L102`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L102), [`projects/actions.ts:L185`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L185), [`projects/actions.ts:L237`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L237)
* **Confidence**: `[Observed]`

#### Rule C7: Plural Directors Legacy Field
* **Constraint**: The fields `director` and `coDirector` are named singular in the database schema to avoid high-impact migrations, but are conceptually plural and may contain multiple director/co-director names (typically formatted as comma-separated values).
* **Evidence**: [`Shared-Domain-Glossary.md:L107-108`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-wiki/Shared-Domain-Glossary.md#L107-L108), [`progress.md:L23-24`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/.ai/reverse-engineering/memorias-web/progress.md#L23-L24)
* **Confidence**: `[Observed]`

---

### 5. Data and API Contracts

#### Server Action: `createProject`
* **Contract Endpoint**: Server Action invoked by `/projects/new`.
* **Input Parameters (FormData)**:
  * `title` (String, Required): Project name.
  * `slug` (String, Optional): Custom URL safe path.
  * `code` (String / Null): External project identifier.
  * `startDate` / `endDate` (ISO Date Strings, Required).
  * `director` / `coDirector` (String / Null): Mapped leadership names.
  * `responsibleGroup` / `fundingAgency` / `amount` (String / Null): Administrative metadata.
  * `summary` / `website` (String / Null): Description and homepage link.
  * `tags` (Comma-separated string / Null): Topic keywords.
  * `members` (Array of Strings): Selected member IDs to associate.
  * `featured` (Boolean string, `"true"`/`"false"`).
  * `ignoreDuplicateCheck` (Boolean string, `"true"`/`"false"`).
* **Outputs**:
  * Success: `{ success: true }`
  * Title Duplicate: `{ success: false, duplicate: true, error: string }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`projects/actions.ts:L20-109`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L20-L109)
* **Confidence**: `[Observed]`

#### Server Action: `updateProject`
* **Contract Endpoint**: Server Action invoked by `/projects/[slug]/edit`.
* **Input Parameters**: `projectId` (String), and `formData` (FormData matching `createProject` schema).
* **Outputs**:
  * Success: `{ success: true }`
  * Title Duplicate: `{ success: false, duplicate: true, error: string }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`projects/actions.ts:L111-193`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L111-L193)
* **Confidence**: `[Observed]`

#### Server Action: `deleteProject`
* **Contract Endpoint**: Server Action invoked by `DeleteProjectButton`.
* **Input Parameters**: `projectId` (String).
* **Outputs**:
  * Success: `{ success: true }`
  * Referential Block: `{ success: false, error: "REFERENTIAL_BLOCK", references: { theses: [{title, slug}], scholarships: [{title, slug}], publications: [{title, slug}] } }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`projects/actions.ts:L195-241`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/projects/actions.ts#L195-L241)
* **Confidence**: `[Observed]`

---

### 6. Negative Findings
* **No Automated Currency/Amount Validation**: The `amount` field is stored and treated as a simple text string in the database. There is **no observed** numerical, currency-exchange, or validation check parsing the currency sign or total value (e.g. users write `$5,000,000 ARS` or `USD 10,000` arbitrarily).
* **No Member Role Assignment inside Projects**: Although projects associate with multiple lab members, the linkage does **not observe** any specific role mapping on the association (e.g. designating a member as a "Researcher", "Coordinator", or "Advisor" inside that project). Members are simply listed as "Associated Members".
* **No Automated Ending State Triggers**: There is **no observed** active state tracker or automated state transitions for project expiration. The project is rendered purely based on start and end dates.

---

### 7. Open Questions
* **Budget Visibility and Copilot Masking**: The Copilot context uses Pydantic mappings that exclude budget fields (`amount`) for privacy. We should verify if there are other fields in `Project` which are masked from external API or LLM processing.

---

## 📚 Module D: Theses & Career Tracking

This module covers the academic theses catalog, dynamic search and status/level filtering, detailed student progress tracking, linked research resources (manuscripts, websites), curation forms, and relationships connecting theses to lab members, projects, fellowships, and co-authored publications.

---

### 1. Application Overview (Module D)
The system exposes a public directory of academic theses with progress tracking, search keywords, and associated lab members. Curators (users holding [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) roles) can create, edit, and delete [Thesis](Shared-Domain-Glossary#thesis) profiles. Thesis records track critical academic parameters such as student name, academic level (PhD, Masters, Grade), university careers, advisors (directors/co-directors), timelines, completion progress percentages (ranging from 0% to 100% in intervals of 10%), manuscript download links, and website links. Unlike other core entities, theses can be cleanly deleted without a referential check blocking the deletion.

---

### 2. Screen Inventory

#### Screen D1: Academic Theses Catalog Page (`/theses`)
* **Purpose**: Directory catalog listing all research laboratory theses.
* **Observable Interface Widgets**:
  * **Hero Banner**: Displays high-contrast title "Academic Theses" and description over a styled gradient backdrop (`linear-gradient(135deg, var(--mui-palette-primary-main) 0%, var(--mui-palette-primary-dark) 100%)`) with an overlay wave SVG element. Contains the "Add Thesis" button (visible only to [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) roles).
  * **Thesis Filters component**:
    * **Search Keywords Input**: Textbox named `q` that filters theses in real-time by title, student, director/co-director, or career.
    * **Level Dropdown**: Select menu named `level` populating values dynamically from [System Option](Shared-Domain-Glossary#system-option) lookups under `listName = thesisLevel` (e.g. PhD, Masters, Grade).
    * **Status Dropdown**: Select menu named `status` filtering by Ongoing (progress < 100% or null) or Completed (progress = 100%).
    * **Limit Select Dropdown**: Menu `limit` configuring pagination size (10, 20, 30, or 100 items per page).
    * **Loading Transition Callout**: (Visible when filtering is active) displays a pulsing text indicator.
  * **Theses Cards Grid**: Renders card items containing:
    * Level Badge Chip: Outlined metadata badge displaying the academic level (e.g. PhD).
    * Status Badge Chip: High-contrast chip displaying "Completed" (green) or "X% Progress" (orange).
    * Thesis Title (links to `/theses/[slug]`).
    * Timeline Details Box: Timeline years (`Timeline: startYear – endYear` or `Completed`/`Ongoing`), Student Name, Director Name, and Co-Director Name.
    * Summary Snippet: Renders up to 3 lines of the thesis summary abstract.
    * Progress Bar: Renders a horizontal completion progress indicator (if progress < 100%).
    * Keyword Badges: Badge chips displaying `#tag` (up to 4 tags are shown).
  * **Pagination Component**: Bottom controls to navigate across pages.
* **Flows & Navigation**:
  * Selecting any dropdown option or typing search queries triggers URL parameter transitions via router pushes (`?q=query&level=level&status=status`), resetting page offsets.
  * Clicking a card navigates to `/theses/[slug]`.
  * Clicking "Add Thesis" navigates to `/theses/new`.

#### Screen D2: Thesis Detail Page (`/theses/[slug]`)
* **Purpose**: Public detail view of a thesis, detailing its abstract, academic parameters, completion progress bar, and associated laboratory deliverables.
* **Observable Interface Widgets**:
  * **Hero Header Banner**: Gradient banner rendering level chip, thesis title, timeline, progress chip, "Edit Thesis" button, and "Delete Thesis" button.
  * **Left Column**:
    * **Thesis Abstract Card**: Renders the full `summary` text (respecting white space formatting), or a placeholder italic text if empty.
    * **Related Projects Card**: (Rendered only if associated projects exist) list of research [Projects](Shared-Domain-Glossary#project) supporting the thesis.
    * **Related Publications Card**: (Rendered only if co-authored publications exist) list of papers generated from the thesis sorted by year.
  * **Right Sidebar**:
    * **Thesis Profile Details Card**: Lists the `Student`, `Career / Program`, `Director`, `Co-Director`, `Thesis Committee Advisors` (other advisors), completion progress bar and chip, `Download Thesis Manuscript` button (visible only if a PDF link is configured), and a `Visit Website` button.
    * **Involved Lab Members Card**: Renders a list displaying each associated member's photo avatar, full name (clicking navigates to `/members/[slug]`), and lab position.
    * **Related Scholarships Card**: (Rendered only if associated scholarships exist) lists fellowships supporting the student.
    * **Keywords Card**: Lists classification keywords and tag cloud badges.
* **Flows & Navigation**:
  * Clicking "Edit Thesis" navigates to `/theses/[slug]/edit`.
  * Clicking "Delete Thesis" triggers the Delete Confirmation Dialog.
  * Clicking related researchers or deliverables redirects to their respective detail pages.

#### Screen D3: Thesis Form Page (`/theses/new` & `/theses/[slug]/edit`)
* **Purpose**: Content management interface allowing authorized curators to register new or modify existing academic theses.
* **Observable Interface Widgets**:
  * **Thesis Title TextField**: Standard text input (Required).
  * **SEO Slug TextField**: Route URL path input (Required). Displays an "Auto-Generated" green badge chip if the slug is set to automatically track the title, or a "Reset Auto" button if the actor has overridden the slug.
  * **Featured Thesis Switcher**: Highlights this thesis in dashboard feeds. Rendered in a highlighted dashed Box container.
  * **Leadership & Metadata TextFields**: `Student Name`, `Career Name`, `Director Name`, `Co-Director Name`, and `Other Advisors`.
  * **Select Dropdowns**: `Thesis Level` (loaded dynamically from [System Option](Shared-Domain-Glossary#system-option) lookups) and `Thesis Progress` select (progressOptions: 0% to 100% in intervals of 10%).
  * **Resources & Timelines TextFields**: `Start Date`, `End Date (or Defense Date)`, `Thesis Manuscript PDF Link`, and `Thesis Website`.
  * **Summary textarea**: Multiline text editor (6 rows).
  * **Keywords Input**: Textbox managing classification keywords.
  * **Research Topics Widget**: Tag creator managing thesis keyword tags.
  * **Multi-Selectors Grid**: Special list selectors:
    * `MemberSelector`: Association checkbox grid with search filter.
    * `ProjectSelector`: Project association checkbox grid.
    * `ScholarshipSelector`: Scholarship association checkbox grid.
    * `PublicationSelector`: Publication association checkbox grid.
* **Flows & Navigation**:
  * Typing in `Thesis Title` auto-generates the lowercase URL-safe slug unless the user manually edits the `SEO Slug` field (marking it as overridden).
  * Clicking "Reset Auto" deletes manual overrides and syncs the slug back to the title's input.
  * Clicking "Cancel" returns the actor to `/theses/[slug]` or `/theses`.
  * Submitting form performs validate checks. If a duplicate title is returned, a confirm dialog is shown asking the user whether they want to bypass validation.

---

### 3. Requirements-Analysis Scenarios

#### Scenario D1: Register Thesis
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Create a new student thesis profile in the academic directory.
* **Preconditions**:
  * The actor has an active authenticated session holding Curator permissions.
  * The actor is on the `/theses/new` page.
* **Trigger**: The actor inputs thesis parameters and clicks "Create Thesis".
* **Main Flow**:
  1. The actor inputs Thesis Title `"Adaptive User Modeling in Web Portals"`.
  2. The system automatically normalizes and sets the SEO Slug value to `"adaptive-user-modeling-in-web-portals"`.
  3. The actor inputs Student `"Maria G. Rossi"`, Career `"Doctorado en Informática"`, selects Level `"PhD"`, and selects Progress `"10%"`.
  4. The actor inputs Director `"Alejandro Fernandez"` and Co-Director `"Jose Delle Ville"`.
  5. The actor selects one associated project and one co-authored publication using selectors.
  6. The actor clicks "Create Thesis".
  7. The system queries the database to ensure no matching thesis title exists case-insensitively.
  8. The system invokes the `createThesis` Server Action, inserting the new record into the `Thesis` database table, establishing many-to-many connections with selected member profiles and projects, writing a `CREATE` log to the [Audit Log](Shared-Domain-Glossary#audit-log) table, revalidating the `/theses` cache, and redirecting back to `/theses`.
* **Alternative Flows**:
  * **Bypassing Duplicate Title Interceptor**:
    * If the title match check detects a duplicate title record, the server returns a duplicate error.
    * The client form catches the status and displays a browser confirmation modal: `"A thesis titled 'Adaptive User Modeling in Web Portals' already exists. Do you want to save this thesis entry anyway?"`.
    * The actor clicks "OK" to bypass.
    * The client appends `"ignoreDuplicateCheck" = "true"` to the form data and resubmits.
    * The server action receives the bypass parameter, ignores the title check, and successfully registers the thesis.
* **Error or Empty States**:
  * **Missing Required Fields**: If the thesis title is empty, the form displays the validation warning and halts the submission.
  * **Duplicate Slug Clash**: If another thesis already uses the slug `"adaptive-user-modeling-in-web-portals"`, the action fails with the warning `"The slug 'adaptive-user-modeling-in-web-portals' is already taken. Please customize it."`
* **Postconditions**: The new thesis profile is successfully inserted, related members and projects linked, an audit entry captured, and the directory lists the thesis.
* **Involved Screens**: [Thesis Form Page (`/theses/new`)](#screen-d3), [Academic Theses Catalog Page (`/theses`)](#screen-d1).
* **Involved Entities**: [Thesis (Tesis)](Shared-Domain-Glossary#thesis), [Member (Miembro)](Shared-Domain-Glossary#member), [Project (Proyecto)](Shared-Domain-Glossary#project), [Publication (Publicación)](Shared-Domain-Glossary#publication), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`theses/actions.ts:L20-121`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L20-L121), [`theses/ThesisForm.tsx:L147-206`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/ThesisForm.tsx#L147-L206).
* **Confidence**: `[Observed]`

#### Scenario D2: Update Thesis Progress
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Update defense dates, completion percentage, and links to research publications.
* **Preconditions**:
  * The target thesis record exists.
  * The actor is on the `/theses/[slug]/edit` form screen.
* **Trigger**: The actor changes the progress dropdown and defense dates, and clicks "Save Changes".
* **Main Flow**:
  1. The actor views the `Thesis Progress` select dropdown and updates progress from `"80%"` to `"100% (Completed)"`.
  2. The actor enters a defense date in the End Date picker.
  3. The actor inputs the SEDICI manuscript link in the `Thesis Manuscript PDF Link` URL field.
  4. The actor selects the student's co-authored paper in the `Related Publications Selection` grid.
  5. The actor clicks "Save Changes".
  6. The system executes the `updateThesis` Server Action.
  7. The server updates the record in the `Thesis` database table, overwrites many-to-many connections using Prisma's `set` operation, writes an `UPDATE` log to the [Audit Log](Shared-Domain-Glossary#audit-log), revalidates paths, and redirects back to `/theses/[slug]`.
* **Postconditions**: The thesis progress indicators, defense date, manuscript download link, and co-authored publication are permanently updated and rendered.
* **Involved Screens**: [Thesis Form Page (`/theses/[slug]/edit`)](#screen-d3), [Thesis Detail Page (`/theses/[slug]`)](#screen-d2).
* **Involved Entities**: [Thesis (Tesis)](Shared-Domain-Glossary#thesis), [Publication (Publicación)](Shared-Domain-Glossary#publication), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`theses/actions.ts:L169-217`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L169-L217), [`theses/ThesisForm.tsx:L170-173`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/ThesisForm.tsx#L170-L173).
* **Confidence**: `[Observed]`

#### Scenario D3: Filter Theses by Level
* **Actor**: [User](Shared-Domain-Glossary#user) (Visitor)
* **Goal**: Filter the academic theses directory to display only PhD-level theses.
* **Preconditions**:
  * The actor is on the `/theses` directory page.
* **Trigger**: The actor selects `"PhD"` from the Level dropdown.
* **Main Flow**:
  1. The actor clicks the Level select dropdown and selects `"PhD"`.
  2. The system captures the selection and transitions the browser URL to `?level=PhD`.
  3. The server queries `SystemOption` lookups dynamically to render the active level dropdown options.
  4. The server queries database applying `where: { level: 'PhD' }`, ordered by `endDate desc`, `startDate desc`.
  5. The client displays the filtered PhD thesis cards.
* **Postconditions**: Only theses registered as PhD level are listed.
* **Involved Screens**: [Academic Theses Catalog Page (`/theses`)](#screen-d1).
* **Involved Entities**: [Thesis (Tesis)](Shared-Domain-Glossary#thesis), [System Option (Opción del Sistema)](Shared-Domain-Glossary#system-option).
* **Evidence**: [`theses/page.tsx:L45-47`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/page.tsx#L45-L47), [`theses/page.tsx:L95-103`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/page.tsx#L95-L103), [`theses/ThesisFilters.tsx:L33-44`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/ThesisFilters.tsx#L33-L44).
* **Confidence**: `[Observed]`

---

### 4. Business Rules

#### Rule D1: Curator Authorization Tier
* **Constraint**: All mutating operations (`CREATE`, `UPDATE`, `DELETE`) on thesis profiles must be rejected immediately unless the user has an active authenticated session holding either the [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) role.
* **Evidence**: [`theses/actions.ts:L9-18`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L9-L18)
* **Confidence**: `[Observed]`

#### Rule D2: Structured Progress Milestones
* **Constraint**: Thesis completion progress is strictly defined as an integer ranging from `0` to `100` in steps of `10` (populated via progress options dropdown menu).
* **Evidence**: [`theses/ThesisForm.tsx:L225`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/ThesisForm.tsx#L225), [`theses/page.tsx:L272-287`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/page.tsx#L272-L287)
* **Confidence**: `[Observed]`

#### Rule D3: Title Duplicate Interceptor Bypass
* **Constraint**: Unless explicitly bypassed by sending `ignoreDuplicateCheck = true`, the system must prevent the registration of multiple theses with identical titles (compared case-insensitively). The client-side form captures this block and prompts the user with a browser confirmation modal to allow the bypass.
* **Evidence**: [`theses/actions.ts:L31-46`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L31-L46), [`theses/ThesisForm.tsx:L177-194`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/ThesisForm.tsx#L177-L194)
* **Confidence**: `[Observed]`

#### Rule D4: Dynamic Option Level Categorization
* **Constraint**: Dropdown academic levels are dynamically fetched from the database lookups in [System Option](Shared-Domain-Glossary#system-option) under `listName = thesisLevel`. If no options exist, defaults to `["PhD", "Masters", "Grade"]`.
* **Evidence**: [`theses/page.tsx:L95-103`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/page.tsx#L95-L103)
* **Confidence**: `[Observed]`

#### Rule D5: Clean Orphan Deletion (No Referential Block)
* **Constraint**: Unlike projects and members, there is **no observed referential block** preventing the deletion of a thesis. Deletion is executed directly without checks for associated publications, projects, or scholarships.
* **Evidence**: [`theses/actions.ts:L219-230`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L219-L230)
* **Confidence**: `[Observed]`

#### Rule D6: Mandatory Audit Log Tracking
* **Constraint**: Every successful thesis creation, modification, or deletion must instantly generate an entry in the transactional [Audit Log](Shared-Domain-Glossary#audit-log) table, recording the action type, entity type `"Thesis"`, thesis ID, slug, and curator details.
* **Evidence**: [`theses/actions.ts:L114`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L114), [`theses/actions.ts:L209`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L209), [`theses/actions.ts:L226`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L226)
* **Confidence**: `[Observed]`

#### Rule D7: Plural Directors Legacy Field
* **Constraint**: The fields `director` and `coDirector` are named singular in the database schema to avoid high-impact migrations, but are conceptually plural and may contain multiple director/co-director names (typically formatted as comma-separated values).
* **Evidence**: [`Shared-Domain-Glossary.md:L140-141`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-wiki/Shared-Domain-Glossary.md#L140-L141)
* **Confidence**: `[Observed]`

---

### 5. Data and API Contracts

#### Server Action: `createThesis`
* **Contract Endpoint**: Server Action invoked by `/theses/new`.
* **Input Parameters (FormData)**:
  * `title` (String, Required): Thesis title.
  * `slug` (String, Optional): Route identifier safe path.
  * `career` / `level` / `student` (String / Null): Academic metadata.
  * `director` / `coDirector` / `otherAdvisors` (String / Null): Leadership.
  * `startDate` / `endDate` (ISO Date Strings, Optional).
  * `summary` / `reportUrl` / `website` (String / Null): Description and links.
  * `progress` (Integer String / Null): Milestone progress.
  * `keywords` (Comma-separated string / Null): Scientific tags.
  * `featured` (Boolean string, `"true"`/`"false"`).
  * `tags` (Comma-separated string / Null): Categorizations.
  * `members` / `projects` / `publications` / `scholarships` (Array of Strings): Selected IDs to connect.
  * `ignoreDuplicateCheck` (Boolean string, `"true"`/`"false"`).
* **Outputs**:
  * Success: `{ success: true }`
  * Title Duplicate: `{ success: false, duplicate: true, error: string }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`theses/actions.ts:L20-121`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L20-L121)
* **Confidence**: `[Observed]`

#### Server Action: `updateThesis`
* **Contract Endpoint**: Server Action invoked by `/theses/[slug]/edit`.
* **Input Parameters**: `thesisId` (String), and `formData` (FormData matching `createThesis` schema).
* **Outputs**:
  * Success: `{ success: true }`
  * Title Duplicate: `{ success: false, duplicate: true, error: string }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`theses/actions.ts:L123-217`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L123-L217)
* **Confidence**: `[Observed]`

#### Server Action: `deleteThesis`
* **Contract Endpoint**: Server Action invoked by `DeleteThesisButton`.
* **Input Parameters**: `thesisId` (String).
* **Outputs**:
  * Success: `{ success: true }`
* **Evidence**: [`theses/actions.ts:L219-230`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/theses/actions.ts#L219-L230)
* **Confidence**: `[Observed]`

---

### 6. Negative Findings
* **No Completion progress History/Audit**: Although the system records updates to progress percentages in the main audit log, there is **no observed progress history tracking table** detailing when progress went from 20% to 30%, which user modified it, or plotting historical milestones.
* **No Automated File Safety Scanner**: The system stores the manuscript file path as a simple `reportUrl` string URL. There is **no observed file storage manager, scanner, or validation check** verifying the validity or safety of the PDF link provided.

---

### 7. Open Questions
* **Thesis Committee Members and Lab Members relations**: The thesis details page displays "Thesis Committee Advisors" as a read-only comma-separated text string. We should check if these external advisors can be formally registered as Member records or if they are permanently kept as plain text metadata.

---

## 📚 Module E: Scholarships Management

This module covers the academic scholarships catalog, dynamic search and status/type filtering, curation forms, and relationships connecting scholarships to lab members, projects, and academic theses.

---

### 1. Application Overview (Module E)
The system exposes a public directory of academic scholarships and professional fellowships financed by external scientific institutions (such as CONICET, ANPCyT, UNLP). The directory catalog supports dynamic search keywords, status filters (ongoing, completed), type dropdown filters (Doctoral, Postdoctoral, Training), and pagination. Curators (users holding [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) roles) can create, edit, and delete [Scholarship](Shared-Domain-Glossary#scholarship) profiles. Scholarship records track the student holder, funding agency, academic level/type, directors/co-directors, and start/end dates. Clean deletion is fully supported without referential checks blocking the deletion.

---

### 2. Screen Inventory

#### Screen E1: Academic Scholarships Directory Page (`/scholarships`)
* **Purpose**: Directory catalog listing all research laboratory scholarships and fellowships.
* **Observable Interface Widgets**:
  * **Hero Banner**: Displays high-contrast title "Academic Scholarships" and description over a styled gradient backdrop (`linear-gradient(135deg, var(--mui-palette-primary-main) 0%, var(--mui-palette-primary-dark) 100%)`) with an overlay wave SVG element. Contains the "Add Scholarship" button (visible only to [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) roles).
  * **Scholarship Filters component**:
    * **Search Keywords Input**: Textbox named `q` that filters scholarships in real-time by title, student, advisors, or funding agency.
    * **Type Dropdown**: Select menu named `type` populating values dynamically from [System Option](Shared-Domain-Glossary#system-option) lookups under `listName = scholarshipType` (e.g. Doctoral, Postdoctoral, Training).
    * **Status Dropdown**: Select menu named `status` filtering by Ongoing (endDate >= now or null) or Completed (endDate < now).
    * **Limit Select Dropdown**: Menu `limit` configuring pagination size (10, 20, 30, or 100 items per page).
    * **Loading Transition Callout**: (Visible when filtering is active) displays a pulsing text indicator.
  * **Scholarships Cards Grid**: Renders card items containing:
    * Type Badge Chip: Outlined metadata badge displaying the fellowship category (e.g. Doctoral).
    * Status Badge Chip: High-contrast chip displaying "Completed" (green) or "Ongoing" (orange).
    * Scholarship Title (links to `/scholarships/[slug]`).
    * Timeline Details Box: Timeline years (`Timeline: startYear – endYear` or `Completed`/`Ongoing`), Student Name, Funding Agency, Director Name, and Co-Director Name.
    * Summary Snippet: Renders up to 3 lines of the scholarship summary abstract.
    * Keyword Badges: Badge chips displaying `#tag` (up to 4 tags are shown).
  * **Pagination Component**: Bottom controls to navigate across pages.
* **Flows & Navigation**:
  * Selecting any dropdown option or typing search queries triggers URL parameter transitions via router pushes (`?q=query&type=type&status=status`), resetting page offsets.
  * Clicking a card navigates to `/scholarships/[slug]`.
  * Clicking "Add Scholarship" navigates to `/scholarships/new`.

#### Screen E2: Scholarship Detail Page (`/scholarships/[slug]`)
* **Purpose**: Public detail view of a scholarship, detailing its parameters, funding agency, and associated lab projects and theses.
* **Observable Interface Widgets**:
  * **Hero Header Banner**: Gradient banner rendering type chip, scholarship title, timeline, "Edit Scholarship" button, and "Delete Scholarship" button.
  * **Left Column**:
    * **Scholarship Summary Card**: Renders the full `summary` text (respecting white space formatting), or a placeholder italic text if empty.
    * **Related Projects Card**: (Rendered only if associated projects exist) list of research [Projects](Shared-Domain-Glossary#project) supporting or funded under the scholarship.
  * **Right Sidebar**:
    * **Scholarship Profile Details Card**: Lists the `Student`, `Funding Institution`, `Director`, and `Co-Director`.
    * **Involved Lab Members Card**: Renders a list displaying each associated member's photo avatar, full name (clicking navigates to `/members/[slug]`), and lab position.
    * **Related Theses Card**: (Rendered only if associated theses exist) lists academic [Theses](Shared-Domain-Glossary#thesis) linked to this student's fellowship (clicking navigates to `/theses/[slug]`).
    * **Keywords Card**: Lists tag cloud badges.
* **Flows & Navigation**:
  * Clicking "Edit Scholarship" navigates to `/scholarships/[slug]/edit`.
  * Clicking "Delete Scholarship" triggers the Delete Confirmation Dialog.
  * Clicking related researchers or deliverables redirects to their respective detail pages.

#### Screen E3: Scholarship Form Page (`/scholarships/new` & `/scholarships/[slug]/edit`)
* **Purpose**: Content management interface allowing authorized curators to register new or modify existing academic fellowships.
* **Observable Interface Widgets**:
  * **Scholarship Title TextField**: Standard text input (Required).
  * **SEO Slug TextField**: Route URL path input (Required). Displays an "Auto-Generated" green badge chip if the slug is set to automatically track the title, or a "Reset Auto" button if the actor has overridden the slug.
  * **Student Name & Funding Agency TextFields**: Inputs for student holder and financing organization.
  * **Scholarship Type select**: Dropdown Select (loaded dynamically from [System Option](Shared-Domain-Glossary#system-option) lookups).
  * **Leadership TextFields**: `Director Name` and `Co-Director Name`.
  * **Timelines DatePickers**: `Start Date` and `End Date (Expected)`.
  * **Summary textarea**: Multiline text editor (6 rows).
  * **Research Topics Widget**: Tag creator managing scholarship keyword tags.
  * **Multi-Selectors Grid**: Special list selectors:
    * `MemberSelector`: Association checkbox grid with search filter.
    * `ProjectSelector`: Project association checkbox grid.
    * `ThesisSelector`: Thesis association checkbox grid.
* **Flows & Navigation**:
  * Typing in `Scholarship Title` auto-generates the lowercase URL-safe slug unless the user manually edits the `SEO Slug` field (marking it as overridden).
  * Clicking "Reset Auto" deletes manual overrides and syncs the slug back to the title's input.
  * Clicking "Cancel" returns the actor to `/scholarships/[slug]` or `/scholarships`.
  * Submitting form performs validation checks. If a duplicate title is returned, a confirm dialog is shown asking the user whether they want to bypass validation.

---

### 3. Requirements-Analysis Scenarios

#### Scenario E1: Add Scholarship
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Create a new student scholarship profile in the academic directory.
* **Preconditions**:
  * The actor has an active authenticated session holding Curator permissions.
  * The actor is on the `/scholarships/new` page.
* **Trigger**: The actor inputs scholarship parameters and clicks "Create Scholarship".
* **Main Flow**:
  1. The actor inputs Scholarship Title `"CONICET Doctoral Scholarship in Information Systems"`.
  2. The system automatically normalizes and sets the SEO Slug value to `"conicet-doctoral-scholarship-in-information-systems"`.
  3. The actor inputs Student `"Laura G. Rossi"`, Funding Agency `"CONICET"`, and selects Type `"Doctoral"`.
  4. The actor inputs Director `"Alejandro Fernandez"` and Co-Director `"Jose Delle Ville"`.
  5. The actor selects one associated project and one academic thesis using selectors.
  6. The actor clicks "Create Scholarship".
  7. The system queries the database to ensure no matching scholarship title exists case-insensitively.
  8. The system invokes the `createScholarship` Server Action, inserting the new record into the `Scholarship` database table, establishing many-to-many connections with selected member profiles and projects, writing a `CREATE` log to the [Audit Log](Shared-Domain-Glossary#audit-log) table, revalidating the `/scholarships` cache, and redirecting back to `/scholarships`.
* **Alternative Flows**:
  * **Bypassing Duplicate Title Interceptor**:
    * If the title match check detects a duplicate title record, the server returns a duplicate error.
    * The client form catches the status and displays a browser confirmation modal: `"A scholarship titled 'CONICET Doctoral Scholarship in Information Systems' already exists. Do you want to save this scholarship entry anyway?"`.
    * The actor clicks "OK" to bypass.
    * The client appends `"ignoreDuplicateCheck" = "true"` to the form data and resubmits.
    * The server action receives the bypass parameter, ignores the title check, and successfully registers the scholarship.
* **Error or Empty States**:
  * **Missing Required Fields**: If the scholarship title is empty, the form displays the validation warning and halts the submission.
  * **Duplicate Slug Clash**: If another scholarship already uses the slug `"conicet-doctoral-scholarship-in-information-systems"`, the action fails with the warning `"The slug 'conicet-doctoral-scholarship-in-information-systems' is already taken. Please customize it."`
* **Postconditions**: The new scholarship profile is successfully inserted, related members and projects linked, an audit entry captured, and the directory lists the scholarship.
* **Involved Screens**: [Scholarship Form Page (`/scholarships/new`)](#screen-e3), [Academic Scholarships Directory Page (`/scholarships`)](#screen-e1).
* **Involved Entities**: [Scholarship (Beca)](Shared-Domain-Glossary#scholarship), [Member (Miembro)](Shared-Domain-Glossary#member), [Project (Proyecto)](Shared-Domain-Glossary#project), [Thesis (Tesis)](Shared-Domain-Glossary#thesis), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`scholarships/actions.ts:L20-108`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L20-L108), [`scholarships/ScholarshipForm.tsx:L122-177`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/ScholarshipForm.tsx#L122-L177).
* **Confidence**: `[Observed]`

#### Scenario E2: Associate Scholarship to Project
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Link an existing student fellowship to an active research project funding line.
* **Preconditions**:
  * Both the target scholarship and project exist.
  * The actor is on the `/scholarships/[slug]/edit` form screen.
* **Trigger**: The actor checks the target project in the selector and clicks "Save Changes".
* **Main Flow**:
  1. The actor views the `ProjectSelector` checkbox grid.
  2. The actor types project keywords in the selector search bar to filter cards.
  3. The actor checks the checkbox on the target project card to link it.
  4. The actor clicks "Save Changes".
  5. The system executes the `updateScholarship` Server Action.
  6. The server updates the record in the `Scholarship` database table, overwrites many-to-many project connections using Prisma's `set` operation, writes an `UPDATE` log to the [Audit Log](Shared-Domain-Glossary#audit-log), revalidates paths, and redirects back to `/scholarships/[slug]`.
* **Postconditions**: The scholarship's project linkages are updated in the database and immediately display in the scholarship's detail screen.
* **Involved Screens**: [Scholarship Form Page (`/scholarships/[slug]/edit`)](#screen-e3), [Scholarship Detail Page (`/scholarships/[slug]`)](#screen-e2).
* **Involved Entities**: [Scholarship (Beca)](Shared-Domain-Glossary#scholarship), [Project (Proyecto)](Shared-Domain-Glossary#project), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`scholarships/actions.ts:L148-181`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L148-L181).
* **Confidence**: `[Observed]`

---

### 4. Business Rules

#### Rule E1: Curator Authorization Tier
* **Constraint**: All mutating operations (`CREATE`, `UPDATE`, `DELETE`) on scholarship profiles must be rejected immediately unless the user has an active authenticated session holding either the [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) role.
* **Evidence**: [`scholarships/actions.ts:L9-18`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L9-L18)
* **Confidence**: `[Observed]`

#### Rule E2: Title Duplicate Interceptor Bypass
* **Constraint**: Unless explicitly bypassed by sending `ignoreDuplicateCheck = true`, the system must prevent the registration of multiple scholarships with identical titles (compared case-insensitively). The client-side form captures this block and prompts the user with a browser confirmation modal to allow the bypass.
* **Evidence**: [`scholarships/actions.ts:L31-46`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L31-L46), [`scholarships/ScholarshipForm.tsx:L147-166`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/ScholarshipForm.tsx#L147-L166)
* **Confidence**: `[Observed]`

#### Rule E3: Dynamic Option Type Categorization
* **Constraint**: Dropdown scholarship types are dynamically fetched from Lookups in [System Option](Shared-Domain-Glossary#system-option) under `listName = scholarshipType`. If empty, defaults to `["Doctoral", "Postdoctoral", "Training"]`.
* **Evidence**: [`scholarships/page.tsx:L97-106`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/page.tsx#L97-L106)
* **Confidence**: `[Observed]`

#### Rule E4: Ongoing Status Determination
* **Constraint**: In directory lists, a scholarship's ongoing/completed status is calculated dynamically. If `endDate` is set and is prior to the current date/time, it is classified as "Completed"; otherwise, it is classified as "Ongoing".
* **Evidence**: [`scholarships/page.tsx:L48-60`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/page.tsx#L48-L60)
* **Confidence**: `[Observed]`

#### Rule E5: Clean Orphan Deletion (No Referential Block)
* **Constraint**: Unlike projects and members, there is **no observed referential block** preventing the deletion of a scholarship. Deletion is executed directly without checks for associated projects or theses.
* **Evidence**: [`scholarships/actions.ts:L193-204`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L193-L204)
* **Confidence**: `[Observed]`

#### Rule E6: Mandatory Audit Log Tracking
* **Constraint**: Every successful scholarship creation, modification, or deletion must instantly generate an entry in the transactional [Audit Log](Shared-Domain-Glossary#audit-log) table, recording the action type, entity type `"Scholarship"`, scholarship ID, slug, and curator details.
* **Evidence**: [`scholarships/actions.ts:L101`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L101), [`scholarships/actions.ts:L183`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L183), [`scholarships/actions.ts:L200`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L200)
* **Confidence**: `[Observed]`

#### Rule E7: Plural Directors Legacy Field
* **Constraint**: The fields `director` and `coDirector` are named singular in the database schema to avoid high-impact migrations, but are conceptually plural and may contain multiple director/co-director names (typically formatted as comma-separated values).
* **Evidence**: [`Shared-Domain-Glossary.md:L174-176`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-wiki/Shared-Domain-Glossary.md#L174-L176)
* **Confidence**: `[Observed]`

---

### 5. Data and API Contracts

#### Server Action: `createScholarship`
* **Contract Endpoint**: Server Action invoked by `/scholarships/new`.
* **Input Parameters (FormData)**:
  * `title` (String, Required): Scholarship title.
  * `slug` (String, Optional): Route identifier safe path.
  * `type` (String / Null): Academic type.
  * `student` (String / Null): Holder student name.
  * `director` / `coDirector` (String / Null): Mapped supervisors.
  * `fundingAgency` (String / Null): External financing organization.
  * `startDate` / `endDate` (ISO Date Strings, Optional).
  * `summary` (String / Null): Description abstract.
  * `tags` (Comma-separated string / Null): Topic keywords.
  * `members` / `projects` / `theses` (Array of Strings): Selected IDs to connect.
  * `ignoreDuplicateCheck` (Boolean string, `"true"`/`"false"`).
* **Outputs**:
  * Success: `{ success: true }`
  * Title Duplicate: `{ success: false, duplicate: true, error: string }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`scholarships/actions.ts:L20-108`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L20-L108)
* **Confidence**: `[Observed]`

#### Server Action: `updateScholarship`
* **Contract Endpoint**: Server Action invoked by `/scholarships/[slug]/edit`.
* **Input Parameters**: `scholarshipId` (String), and `formData` (FormData matching `createScholarship` schema).
* **Outputs**:
  * Success: `{ success: true }`
  * Title Duplicate: `{ success: false, duplicate: true, error: string }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`scholarships/actions.ts:L110-191`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L110-L191)
* **Confidence**: `[Observed]`

#### Server Action: `deleteScholarship`
* **Contract Endpoint**: Server Action invoked by `DeleteScholarshipButton`.
* **Input Parameters**: `scholarshipId` (String).
* **Outputs**:
  * Success: `{ success: true }`
* **Evidence**: [`scholarships/actions.ts:L193-204`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/scholarships/actions.ts#L193-L204)
* **Confidence**: `[Observed]`

---

### 6. Negative Findings
* **No Budget details**: The scholarship records track timelines, student, directors, and agency, but there is **no observed budget amount, stipend, or salary tracking field** configured (unlike research projects which have `amount`).
* **No Automated Agency Logo Mapping**: There is **no observed agency logo mapping or configuration** rendering the funding institution's branding automatically based on agency names.

---

### 7. Open Questions
* **Scholarship Duration Limits**: Standard scientific fellowships have strict statutory duration limits (e.g. 5 years for doctoral, 2 years for postdoctoral). We should check if these constraints are programmatically checked or if date entries are completely unrestricted.

---

## 📚 Module F: Publications & BibTeX Parsing Engine

This module covers the academic research bibliography catalog, citation copying widgets, dynamic DOI content negotiation resolver, local character-by-character BibTeX parsing engine, curation forms, and relationships connecting publications to co-author members, projects, and theses.

---

### 1. Application Overview (Module F)
The system exposes a public research bibliography catalog with pagination, search keywords, and associated lab members. Curators (users holding [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) roles) can create, edit, and delete [Publication](Shared-Domain-Glossary#publication) profiles. The module supports a dynamic DOI Content Negotiation resolver that fetches raw BibTeX directly from global servers (`doi.org`), alongside a local robust character-by-character BibTeX parser. Users can search publications by author or keywords, dynamically toggle and copy citations (in APA or IEEE formats), and download raw `.bib` files directly. Clean deletion is fully supported.

---

### 2. Screen Inventory

#### Screen F1: Research Bibliography Catalog Page (`/publications`)
* **Purpose**: Directory catalog listing all laboratory co-authored scientific publications.
* **Observable Interface Widgets**:
  * **Hero Banner**: Displays high-contrast title "Research Bibliography" and description over a styled gradient backdrop (`linear-gradient(135deg, var(--mui-palette-primary-main) 0%, var(--mui-palette-primary-dark) 100%)`) with an overlay wave SVG element. Contains the "Add Publication" button (visible only to [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) roles).
  * **Publication Filters component**:
    * **Search Keywords Input**: Textbox named `q` filtering list items in real-time by title, authors, or tag keywords.
    * **Type Dropdown**: Select menu named `type` filtering by publication category (e.g. article, inproceedings, etc.).
    * **Year Dropdown**: Select menu named `year` filtering by publication calendar year.
    * **Citation Style Dropdown**: Select menu named `style` to dynamically toggle the displayed citation layout (e.g. APA, IEEE, etc.).
    * **Limit Dropdown**: Menu `limit` configuring pagination size (10, 20, 30, or 100 items per page).
  * **Publications Catalog List**: Renders list card items containing:
    * Rendered HTML Citation: Dynamically styled citation HTML based on the active style (APA or IEEE) (clicking the citation or card navigates to `/publications/[slug]`).
    * Metadata Chips: Outlined chips for Type, Ranking, and Tag keywords.
    * PDF Button: (Visible only if open-access URL exists) links to the manuscript.
    * BibTeX Button: (Visible only if BibTeX source code exists) triggers citation download as a `.bib` file.
    * Copy Citation Button: Clipboard copy utility.
  * **Pagination Component**: Bottom controls to navigate across pages.
* **Flows & Navigation**:
  * Selecting search keywords or filter dropdowns updates parameters in the browser URL (`?q=query&type=type&year=year&style=style`), resetting page offsets.
  * Clicking a card navigates to `/publications/[slug]`.
  * Clicking "Add Publication" navigates to `/publications/new`.

#### Screen F2: Publication Detail Page (`/publications/[slug]`)
* **Purpose**: Public detail view of a publication, detailing its abstract, DOI, raw BibTeX code block, and associated lab projects, theses, and co-authors.
* **Observable Interface Widgets**:
  * **Hero Header Banner**: Gradient banner rendering type chip, publication title, "Edit Publication" button, and "Delete Publication" button.
  * **Left Column**:
    * **Bibliography Reference Card**: Renders a custom style selector, copy citation utility, and HTML formatted citation text.
    * **Publication Abstract Card**: (Rendered only if abstract exists) abstract description respecting white space formatting.
    * **BibTeX Source Entry Card**: Formatted raw BibTeX syntax displayed in a dark code block with a Copy BibTeX source utility button.
    * **Self-Archived Manuscript Card**: (Rendered only if PDF link is set) CTA button opening PDF link.
  * **Right Sidebar**:
    * **Publication Details Card**: Lists the `Publication Year`, `Type`, `DOI` link (redirects to `doi.org/<doi>` in a new tab), `Ranking / Tier` chip, and keywords badges.
    * **Involved Lab Members Card**: Lists co-authors displaying photo avatar, full name (clicking navigates to `/members/[slug]`), and lab position.
    * **Related Projects Card**: (Rendered only if associated projects exist) lists research [Projects](Shared-Domain-Glossary#project) that generated the paper.
    * **Related Theses Card**: (Rendered only if associated theses exist) lists student [Theses](Shared-Domain-Glossary#thesis) supporting the research.
* **Flows & Navigation**:
  * Clicking "Edit Publication" navigates to `/publications/[slug]/edit`.
  * Clicking "Delete Publication" triggers the Delete Confirmation Dialog.
  * Clicking related researchers or deliverables redirects to their respective detail pages.

#### Screen F3: Publication Form Page (`/publications/new` & `/publications/[slug]/edit`)
* **Purpose**: Content management interface allowing authorized curators to register new or modify existing academic publications.
* **Observable Interface Widgets**:
  * **DOI Import Box**: Input textfield for DOIs and a `"Resolve DOI"` button.
  * **BibTeX Import Box**: Multiline textarea for raw BibTeX citations and a `"Parse BibTeX"` button.
  * **Publication Title TextField**: Standard text input (Required).
  * **Authors Textfield**: Plaintext authors string (Required).
  * **Year input & Type Select**: Standard integer and category Select (Required).
  * **Featured Publication Switcher**: Highlights the paper in portal dashboard feeds.
  * **Resource & Administrative TextFields**: `DOI`, `Ranking`, `Self-Archiving URL`, and `Citation Key`.
  * **Abstract textarea**: Multiline description text.
  * **Research Topics Widget**: Tag creator managing keywords.
  * **Multi-Selectors Grid**: Special list selectors:
    * `MemberSelector`: Co-author association checkbox grid.
    * `ProjectSelector`: Project association checkbox grid.
    * `ThesisSelector`: Thesis association checkbox grid.
* **Flows & Navigation**:
  * Authorized curators can paste raw BibTeX or input a DOI and click resolve/parse. The system automatically populates the form fields based on the parsed tags.
  * Clicking "Cancel" returns the actor to `/publications/[slug]` or `/publications`.
  * Submitting the form checks for duplicate titles. If duplicate is returned, triggers confirmation warning to bypass validation.

---

### 3. Requirements-Analysis Scenarios

#### Scenario F1: Import BibTeX Publication
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Register a new publication in the bibliography by pasting a raw BibTeX citation entry.
* **Preconditions**:
  * The actor has an active authenticated session holding Curator permissions.
  * The actor is on the `/publications/new` page.
* **Trigger**: The actor pastes a BibTeX text block and clicks "Parse BibTeX".
* **Main Flow**:
  1. The actor pastes:
     ```bibtex
     @article{rossi2026hci,
       title={Human-Computer Interaction in the Wild},
       author={Rossi, Maria G. and Fernandez, Alejandro},
       year={2026},
       journal={ACM Transactions on Computer-Human Interaction},
       url={https://sedici.unlp.edu.ar/handle/...}
     }
     ```
  2. The actor clicks "Parse BibTeX".
  3. The system invokes the local character-by-character `parseBibtex` parser.
  4. The parser extracts citation key `"rossi2026hci"`, type `"article"`, title `"Human-Computer Interaction in the Wild"`, authors `"Rossi, Maria G. and Fernandez, Alejandro"`, year `2026`, open-access URL, and other metadata.
  5. The form fields are automatically populated with the parsed values.
  6. The actor selects two co-authors in the member selector.
  7. The actor clicks "Create Publication".
  8. The system queries the database to ensure no matching publication title exists case-insensitively.
  9. The system invokes the `createPublication` Server Action, slugifying the citation key, inserting the new record into the `Publication` database table, establishes connections, writing a `CREATE` log to the [Audit Log](Shared-Domain-Glossary#audit-log) table, revalidating caches, and redirecting back to `/publications`.
* **Alternative Flows**:
  * **DOI Content Negotiation Resolution**:
    * The actor inputs DOI `"10.1007/s11219-026-9654-2"` in the DOI import box and clicks `"Resolve DOI"`.
    * The server action issues a secure fetch request to `https://doi.org/10.1007/s11219-026-9654-2` requesting header `Accept: application/x-bibtex`.
    * The DOI server returns a validated BibTeX text.
    * The server invokes `parseBibtex` and returns the populated data, filling the form automatically.
  * **Bypassing Duplicate Title Interceptor**:
    * If the title match check detects a duplicate title record, the server returns a duplicate error.
    * The client form catches the status and displays a browser confirmation modal: `"A publication titled 'Human-Computer Interaction in the Wild' already exists. Do you want to save this publication entry anyway?"`.
    * The actor clicks "OK" to bypass.
    * The client appends `"ignoreDuplicateCheck" = "true"` to the form data and resubmits.
    * The server action receives the bypass parameter, ignores the title check, and successfully registers the publication.
* **Error or Empty States**:
  * **Malformed BibTeX format**: If the pasted string is invalid, the parser returns `"Invalid BibTeX format: Could not find @type{citation_key,"` and halts form filling.
* **Postconditions**: The new publication profile is successfully inserted, related members linked, an audit entry captured, and the directory lists the publication.
* **Involved Screens**: [Publication Form Page (`/publications/new`)](#screen-f3), [Research Bibliography Catalog Page (`/publications`)](#screen-f1).
* **Involved Entities**: [Publication (Publicación)](Shared-Domain-Glossary#publication), [Member (Miembro)](Shared-Domain-Glossary#member), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`publications/actions.ts:L32-162`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L32-L162), [`publications/actions.ts:L167-209`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L167-L209), [`publications/actions.ts:L238-340`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L238-L340).
* **Confidence**: `[Observed]`

#### Scenario F2: Search Publications by Author
* **Actor**: [User](Shared-Domain-Glossary#user) (Visitor)
* **Goal**: Find research papers co-authored by a specific scientist.
* **Preconditions**:
  * The actor is on the `/publications` catalog page.
* **Trigger**: The actor inputs a search keyword and clicks Filter.
* **Main Flow**:
  1. The actor inputs `"Rossi"` in the keyword search bar.
  2. The actor clicks "Filter".
  3. The system reloads the page with URL parameters `?q=Rossi`.
  4. The server queries all publications.
  5. The server filters results in-memory by verifying case-insensitive matches in `title`, `authors`, or `tags`.
  6. The client displays the matched publications.
* **Postconditions**: Only Rossi's papers are listed.
* **Involved Screens**: [Research Bibliography Catalog Page (`/publications`)](#screen-f1).
* **Involved Entities**: [Publication (Publicación)](Shared-Domain-Glossary#publication).
* **Evidence**: [`publications/page.tsx:L63-74`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/page.tsx#L63-L74).
* **Confidence**: `[Observed]`

#### Scenario F3: Toggle Featured Publication
* **Actor**: [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Mark a paper as featured.
* **Preconditions**:
  * The target publication exists.
  * The actor is on the `/publications/[slug]/edit` form screen.
* **Trigger**: The actor checks the "Featured Publication" switch and submits the form.
* **Main Flow**:
  1. The actor checks the "Featured Publication" checkbox.
  2. The actor clicks "Save Changes".
  3. The system executes the `updatePublication` Server Action setting the database field `featured = true`.
  4. The system logs an `UPDATE` action to the [Audit Log](Shared-Domain-Glossary#audit-log), revalidates paths, and redirects back to `/publications/[slug]`.
* **Postconditions**: The publication's featured flag is updated to `true` in the database, qualifying it for high-visibility home feeds.
* **Involved Screens**: [Publication Form Page (`/publications/[slug]/edit`)](#screen-f3), [Publication Detail Page (`/publications/[slug]`)](#screen-f2).
* **Involved Entities**: [Publication (Publicación)](Shared-Domain-Glossary#publication), [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`publications/actions.ts:L325`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L325), [`publications/actions.ts:L432`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L432).
* **Confidence**: `[Observed]`

---

### 4. Business Rules

#### Rule F1: Curator Authorization Tier
* **Constraint**: All mutating operations (`CREATE`, `UPDATE`, `DELETE`) on publication profiles must be rejected immediately unless the user has an active authenticated session holding either the [EDITOR](Shared-Domain-Glossary#role) or [ADMIN](Shared-Domain-Glossary#role) role.
* **Evidence**: [`publications/actions.ts:L214-222`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L214-L222)
* **Confidence**: `[Observed]`

#### Rule F2: Character-by-Character BibTeX Parsing
* **Constraint**: The BibTeX parsing engine is fully local and character-by-character robust, parsing entry types, citation keys, brace-enclosed values (handling nesting brace counts), quote-enclosed values (handling escape double quotes), and unquoted values.
* **Evidence**: [`publications/actions.ts:L32-162`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L32-L162)
* **Confidence**: `[Observed]`

#### Rule F3: Title Duplicate Interceptor Bypass
* **Constraint**: Unless explicitly bypassed by sending `ignoreDuplicateCheck = true`, the system must prevent the registration of multiple publications with identical titles (compared case-insensitively). The client-side form captures this block and prompts the user with a browser confirmation modal to allow the bypass.
* **Evidence**: [`publications/actions.ts:L268-281`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L268-L281), [`publications/actions.ts:L374-389`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L374-L389)
* **Confidence**: `[Observed]`

#### Rule F4: BibTeX JSON Standardization
* **Constraint**: The raw parsed tags and citation keys are permanently saved in a structured JSON database column named `bibtexData` (containing fields: `citationKey`, `entryType`, `entryTags` object).
* **Evidence**: [`publications/actions.ts:L295-312`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L295-L312)
* **Confidence**: `[Observed]`

#### Rule F5: Clean Orphan Deletion (No Referential Block)
* **Constraint**: Unlike projects and members, there is **no observed referential block** preventing the deletion of a publication. Deletion is executed directly without checks for associated projects or theses.
* **Evidence**: [`publications/actions.ts:L455-470`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L455-L470)
* **Confidence**: `[Observed]`

#### Rule F6: Mandatory Audit Log Tracking
* **Constraint**: Every successful publication creation, modification, or deletion must instantly generate an entry in the transactional [Audit Log](Shared-Domain-Glossary#audit-log) table, recording the action type, entity type `"Publication"`, publication ID, slug, and curator details.
* **Evidence**: [`publications/actions.ts:L333`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L333), [`publications/actions.ts:L445`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L445), [`publications/actions.ts:L463`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L463)
* **Confidence**: `[Observed]`

---

### 5. Data and API Contracts

#### Server Action: `createPublication`
* **Contract Endpoint**: Server Action invoked by `/publications/new`.
* **Input Parameters (Object)**:
  * `title` (String, Required): Publication title.
  * `authors` (String, Required): Plaintext authors string.
  * `year` (Number, Required): Publication year.
  * `type` (String, Required): Category type.
  * `ranking` / `selfArchivingUrl` / `doi` / `abstract` (String, Optional).
  * `tags` (Array of Strings, Optional): Topic keywords.
  * `members` / `projects` / `theses` (Array of Strings, Optional): Links.
  * `citationKey` (String, Optional).
  * `customEntryTags` (Record Object, Optional).
  * `featured` (Boolean, Optional).
  * `ignoreDuplicateCheck` (Boolean, Optional).
* **Outputs**:
  * Success: `{ success: true, slug: string }`
  * Title Duplicate: `{ success: false, duplicate: true, error: string }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`publications/actions.ts:L238-340`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L238-L340)
* **Confidence**: `[Observed]`

#### Server Action: `updatePublication`
* **Contract Endpoint**: Server Action invoked by `/publications/[slug]/edit`.
* **Input Parameters**: `slug` (String), and `data` (Object matching `createPublication` schema).
* **Outputs**:
  * Success: `{ success: true, slug: string }`
  * Title Duplicate: `{ success: false, duplicate: true, error: string }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`publications/actions.ts:L342-453`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L342-L453)
* **Confidence**: `[Observed]`

#### Server Action: `deletePublication`
* **Contract Endpoint**: Server Action invoked by `DeletePublicationButton`.
* **Input Parameters**: `id` (String).
* **Outputs**:
  * Success: `{ success: true }`
  * Error: `{ success: false, error: string }`
* **Evidence**: [`publications/actions.ts:L455-470`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/publications/actions.ts#L455-L470)
* **Confidence**: `[Observed]`

---

### 6. Negative Findings
* **No BibTeX Bulk Files Imports**: Although the form lets curators parse a single BibTeX citation block, there is **no observed bulk upload BibTeX file import** processing multiple citations synchronously.
* **No Automated Citation Verification**: The system relies on the parsed tags and formatting rules to render APA or IEEE references. There is **no observed third-party API verification** (e.g. CrossRef lookups) validating whether authors or journals match official registrations.

---

### 7. Open Questions
* **DOI Network Caching**: DOI Content Negotiation is performed dynamically via fetch requests. We should check if the server applies any local database or memory caching on successful DOI lookups to prevent network rate limits.

---
---

## 📚 Module G: Custom Report Builder & Layout Engine

This module covers the dynamic, highly custom academic research report builder. It enables authenticated portal researchers to design, configure, arrange, preview, print, or download tailored summaries of scientific laboratory achievements.

---

### 1. Application Overview (Module G)
Adhering to Domain-Driven Design (DDD) principles, the reporting domain is represented by the [Report](Shared-Domain-Glossary#report) Core Domain entity. It is decoupled from IAM authentication contexts and infrastructure details. Templated [Report](Shared-Domain-Glossary#report) configurations are persisted in the database as a plain JSON array of blocks (`blocks` field). This array tracks custom sorting, filtering parameters, and custom block rendering templates (`template` field). 

Through the Report Builder, active users can dynamically add dynamic elements (Publications, Projects, Scholarships, Theses blocks) alongside free-form Markdown text blocks. Each dynamic block incorporates an editable micro-template engine supporting property substitution (`{{variable}}`), unescaped HTML (`{{{citationHtml}}}`), conditionals (`{{#if variable}}...{{else}}...{{/if}}`), and pattern-based date formatting (`{{date startDate "MM/YYYY"}}`). Dynamic blocks execute server-side query actions (`queryPublications`, `queryProjects`, etc.) filtering catalog records by timeline range, specific [Member](Shared-Domain-Glossary#member) relations, or document classifications. The interface integrates a live preview canvas matching standard A4 dimensions. This preview re-compiles in real-time as users modify filters or templates. Finished documents can be distraction-free reviewed, exported as clean Markdown text files (`.md`), or natively printed/downloaded to PDF.

---

### 2. Screen Inventory

#### Screen G1: Saved Reports Dashboard Page (`/reports/builder` - List Mode)
* **Purpose**: Directory of all custom scientific report templates designed and saved by the active researcher.
* **Observable Interface Widgets**:
  * **Dashboard Header**: Displays title "Saved Configs" and the `"Create New Report"` CTA button.
  * **Loader Spinner**: Displays during template fetches.
  * **Saved Reports Grid**: Displays cards representing saved [Report](Shared-Domain-Glossary#report) records. Each card displays:
    * Report Title: Renders the [Report](Shared-Domain-Glossary#report) title (clicking it opens Screen G3).
    * Metadata Details: Displays `Created` date, `Modified` date, and total `Blocks` count.
    * Action Buttons: `"View"` (navigates to Screen G3), `"Edit"` (navigates to Screen G2), and `"Delete"` (triggers deletion).
  * **No Reports Card**: (Visible only if no templates exist) outlines helper guidance with a `"Compose Report"` button.
* **Flows & Navigation**:
  * Clicking `"Create New Report"` or `"Compose Report"` bootstraps a default template structure and navigates to Screen G2.
  * Clicking `"View"` or a report card's title redirects the user to Screen G3.
  * Clicking `"Edit"` loads the layout configuration and redirects the user to Screen G2.
  * Clicking `"Delete"` triggers the delete confirmation alert, calling `deleteReport`.

#### Screen G2: Report Builder Editor Page (`/reports/builder` - Editor Mode)
* **Purpose**: The interactive workspace where curators compose, configure, rearrange, and save custom multi-block summaries.
* **Observable Interface Widgets**:
  * **Title Input & Actions Panel**:
    * Report Title TextField: Input box to rename the template.
    * Navigation & Storage Buttons: `"Back to List"` button, `"Save Report"` button, and `"View Full Screen"` button (visible only if report was saved).
  * **Element Palette Card**: Renders buttons to append new blocks: `"Markdown Block"`, `"Publications Block"`, `"Projects Block"`, `"Scholarships Block"`, and `"Thesis Block"`.
  * **Blocks Configuration Panel**: A stacked list of active blocks. Each block card renders:
    * Block Header: Displays index number, type badge (e.g. `markdown`, `publications`), `"Up"`/`"Down"` reordering buttons, and a `"Delete"` button.
    * Markdown Textarea: (Markdown type only) Multiline text input styled with monospace font for rich description entries.
    * Publications Config Fields: (Publications type only) `"Citation format"` dropdown (APA, Vancouver, Harvard, BibTeX), `"Start Year"` and `"End Year"` textfields, and a chip selector group of all distinct `publicationTypes`.
    * Deliverables Config Fields: (Projects, Scholarships, Theses types) Timeline range inputs (from/to) and level/type chip groups (e.g. `thesisLevels` or `scholarshipTypes`).
    * Member Filter Chip Group: (Active in all dynamic blocks) Checklist of all laboratory [Member](Shared-Domain-Glossary#member) records. Selecting members restricts block records.
    * Sort Controls: (All dynamic blocks) `"Sort By"` dropdown (Timeline/Year, Title) and `"Direction"` dropdown (Ascending, Descending).
    * Block Rendering Template Editor: (All dynamic blocks) Multiline text field with a `"Reset Default Template"` action button, displaying available handlebars variables and date helpers.
    * Items Counter: Chip displaying the number of database records matching the active filters.
  * **Live Preview Sidebar / Right Column**: A sticky card container designed as a standard A4 card layout. It renders a clean page layout of the compiled report (markdown parsed text, formatted bibliography citations, concatenated project timelines, and summary details), updating automatically when filters or templates change. Contains a loading screen overlay during compilations.
* **Flows & Navigation**:
  * Clicking any palette item appends a new block to the stack and schedules a compile.
  * Clicking block `"Up"` or `"Down"` reorders blocks in the array, dynamically re-rendering the editor list and A4 preview.
  * Modifying any filter, sort, or member selection triggers immediate server action querying, updating the block's items counter and the live A4 preview.
  * Clicking `"Save Report"` initiates title checks. If a naming conflict is found, triggers an interactive choice modal.

#### Screen G3: Distraction-Free Report View Page (`/reports/builder` - View Mode)
* **Purpose**: Clean document preview sheet optimized for distraction-free reading, markdown compiling, and printing.
* **Observable Interface Widgets**:
  * **Reader Control Card**: Gradient banner showing the report title, `"Back to List"` button, `"Edit Config"` button, `"Export Markdown"` button, and `"Print to PDF"` button.
  * **Centered A4 Sheet Canvas**: Renders the complete, high-fidelity compilation of report blocks inside an A4 container, displaying clean citation text, rich-text markdown layouts, and project/thesis summaries.
* **Flows & Navigation**:
  * Clicking `"Back to List"` returns the researcher to Screen G1.
  * Clicking `"Edit Config"` redirects the researcher back to Screen G2.
  * Clicking `"Export Markdown"` compiles the blocks array into a formatted Markdown string (`.md`) and downloads it.
  * Clicking `"Print to PDF"` triggers the browser's native print screen (`window.print()`), applying print stylesheets to hide headers and menus.

---

### 3. Requirements-Analysis Scenarios

#### Scenario G1: Assemble Custom Report
* **Actor**: [User](Shared-Domain-Glossary#user) (Authenticated researcher)
* **Goal**: Build and save a custom laboratory activity report including text headers and filtered publications.
* **Preconditions**:
  * The researcher has an active authenticated session.
  * The researcher is on Screen G1.
* **Trigger**: The researcher clicks `"Create New Report"`.
* **Main Flow**:
  1. The system loads Screen G2 displaying a default title "New Research Report" and a bootstrap Markdown welcome block.
  2. The researcher changes the title to `"Lab Annual Report 2026"`.
  3. The researcher clicks `"Publications Block"` in the palette card. A new publications block card is appended at index 2.
  4. The researcher enters `"2025"` in the Start Year and `"2026"` in the End Year input boxes.
  5. The researcher selects co-authors from the member filter chip list. The system invokes `queryPublications` Server Action, updating the block's preview list.
  6. The researcher selects `"APA Style Guide"` from the citation format selector. The live A4 preview re-renders, displaying co-authors' publications formatted in APA.
  7. The researcher clicks `"Save Report"`.
  8. The system invokes `saveReport` Server Action. The server verifies there is no existing report named "Lab Annual Report 2026" owned by the researcher, inserts the new record, and returns a success status.
  9. The system redirects the researcher to the dashboard (Screen G1) showing the new report card.
* **Alternative Flows**:
  * **Bypassing Title Collisions via Overwrite**:
    * If the database contains an existing report titled "Lab Annual Report 2026" for this user, the server returns `duplicate: true` with the conflicting ID.
    * The client interface catches this state and displays a confirmation dialog: `"A report titled 'Lab Annual Report 2026' already exists. Click OK to OVERWRITE the existing report, or click CANCEL to save it as a new separate copy."`
    * The researcher clicks `"OK"`.
    * The system invokes `saveReport` appending `ignoreDuplicateCheck: true` and the conflicting ID.
    * The server updates the existing report, revalidates caches, and saves the changes.
  * **Bypassing Title Collisions via Renamed Copy**:
    * If the researcher clicks `"Cancel"` in the confirmation dialog, the client automatically renames the title to `"Lab Annual Report 2026 (Copy)"`.
    * The system resubmits the request as a new record with `ignoreDuplicateCheck: true`.
    * The server creates a separate report, preserves the old template, and redirects to Screen G1.
* **Postconditions**: The custom template is transactionally saved to the database and is visible on the dashboard.
* **Involved Screens**: [Saved Reports Dashboard Page (`/reports/builder`)](#screen-g1), [Report Builder Editor Page (`/reports/builder`)](#screen-g2).
* **Involved Entities**: [Report (Reporte)](Shared-Domain-Glossary#report), [User (Usuario)](Shared-Domain-Glossary#user).
* **Evidence**: [`reports/actions.ts:L401-465`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L401-L465), [`reports/builder/ReportBuilderClient.tsx:L100-173`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/builder/ReportBuilderClient.tsx#L100-L173), [`reports/builder/ReportBuilderClient.tsx:L333-399`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/builder/ReportBuilderClient.tsx#L333-L399).
* **Confidence**: `[Observed]`

#### Scenario G2: Apply Dynamic Filter to Block
* **Actor**: [User](Shared-Domain-Glossary#user) (Authenticated researcher)
* **Goal**: Restrict a projects block within a report to a specific co-author and year range.
* **Preconditions**:
  * Screen G2 is loaded with a report containing a projects block.
* **Trigger**: The researcher clicks a member filter chip or edits dates.
* **Main Flow**:
  1. The researcher selects member chip `"Rossi, Maria"`.
  2. The system appends the member ID to the block's `filters.memberIds` array.
  3. The editor detects the state update and invokes the `queryProjects` Server Action passing `{ memberIds: ["rossi-id"], startYear: undefined, endYear: undefined }`.
  4. The server queries projects that list "Rossi, Maria" in their associated members.
  5. The server returns the matching records.
  6. The editor updates the block's compiled items array and increments the items counter badge.
  7. The live A4 preview card on the right column re-compiles and displays Rossi's projects.
* **Postconditions**: The block's records and preview are dynamically refreshed.
* **Involved Screens**: [Report Builder Editor Page (`/reports/builder`)](#screen-g2).
* **Involved Entities**: [Report (Reporte)](Shared-Domain-Glossary#report), [Project (Proyecto)](Shared-Domain-Glossary#project), [Member (Miembro)](Shared-Domain-Glossary#member).
* **Evidence**: [`reports/actions.ts:L249-292`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L249-L292), [`reports/builder/ReportBuilderClient.tsx:L459-478`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/builder/ReportBuilderClient.tsx#L459-L478), [`reports/builder/ReportBuilderClient.tsx:L719-745`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/builder/ReportBuilderClient.tsx#L719-L745).
* **Confidence**: `[Observed]`

---

### 4. Business Rules

#### Rule G1: Active User Security Check
* **Constraint**: All server actions for querying databases, loading metadata, or mutating templates must reject requests immediately unless the user has an active authenticated session and their user account is activated (`active === true`).
* **Evidence**: [`reports/actions.ts:L6-11`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L6-L11), [`reports/actions.ts:L20-21`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L20-L21)
* **Confidence**: `[Observed]`

#### Rule G2: Owner Privilege Enforcer
* **Constraint**: Custom reports are private assets. All database template operations (saving, loading details, deleting) must verify ownership. If the template's `userId` does not match the active session user's ID, the server must throw an explicit unauthorized error: `"Unauthorized. You do not own this report."`
* **Evidence**: [`reports/actions.ts:L441-443`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L441-L443), [`reports/actions.ts:L506-508`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L506-L508), [`reports/actions.ts:L530-532`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L530-L532)
* **Confidence**: `[Observed]`

#### Rule G3: Prevent Title Collision Case-Insensitively
* **Constraint**: A researcher cannot save multiple reports with identical titles (case-insensitive). When creating or editing a report, unless the `ignoreDuplicateCheck` flag is explicitly set to `true`, the server must query the `Report` table and return a duplication flag if a collision is found.
* **Evidence**: [`reports/actions.ts:L414-430`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L414-L430)
* **Confidence**: `[Observed]`

#### Rule G4: Complex Timeframe Overlap Queries
* **Constraint**: When filtering projects, theses, or scholarships by year range, the system must perform active timeline calculations. Start/End years are matched using date boundaries: `startYear` matches records where `endDate` is `null` or is greater than or equal to January 1st of that year; `endYear` matches records where `startDate` is `null` or is less than or equal to December 31st of that year.
* **Evidence**: [`reports/actions.ts:L220-244`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L220-L244)
* **Confidence**: `[Observed]`

#### Rule G5: Plain JSON Layout Persistence
* **Constraint**: The Report Builder saves block configurations in a structured JSON database column named `blocks`. The JSON array contains block objects, preserving: `id`, `type`, `content` (for Markdown), `filters` (containing `memberIds` array, `types` array, `startYear`, `endYear`, `style` layout, and `showSummary` boolean), and `sort` parameters. Compiled records or preview items are excluded from database persistence.
* **Evidence**: [`reports/actions.ts:L446-452`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L446-L452), [`reports/builder/ReportBuilderClient.tsx:L107-113`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/builder/ReportBuilderClient.tsx#L107-L113)
* **Confidence**: `[Observed]`

---

### 5. Data and API Contracts

#### Server Action: `getReportInitData`
* **Contract Endpoint**: Server Action fetching list categories.
* **Input Parameters**: None.
* **Outputs**:
  * Success:
    ```typescript
    {
      members: { id: string; firstName: string; lastName: string; slug: string }[];
      publicationYears: number[];
      publicationTypes: string[];
      scholarshipTypes: string[];
      thesisLevels: string[];
    }
    ```
* **Evidence**: [`reports/actions.ts:L20-102`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L20-L102)
* **Confidence**: `[Observed]`

#### Server Action: `saveReport`
* **Contract Endpoint**: Server Action to persist custom reports.
* **Input Parameters**:
  * `id` (String, Optional): Existing report ID.
  * `title` (String, Required): Name of report.
  * `blocks` (Array of Block objects, Required): JSON layouts.
  * `ignoreDuplicateCheck` (Boolean, Optional).
* **Outputs**:
  * Success: `{ duplicate: false, report: Report }`
  * Collision: `{ duplicate: true, existingId: string, message: string }`
  * Error: Throws Error.
* **Evidence**: [`reports/actions.ts:L401-465`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L401-L465)
* **Confidence**: `[Observed]`

#### Server Action: `deleteReport`
* **Contract Endpoint**: Server Action to delete a report.
* **Input Parameters**: `id` (String, Required).
* **Outputs**: `{ success: true }`
* **Evidence**: [`reports/actions.ts:L516-539`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/reports/actions.ts#L516-L539)
* **Confidence**: `[Observed]`

---

### 6. Negative Findings
* **No PDF Processing Engine**: Although the interface has a "Print to PDF" button, the application **does not implement a server-side PDF renderer** (such as Puppeteer or PDFKit). It relies entirely on the browser's native print engine (`window.print()`).
* **No Public Report Sharing**: Reports are strictly private and bound to the creator's user account. There is **no observed public sharing link** or guest reader access for compiled templates.

---

### 7. Open Questions
* **Dynamic Report Export Formats**: While Markdown and print are available, we should clarify if future reporting expansions will require native Excel (`.xlsx`) or Word (`.docx`) file compilation.

---
---

## 📚 Module H: Administration & System Options Editor

This module covers the administrator portal controls, managing pending user account approvals, customizing standard form lists, modifying global laboratory metadata, and auditing system modifications.

---

### 1. Application Overview (Module H)
To enforce separation of concerns under Domain-Driven Design (DDD), administrative tools are grouped under generic supporting subdomains: Identity & Access Management ([User](Shared-Domain-Glossary#user), [Role](Shared-Domain-Glossary#role)), dropdown configurations ([System Option](Shared-Domain-Glossary#system-option)), visual logs ([Audit Log](Shared-Domain-Glossary#audit-log)), and configurations ([System Setting](Shared-Domain-Glossary#system-setting)). These security and infrastructure concerns are isolated from the Core Domain, explaining why the read-only Copilot runs on member data without referencing users or logs.

Access is restricted; only active users holding [ADMIN](Shared-Domain-Glossary#role) roles can access administrative pages. Under User Management, administrators review pending registrations, activate accounts, adjust role permissions, link accounts to physical [Member](Shared-Domain-Glossary#member) records, and broadcast email notifications. The System Options editor provides tools to modify system-wide lookup lists. It implements safe option deletion through atomic transactions that reassign or clear active database relations. The Configuration panel allows administrators to edit welcome page messages, logos, and security rules, and records updates in the [Audit Log](Shared-Domain-Glossary#audit-log) visual feed.

---

### 2. Screen Inventory

#### Screen H1: User Accounts Panel Page (`/admin/users`)
* **Purpose**: Management dashboard to review registered accounts, activate users, assign authorization tiers, and link users to [Member](Shared-Domain-Glossary#member) records.
* **Observable Interface Widgets**:
  * **Header Area**: Displays title "User Accounts Control Panel" and the `"Send Broadcast Email"` CTA button.
  * **Users Table**: Grid displaying registered users, showing:
    * User Details: Name, email, registration date, and linked physical [Member](Shared-Domain-Glossary#member) profile.
    * Active Status Switch: Toggles user access status.
    * Role Dropdown: Dropdown selector mapping permissions: `USER`, `EDITOR`, `ADMIN`.
    * Member Assignment Dropdown: Select menu listing all unassigned [Member](Shared-Domain-Glossary#member) profiles, with an `"Assign Member"` save control.
    * Action Buttons: `"Delete User"` button (disabled for the active administrator) and `"Email User"` icon button.
  * **Broadcast Email Dialog**: Pop-up window containing form fields:
    * Recipient Type Select: `"Individual (Active User)"` or `"All Active Users"`.
    * Subject and Message: Text inputs for email body.
    * Send Button: Triggers mail actions.
* **Flows & Navigation**:
  * Toggling the active status switch invokes `toggleUserActivationAction` and reloads the table.
  * Changing a value in the role selector invokes `updateUserRoleAction`.
  * Selecting a member and clicking save links the account via `updateUserMemberAction`.
  * Clicking the Delete button triggers a confirmation dialog, calling `deleteUserAction`.

#### Screen H2: Options Lists Editor Dashboard Page (`/admin/lists`)
* **Purpose**: Content customization panel to edit standard options dropdown values.
* **Observable Interface Widgets**:
  * **Options List Selector**: Dropdown to select a target configuration list (`positionAtLab`, `positionAtUnlp`, `positionAtCIC`, `positionAtCONICET`, `thesisLevel`, `scholarshipType`).
  * **Add Option Box**: Textbox to type a new value and `"Create Option"` button.
  * **Configured Options Grid**: Table of current values showing:
    * Option Value Label.
    * Usages Counter: Number of database entities currently referencing this option.
    * Action Button: `"Delete Option"`.
  * **Safe Reassignment Delete Dialog**: (Appears only if deleting an option with usages > 0) Prompts the administrator: `"This option is currently used by X records. Please select a replacement option to reassign these records, or leave empty to set them to N/A."` Contains a replacement dropdown selector and a `"Confirm Deletion"` button.
* **Flows & Navigation**:
  * Typing a value and clicking `"Create Option"` calls `createOption`, validating compound uniqueness.
  * Clicking `"Delete Option"` calls `checkOptionUsage` first. If usage is 0, the system deletes it. If usage is greater than 0, the reassignment dialog appears. The admin selects a replacement value and clicks Confirm, invoking `deleteOptionSafe`.

#### Screen H3: Global System Settings Panel Page (`/admin/config`)
* **Purpose**: Settings form to edit homepage text, logos, and global security rules.
* **Observable Interface Widgets**:
  * **Global Settings Form**: Renders text inputs for:
    * `"Welcome Title"` and `"Welcome Subtitle"`.
    * `"Logo URL"`.
    * `"Lab Name"` and `"Lab URL"`.
  * **Access Policy Switch**: Toggle switch labeled `"Require Administrator Activation for New Users"`.
  * **Form Submissions**: `"Save Configuration"` button.
* **Flows & Navigation**:
  * Clicking `"Save Configuration"` calls `saveSystemSettings`, executing upserts, writing a trace to the [Audit Log](Shared-Domain-Glossary#audit-log), and revalidating home paths (`/`).

#### Screen H4: Administrative Audit Logs Feed Page (`/admin/audit`)
* **Purpose**: Administrative dashboard visualizing transactional audit trails of system changes.
* **Observable Interface Widgets**:
  * **Audit Dashboard Header**: Displays title "System Auditing Logs".
  * **Metric Statistics Cards**: Grids displaying aggregate operation metrics: `"Total Operations"`, `"Creations"`, `"Edits / Updates"`, and `"Deletions"`.
  * **Interactive Filter Card**:
    * Search Textfield: Filters logs by user email, entity slug, or change details.
    * Action Dropdown: Filters logs by CRUD type (`CREATE`, `UPDATE`, `DELETE`).
    * Model Dropdown: Filters logs by entity type (`Member`, `Project`, `Thesis`, `Scholarship`, `Publication`).
    * Pagination Size Dropdown: Limits results (10, 20, 30, 100 per page).
    * Control Buttons: `"Apply Filters"` and `"Clear Filters"`.
  * **Audit Log Table**: Lists historical entries, showing:
    * Date & Time: Precise creation timestamp.
    * User Profile: Action author's email and user ID.
    * Action Badge: High-contrast action badges (Green for CREATE, Blue for UPDATE, Red for DELETE).
    * Model Chip: Chip indicating the affected entity type.
    * Change Details: Text description of modified fields.
  * **Pagination Controls**: Table footer navigation controls.
* **Flows & Navigation**:
  * Modifying filter parameters and clicking `"Apply Filters"` appends query strings to the URL (`/admin/audit?search=x&action=y&entityType=z`), refreshing the log feed.

---

### 3. Requirements-Analysis Scenarios

#### Scenario H1: Activate Pending User
* **Actor**: [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Authorize a newly registered researcher's user account to grant portal access.
* **Preconditions**:
  * The administrator is logged in and is on Screen H1.
  * A user account exists with `active === false`.
* **Trigger**: The administrator toggles the active switch for the pending user.
* **Main Flow**:
  1. The administrator toggles the active status switch next to the user's email.
  2. The interface submits the change, invoking the `toggleUserActivationAction` Server Action.
  3. The server validates the administrator's credentials.
  4. The server updates the user's `active` field in the database to `true`.
  5. The server revalidates the `/admin/users` path.
  6. The client re-renders the user panel, showing the account status as active.
* **Postconditions**: The user account is activated, enabling immediate portal sign-in.
* **Involved Screens**: [User Accounts Panel Page (`/admin/users`)](#screen-h1).
* **Involved Entities**: [User (Usuario)](Shared-Domain-Glossary#user), [Role (Rol)](Shared-Domain-Glossary#role).
* **Evidence**: [`admin/users/actions.ts:L16-35`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/users/actions.ts#L16-L35), [`admin/users/UserControls.tsx:L82`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/users/UserControls.tsx#L82).
* **Confidence**: `[Observed]`

#### Scenario H2: Edit System Options with Safe Delete
* **Actor**: [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Remove an option list value and reassign all associated records to prevent orphan references.
* **Preconditions**:
  * The administrator is on Screen H2.
  * The option value `"PhD"` exists in list `"thesisLevel"` and is referenced by 3 theses.
* **Trigger**: The administrator clicks `"Delete Option"` next to `"PhD"`.
* **Main Flow**:
  1. The administrator clicks the delete button.
  2. The system calls `checkOptionUsage("thesisLevel", "PhD")` and determines that 3 thesis records reference this value.
  3. The system displays the Safe Reassignment Delete Dialog.
  4. The administrator selects `"Grade"` as the replacement option from the dropdown menu.
  5. The administrator clicks `"Confirm Deletion"`.
  6. The system invokes the `deleteOptionSafe` Server Action passing the option ID and replacement value `"Grade"`.
  7. The server opens an atomic transaction (`$transaction`):
     * Updates all theses where `level` equals `"PhD"`, setting the level to `"Grade"`.
     * Deletes the `"PhD"` option from the `SystemOption` table.
  8. The transaction commits successfully.
  9. The server revalidates the path `/admin/lists`.
  10. Screen H2 re-renders, displaying the updated options list.
* **Alternative Flows**:
  * **Clearing References to Null**:
    * If the administrator selects no replacement option and clicks confirm, the transaction updates the associated theses, setting `level` to `null`, then deletes the option record.
* **Postconditions**: The option is deleted from the configuration lookup table, and all referencing entities are updated.
* **Involved Screens**: [Options Lists Editor Dashboard Page (`/admin/lists`)](#screen-h2).
* **Involved Entities**: [System Option (Opción del Sistema)](Shared-Domain-Glossary#system-option), [Thesis (Tesis)](Shared-Domain-Glossary#thesis).
* **Evidence**: [`admin/lists/actions.ts:L49-82`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/lists/actions.ts#L49-L82), [`admin/lists/actions.ts:L84-157`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/lists/actions.ts#L84-L157), [`admin/lists/ListDashboardClient.tsx:L120-185`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/lists/ListDashboardClient.tsx#L120-L185).
* **Confidence**: `[Observed]`

#### Scenario H3: View Audit Log Entries
* **Actor**: [ADMIN](Shared-Domain-Glossary#role)
* **Goal**: Review the log entries of recent modifications to locate a deletion.
* **Preconditions**:
  * The administrator is logged in and is on Screen H4.
* **Trigger**: The administrator filters the logs by action `"DELETE"`.
* **Main Flow**:
  1. The administrator selects `"DELETE"` in the Operation Action dropdown.
  2. The administrator clicks `"Apply Filters"`.
  3. The system appends search query parameters to the URL and redirects to `/admin/audit?action=DELETE`.
  4. The page queries the database `AuditLog` table using `{ where: { action: "DELETE" } }`.
  5. The system returns the matching logs sorted by newest.
  6. The system recalculates statistics metrics cards.
  7. Screen H4 re-renders the table, displaying only deletion entries.
* **Postconditions**: Paginated deletion logs are displayed.
* **Involved Screens**: [Administrative Audit Logs Feed Page (`/admin/audit`)](#screen-h4).
* **Involved Entities**: [Audit Log (Log de Auditoría)](Shared-Domain-Glossary#audit-log).
* **Evidence**: [`admin/audit/page.tsx:L41-92`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/audit/page.tsx#L41-L92), [`admin/audit/page.tsx:L360-432`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/audit/page.tsx#L360-L432).
* **Confidence**: `[Observed]`

---

### 4. Business Rules

#### Rule H1: Administrator Authorization Validation
* **Constraint**: Access to routes starting with `/admin/*` and the execution of administrative Server Actions must be blocked immediately unless the user has an active authenticated session (`active === true`) and their role is explicitly set to `ADMIN`.
* **Evidence**: [`admin/users/actions.ts:L9-14`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/users/actions.ts#L9-L14), [`admin/lists/actions.ts:L8-13`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/lists/actions.ts#L8-L13), [`admin/audit/page.tsx:L41-45`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/audit/page.tsx#L41-L45)
* **Confidence**: `[Observed]`

#### Rule H2: Self-Deletion Blocking Rule
* **Constraint**: An administrator cannot delete their own active user account. The `deleteUserAction` Server Action must check if the target `userId` matches the active session user ID and throw an error: `"Cannot delete your own admin account."`
* **Evidence**: [`admin/users/actions.ts:L62-64`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/users/actions.ts#L62-L64)
* **Confidence**: `[Observed]`

#### Rule H3: Unique Member Mapping
* **Constraint**: A Core Domain [Member](Shared-Domain-Glossary#member) profile can be linked to at most one IAM [User](Shared-Domain-Glossary#user) account. If an administrator attempts to link a member profile that is already assigned to another user, the server must reject the mutation and throw an error: `"This member is already assigned to user: <email>"`
* **Evidence**: [`admin/users/actions.ts:L82-91`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/users/actions.ts#L82-L91)
* **Confidence**: `[Observed]`

#### Rule H4: Compound Option Uniqueness
* **Constraint**: Options in lookup lists must be unique. The `SystemOption` model must enforce compound uniqueness on `[listName, value]`, preventing duplicate entries (e.g., adding "PhD" twice to the "thesisLevel" list).
* **Evidence**: [`admin/lists/actions.ts:L41-44`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/lists/actions.ts#L41-L44), [`prisma/schema.prisma:L238`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/prisma/schema.prisma#L238)
* **Confidence**: `[Observed]`

#### Rule H5: Safe Cascade Reassignment Transaction
* **Constraint**: Deleting a `SystemOption` referenced by other database records must not violate database integrity. The reassignment of affected records to a replacement value (or setting them to `null`) and the deletion of the option must execute within an atomic transaction.
* **Evidence**: [`admin/lists/actions.ts:L100-150`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/lists/actions.ts#L100-L150)
* **Confidence**: `[Observed]`

#### Rule H6: Mandatory Audit Log Capture
* **Constraint**: Any modification of system settings or core domain records must create a log entry in the `AuditLog` table, capturing the timestamp, action type, user email, user ID, and a detailed description of the changes.
* **Evidence**: [`admin/config/actions.ts:L60-70`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/config/actions.ts#L60-L70)
* **Confidence**: `[Observed]`

---

### 5. Data and API Contracts

#### Server Action: `toggleUserActivationAction`
* **Contract Endpoint**: Server Action to toggle user activation.
* **Input Parameters**: `formData` containing `userId` (String).
* **Outputs**: None (revalidates `/admin/users`).
* **Evidence**: [`admin/users/actions.ts:L16-35`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/users/actions.ts#L16-L35)
* **Confidence**: `[Observed]`

#### Server Action: `deleteOptionSafe`
* **Contract Endpoint**: Server Action to transactionally delete a lookup option.
* **Input Parameters**: `id` (String, Required), `replacementValue` (String, Optional).
* **Outputs**: `{ success: true }` or `{ success: false, error: string }`
* **Evidence**: [`admin/lists/actions.ts:L85-157`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/lists/actions.ts#L85-L157)
* **Confidence**: `[Observed]`

#### Server Action: `saveSystemSettings`
* **Contract Endpoint**: Server Action to save global portal configurations.
* **Input Parameters**: `formData` containing welcome strings, logo URLs, and activation switches.
* **Outputs**: None.
* **Evidence**: [`admin/config/actions.ts:L7-76`](file:///Volumes/X-Wing/casco/Development/memorias-migration-antigrativy/memorias-web/src/app/admin/config/actions.ts#L7-L76)
* **Confidence**: `[Observed]`

---

### 6. Negative Findings
* **No Administrative Audit Log Deletion**: There are **no observed Server Actions or UI controls** allowing administrators to delete or clear audit log entries. The auditing system functions as an append-only ledger.
* **No Direct SMTP Configurator**: The configurations panel does not allow administrators to configure SMTP credentials or email endpoints dynamically. These configurations are managed through server-side environment variables.

---

### 7. Open Questions
* **Automated Audit Archive**: We should clarify if future expansions will require automated data archiving or purging of audit logs after a set period to prevent database size inflation.

---
---

## 📚 Module I: Follow-Up & Meetings System

This module covers tracking preliminary plans, draft papers, and proposals under evaluation, as well as facilitating the periodic group progress-tracking meetings.

---

### 1. Application Overview (Module I)
To support progress-tracking meetings without corrupting core data validations (e.g. publication BibTeX requirements), the system introduces [Follow-Up Items (Item de Seguimiento)](Shared-Domain-Glossary#followupitem) and their associated transition [Follow-Up History (Historial de Seguimiento)](Shared-Domain-Glossary#followuphistory) entries.

Researchers can log preliminary ideas or submissions, assign themselves or others as `responsibleMembers`, transition statuses through defined lifecycle steps, and document notes from meetings. Once a plan matures (e.g., an article is officially published or a project starts), the item is materialized into a core domain record, maintaining a permanent link back to its tracking history.

---

### 2. Screen Inventory

#### Screen I1: Personal Follow-Up Dashboard (`/reports/follow-up`)
* **Purpose**: Personal work area where researchers view and update the status and meeting notes of items for which they are responsible.
* **Observable Interface Widgets**:
  * **Header**: Title "My Follow-Up Items" with a `"Create Plan"` CTA button.
  * **Active Items List**: Renders card or table lists of non-archived items where the logged-in member is in `responsibleMembers`. Each row/card displays:
    * Title & Category badge (`PUBLICATION`, `PROJECT`, `THESIS`, `SCHOLARSHIP`).
    * Current Status dropdown (options: `PLANNING`, `UNDER_EVALUATION`, `ACCEPTED`, `REJECTED`, `IN_PROGRESS`, `COMPLETED`).
    * Description / Idea snippet.
    * Textarea for new update comments ("Add Meeting Note").
    * Save/Update button.
  * **Create Plan Dialog**: Form with fields:
    * Title (Required) and Description (Optional).
    * Category select dropdown.
    * Responsibles selector (multi-select mapping active members, defaulting to the current user's linked member).

#### Screen I2: Meeting Dashboard Page (`/reports/meet`)
* **Purpose**: Collaborative dashboard designed to be projected or viewed during periodic follow-up meetings, highlighting recent progress updates.
* **Observable Interface Widgets**:
  * **Header Area**: Title "Follow-Up Meeting Dashboard" with date range picker (defaults to last 7 days) and a `"Generate Minutes"` CTA.
  * **Recent Changes Panel**: Highlights items updated within the selected range, showing:
    * Item title, category, and status transition (e.g. `PLANNING` -> `UNDER_EVALUATION`).
    * The author and content of the latest updates / comments from the history log.
  * **Collaborative Board**: List of all active follow-up items grouped by Category or Status, allowing any user to edit statuses, add comments in real-time, or toggle archiving.
  * **Generate Minutes Dialog**: Preview of all changes from the meeting period with a copy-to-clipboard or export layout.

#### Screen I3: Global Follow-Up Management Page (`/reports/follow-up/all`)
* **Purpose**: Console allowing researchers and administrators to view, filter, and edit all items, including archived items and those assigned to other members.
* **Observable Interface Widgets**:
  * **Search & Filters Card**: Text search, category dropdown, status dropdown, and a `"Show Archived"` toggle.
  * **Global Items Grid**: Displays all matched items with edit controls and an `"Archive/Unarchive"` toggle.

---

### 3. Requirements-Analysis Scenarios

#### Scenario I1: Update Personal Follow-Up Items
* **Actor**: [USER](Shared-Domain-Glossary#role) (Authenticated researcher)
* **Goal**: Update status and log comments for assigned tasks prior to the periodic meeting.
* **Preconditions**:
  * The user is logged in, has a linked physical Member profile, and is on Screen I1.
* **Trigger**: The researcher modifies an item's status and clicks `"Save Update"`.
* **Main Flow**:
  1. The researcher selects a new status (e.g. `UNDER_EVALUATION`) and types a note (e.g. "Draft submitted to IEEE Access").
  2. The researcher clicks `"Save Update"`.
  3. The client calls the `updateFollowUpItemStatus` Server Action.
  4. The server validates that the active session user exists.
  5. The server updates the `status` of the `FollowUpItem` in the database.
  6. The server inserts a new `FollowUpHistory` record containing the previous status, the new status, the note content, the timestamp, and the ID of the [User](Shared-Domain-Glossary#user) currently logged in; the creation form has no "On behalf of" selector.
  7. The server revalidates `/reports/follow-up`.
* **Postconditions**: The status change and comments are persisted and visible on the meeting dashboard.

#### Scenario I2: Review Recent Meeting Changes
* **Actor**: Meeting Moderator / Participant
* **Goal**: Project or view the changes that occurred during the week to lead the meeting discussion.
* **Preconditions**:
  * The user is on Screen I2.
* **Trigger**: Screen I2 renders or the user selects a custom date range.
* **Main Flow**:
  1. The user navigates to `/reports/meet`.
  2. The page queries the `FollowUpHistory` table for records created in the last 7 days.
  3. The page fetches associated `FollowUpItem` details.
  4. The dashboard displays the items, showing high-contrast transition badges and notes written by the researchers before the meeting.
  5. The team reviews each item sequentially.
* **Postconditions**: The team reviews all active updates in a structured manner.

#### Scenario I3: Archive Follow-Up Item
* **Actor**: [USER](Shared-Domain-Glossary#role)
* **Goal**: Archive a completed or discarded item so it no longer clutters the active dashboards.
* **Preconditions**:
  * The user is on Screen I1 or Screen I3.
* **Trigger**: The user clicks the `"Archive"` toggle on an item.
* **Main Flow**:
  1. The user clicks `"Archive"` on the target item.
  2. The client invokes the `archiveFollowUpItem` Server Action.
  3. The server sets the `archived` attribute of the `FollowUpItem` to `true`.
  4. The path is revalidated, and the item disappears from active listings.
* **Postconditions**: The item is archived and only visible in global searches with the "Show Archived" filter enabled.

#### Scenario I4: Materialize Follow-Up Item
* **Actor**: [USER](Shared-Domain-Glossary#role)
* **Goal**: Connect a completed plan with its materialized core domain representation (e.g., creating a formal publication).
* **Preconditions**:
  * A `FollowUpItem` of category `PUBLICATION` exists in status `ACCEPTED`.
* **Trigger**: The researcher clicks `"Materialize into Publication"` on Screen I1.
* **Main Flow**:
  1. The system opens the Publication Form (Screen B3), pre-filling the title from the follow-up item.
  2. The researcher completes the mandatory BibTeX data, ranking, and authors, and clicks Save.
  3. The server creates the `Publication` record.
  4. The server updates the `Publication` record's `followUpItemId` field to point to the source `FollowUpItem`.
  5. The server sets the status of the `FollowUpItem` to `COMPLETED`.
* **Postconditions**: The publication is created in the core domain, linked to the follow-up tracker.

---

### 4. Business Rules

#### Rule I1: Collaborative Visibility
* **Constraint**: Any authenticated, active user can view and edit any follow-up item or history log, enabling collaborative edits during meetings. However, personal dashboard views default to items where the user is an assigned responsible member.

#### Rule I2: Status-Transition History Log
* **Constraint**: The system must never change a `FollowUpItem` status without writing a corresponding `FollowUpHistory` record. This tracking must occur transactionally.

#### Rule I4: Reporting on behalf of another person
* **Confidence**: `[Observed]`.
* **Constraint**: `loggedById` on [Follow-Up History](Shared-Domain-Glossary#followuphistory) identifies the [User](Shared-Domain-Glossary#user) represented by the update and responsible for presenting it, rather than necessarily identifying its writer. Any active [User](Shared-Domain-Glossary#user) can change it through "On behalf of" only when editing an existing update on a [Follow-Up Item](Shared-Domain-Glossary#followupitem).
* **Validation and defaults**: New assignments must reference an active [User](Shared-Domain-Glossary#user). Creation always assigns the current account automatically, without a selector. Editing without a new selection preserves the previous assignment, including inactive or empty historical assignments.
* **Display and meeting behavior**: Attribution reads "On behalf of {name/email} on {meetingDate}" in history and latest updates. Meeting grouping uses the selected account's email; the type view also identifies the represented person. Changing the assignment does not change `meetingDate`, ownership, or editing permissions.
* **Historical behavior**: Existing records retain their assigned value under the new meaning. A separate identity for the original writer is not stored; no database migration is required.
* **Evidence**: `src/app/reports/follow-up/actions.ts`, `ReporterSelect.tsx`, `FollowUpClient.tsx`, `src/app/reports/meet/MeetClient.tsx` and their automated tests.

#### Rule I3: Single Materialization Enjoinment
* **Constraint**: A `FollowUpItem` can materialize into at most one concrete core domain entity. The relation `followUpItemId` in `Publication`, `Project`, `Thesis`, and `Scholarship` is uniquely constrained (`@unique`).

---

### 5. Data and API Contracts

#### Server Action: `createFollowUpItem`
* **Input Parameters**: `title` (String), `description` (String, Optional), `category` (Enum), `ownerIds` (Array of Strings). The initial [Follow-Up History](Shared-Domain-Glossary#followuphistory) is assigned to the logged-in [User](Shared-Domain-Glossary#user).
* **Outputs**: `{ success: true, itemId: String }` or `{ success: false, error: string }`.

#### Server Action: `updateFollowUpItemStatus`
* **Input Parameters**: `itemId` (String), `status` (Enum), `notes` (String, Optional). New [Follow-Up History](Shared-Domain-Glossary#followuphistory) is always assigned to the logged-in [User](Shared-Domain-Glossary#user).
* **Outputs**: `{ success: true }` or `{ success: false, error: string }`.

#### Server Action: `archiveFollowUpItem`
* **Input Parameters**: `itemId` (String), `archived` (Boolean).
* **Outputs**: `{ success: true }` or `{ success: false, error: string }`.







#### Server Action: `updateFollowUpHistory`
* **Confidence**: `[Observed]`.
* **Input Parameters**: `historyId` (String), `notes` (String), `loggedById` (String, Optional). Omission preserves the represented [User](Shared-Domain-Glossary#user) of the [Follow-Up History](Shared-Domain-Glossary#followuphistory). Explicit assignment requires an active account.
* **Outputs**: `{ success: true, history }`; invalid assignments or inactive sessions throw an error.

#### Server Action: `getFollowUpReporters`
* **Confidence**: `[Observed]`.
* **Authorization**: Active authenticated [User](Shared-Domain-Glossary#user).
* **Outputs**: `{ users: [{ id, name, email }], currentUserId }`, containing only active accounts, ordered by name and email.
