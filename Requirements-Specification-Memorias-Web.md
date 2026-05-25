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
