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
