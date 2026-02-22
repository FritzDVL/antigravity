# Forum Detailed Mapping: UI, Primitives & Data Layer

This document provides a component-by-component mapping of the **Society Protocol Forum** to the **Lens V3 Protocol** and the **Supabase Shadow Index**.

---

## 1. Landing Page (The Hub)

**UI Reference**: `landing.html` (Main Sections Grid)

| UI Section                     | Lens V3 Primitive          | Data Source (Reading)          | Action (Writing)            |
| :----------------------------- | :------------------------- | :----------------------------- | :-------------------------- |
| **Header (Wordmark)**          | Project Identity           | Static / Supabase Config       | N/A                         |
| **Search Bar**                 | Global Index               | Supabase Full-Text Search      | N/A                         |
| **Category Card (Tier 1)**     | Virtual Grouping           | `sub_categories` table         | `createFeed()` for new ones |
| **Technical Section (Tier 2)** | **Lens Group** (Gated)     | Supabase `threads` (Encrypted) | `postArticle(vaultGroupId)` |
| **Local Embassies (Tier 3)**   | **Lens Group** (Sovereign) | Supabase `embassies` table     | `createGroup(EmbassyName)`  |

---

## 2. Tier 1: Public Commons (One Group, Many Feeds)

_Example: "General Discussion" / "Functions (Value System)"_

- **Logic**: All public topics live in one **Lens Group** for unified governance, but are separated into **Feeds** for the forum experience.
- **Mapping**:
  - **Sub-Category Card** $\rightarrow$ Triggers a route to a **Feed View**.
  - **Topic List** $\rightarrow$ Fetched from Supabase where `feed_id` matches the clicked section.
- **Shadow Indexing Strategy**:
  - The indexer listens to the **Commons Group**.
  - When a new article is posted, the indexer checks which **Feed** it belongs to.
  - It maps the `lens_publication_id` to the `lens_feed_id` in the `threads` table.

---

## 3. Tier 2: Technical Vault (Isolated & Gated)

_Example: "State Machine" / "Consensus"_

- **Logic**: Physically separate group. No public discovery in the main stream.
- **Mapping**:
  - **Technical Section Card** $\rightarrow$ Triggers a `Lens-Group` view.
  - **Join Request** $\rightarrow$ Triggers `TokenGatedJoinPolicy` check (Researcher NFT).
- **Shadow Indexing Strategy**:
  - Indexer caches metadata ONLY. `content` remains encrypted.
  - UI shows a "Locked" state if the user's wallet doesn't have the decryption session from Lit Protocol.

---

## 4. Tier 3: Local Embassies (Regional Autonomy)

_Example: "Español" / "العربية"_

- **Logic**: Each language has its own **Group ID**.
- **Mapping**:
  - **Embassy Link** $\rightarrow$ Switches the application's active `groupId` context.
  - **Home View** $\rightarrow$ Shows only topics from that specific Embassy Group.
- **Shadow Indexing Strategy**:
  - Unique indexer logic per Embassy Group to maintain high performance in regional searches.

---

## 5. Detailed Implementation Steps

### Phase 1: Smart Primitive Deployment

1. **Commons Deployment**: Deploy `SOCIETY_COMMONS_GROUP`.
2. **Infrastructure Initialization**: Create the initial 15-20 **Lens Feeds** (one for each sub-category in Tier 1).
3. **Vault Deployment**: Deploy `SOCIETY_VAULT_GROUP` with the Researcher Token gating rule.

### Phase 2: Supabase / Shadow Indexing Bridge

1. **Schema Setup**: Refactor the current Supabase `communities` table to `sub_categories`.
2. **Feed Mapping**: Manually map the static list of Lens Feeds to the `sub_categories` table.
3. **Indexer Config**: Point the `PostCreated` listener to all three tiers (Commons Group, Vault Group, and Embassy Groups).

### Phase 3: Route & Component Connection

1. **Category Route**: Implement `app/categories/[feedId]/page.tsx` which queries the Supabase `threads` table filtered by `feedId`.
2. **Post Action**: Update `create-thread.ts` to accept a `feedId` parameter so the post is sent to the correct segmented stream.
3. **Profile Connection**: Link Lens Account display to the forum UI so users see their on-chain identities.

---

## 6. Data Integrity Rule

> **Rule**: If a publication exists on Lens but not in Supabase, the UI must fallback to fetching directly from **Lens API** to ensure 100% data availability ("Source of Truth").

# Society Protocol Forum: Knowledge Base & Theory

This document consolidates the learning, theory, and "plumbing" knowledge acquired during the discovery phase of the project.

---

## 1. Web3 "Plumbing" & Account Systems

### EOA vs. Smart Contract Accounts

- **EOA (Externally Owned Account)**: A public address (like `0x123...`) controlled by a **Private Key**. If you lose the key, you lose the account.
- **Smart Contract Account (Lens Account)**: An account controlled by _code_. An EOA "manages" the Lens Account.
- **Signature vs. Transaction**:
  - **Signature**: Provable consent. "I agree to this post." (Costs 0 gas).
  - **Transaction**: State change on the blockchain. "Publish this post." (Costs gas).
  - _Lens V3 uses "Signatures" for almost everything, then "Sponsors" the transaction for the user._

### Private Keys & Security

- **The Phrase (Seed/Mnemonic)**: Generates the Private Key.
- **The Private Key**: Used to create a **Signature**.
- **The Signature**: Verified by the Network to prove you are the owner.

---

## 2. Lens V3 & ZKsync Technology

**Lens V3** is a **Blockchain Network** (specifically a ZK-Rollup/L2 on Ethereum using ZKsync technology).

- **Speed & Cost**: Transactions are near-instant and cost fractions of a cent, allowing for "Social" frequency.
- **Account Independence**: A "Lens Account" can have multiple "owners" and can hold its own tokens (like your ERC-1155).

---

## 3. Encryption & Gating (The "Padlock" Tech)

To achieve a "Sovereign" private section, we use two layers:

1. **Locking (On-Chain)**: A `TokenGatedRule` on the Lens Group rejects any "Join" transaction from an account that doesn't hold the required Token.
2. **Encryption (Client-Side)**:
   - Content is encrypted before being uploaded to IPFS.
   - The decryption key is tied to the **Research Token**.
   - Only token holders can decrypt and read the full topics.

---

## 4. Nomenclature & Refactoring Standards

| Layer      | Frontend (UI)  | Business Logic | Blockchain (Lens)  |
| :--------- | :------------- | :------------- | :----------------- |
| **Root**   | Category       | `Category`     | `Group`            |
| **Branch** | Sub-Category   | `SubCategory`  | `Feed`             |
| **Leaf**   | Topic / Thread | `Topic`        | `Post` (Article)   |
| **Stem**   | Reply          | `Comment`      | `Post` (CommentOn) |

### Naming Conventions

- **Primitive Suffix**: `category-group-service.ts`
- **Verb-Object-As-Primitive**: `createCategoryAsGroup()`
- **Rule**: Never expose "Group" or "Feed" to the UI.

---

## 5. Deployment & CI/CD

- **CI (Continuous Integration)**: Automated checks (linting, tests) whenever code is pushed to a branch.
- **CD (Continuous Deployment)**: Automated shipping of merged code to Vercel/Production.
- **Git Strategy**: Use **Feature Branches** (e.g., `feature/research-gate`) to keep the `main` branch stable.

# IMPLEMENTATION ROADMAP: New Society Protocol Forum (Clean Slate)

This roadmap outlines the step-by-step process for building the new forum from scratch, using the old project (`codebase.md`) as structural inspiration while implementing the new **3-Tier Feed Model**.

---

## Phase 1: Foundation & Smart Primitives

_Objective: Establish the "Source of Truth" on ZKsync/Lens._

1.  **Group Deployment**:
    - Deploy **`SOCIETY_COMMONS_GROUP`** (Open Join).
    - Deploy **`SOCIETY_VAULT_GROUP`** (Gated Join).
2.  **Feed Initialization**:
    - Programmatically create **Lens Feeds** for every sub-category listed in `landing.html`.
3.  **Account Management**:
    - Implement Lens V3 authentication (Session-based).

---

## Phase 2: Performance Layer (Supabase Shadow Index)

_Objective: Build a disposable cache that mirrors Lens state for fast UI rendering._

1.  **Schema Definition**:
    - `groups`: Stores IDs and types (Commons, Vault, Embassy).
    - `feeds`: Stores Sub-category names and their Lens Feed IDs.
    - `publications`: (Articles & Comments) with metadata fields for quoting, feed_id, and authorship.
2.  **Shadow Indexer (Edge Functions)**:
    - Listen for `PostCreated` events on Lens.
    - Map them to the correct `feed_id` via metadata attributes.
    - Handle "Quotes" by storing references to parent `publication_ids`.

---

## Phase 3: Core UI Framework (Next.js)

_Objective: Implement the "Traditional" look with modern React components._

1.  **Landing Page Implementation**:
    - Convert `landing.html` into a Next.js `page.tsx`.
    - Map Category Cards to dynamic routes: `/categories/[feedId]`.
2.  **Feed View (The List)**:
    - Create a clean table/list view showing: `Title | Author | Date | Reply Count`.
    - Datasource: Supabase `feeds` + `publications` (filtered by feedId).
3.  **Publication View (The Discussion)**:
    - UI based on `ExamplePublication.md`.
    - **Logic**: Fetch the main Article and then fetch all Publications (Comments) where `comment_on == main_publication_id`.
    - Implement **Quoting**: Use Markdown-style quoting in the metadata to reference previous posts.

---

## Phase 4: Tier 2 & 3 Features

_Objective: Encryption and Regional Sovereignty._

1.  **Vault Service (Lit Protocol)**:
    - Implement decryption logic for publications in the Technical Group.
    - UI: Show "Locked" overlay for non-token-holders.
2.  **Embassy Routing**:
    - Implement the language switch logic that changes the `activeGroupId`.

---

## Phase 5: Thread Composer (The Discourse Experience)

_Objective: Enable rich engagement._

1.  **Rich Text Editor**: Integrated Markdown support with on-chain image uploading (IPFS/Arweave).
2.  **Reply Mechanics**:
    - Support for "Reply to Publication" vs. "Reply to specific paragraph" (Quoting).
    - All replies are flat Publications linked to the root thread.

---

## Technical Debt Prevention (Lessons from Old Project)

- **Flat Replies**: Unlike the old project which might have used deep nesting, we will follow the `ExamplePublication.md` model: A chronological list with explicit "In reply to" badges/quotes.
- **Stateless UI**: The landing page should be almost 100% data-driven from the Supabase `feeds` table, making it easy to add/remove categories without code changes.

This is a great moment to step back and document the "Engineering Guardrails" we've identified. Building Web3 applications in the Next.js ecosystem is notoriously brittle because you are mixing modern web standards with blockchain libraries that often rely on older Node.js patterns.

Based on the research from the successful reference project (the archive) and our recent migration, here is the official Learning Lens "Flawless Integration" Checklist:

1. The "Version Stability" Guardrail
   Learning: Never use the absolute latest version of React/Next.js for Web3.

The Problem: React 19 and Next.js 15 introduced breaking changes to how it handles Promises and params, and how it bundles modules. Most Web3 libraries (Wagmi, ConnectKit) are not yet fully optimized for these versions.
The Pattern: Stick to React 18 and Next 14.2.x. This is the current "Goldilocks" zone where all WalletConnect and Lens SDKs are thoroughly tested. 2. The "Browser-Only" Build Fixes
Learning: You must explicitly tell Next.js how to handle Node.js-based blockchain libraries.

Webpack Polyfills: Blockchain libraries often try to use Node.js modules like fs (Filesystem),

net
, or tls that don't exist in the browser.
The Fix: You must configure

next.config.mjs
with webpack.resolve.fallback = { fs: false, net: false, tls: false }.
Ignore Loader: The WalletConnect HeartbeatWorker.js often crashes the build server. Using ignore-loader for this specific file is a "secret" requirement discovered in the previous project to prevent random build failures. 3. Identity Federation (The Wallet-to-Profile Handshake)
Learning: A wallet address is NOT a user identity; it is just a key.

The Shift: In the previous project, they didn't just store walletAddress. They implemented an AuthStore that handles three distinct states:
Wallet Connected (Wagmi/ConnectKit level).
Lens Profile Selected (Which account are you using?).
Lens Session Active (Do you have the JWT token to actually perform on-chain actions?).
Optimization: Storing the AuthenticatedUser session in a persistent store (Zustand + Persist) ensures users don't have to re-login every time they refresh the page. 4. The "Headless Provider" Pattern
Learning: Provider nesting order is critical for shared state.

The Order: Wagmi (Transport) → QueryClient (Data Cache) → Lens (Protocol) → ConnectKit (UI).
Success Secret: Use a ConnectMonitor component inside the provider. Instead of making every page check if the wallet is connected, the ConnectMonitor sits quietly at the root, listens to Wagmi's useAccount hook, and automatically updates your Global Auth Store. This prevents "prop-drilling" and keeps components clean. 5. Environment Synchronization (Mainnet vs Testnet)
Learning: Hard-coding RPC URLs or Chain IDs leads to bugs.

The Fix: Create a dedicated

lib/env.ts
utility. This allows the entire app—from the Lens Client to the Wagmi config—to toggle between Lens Mainnet (Polygon/ZKsync) and Lens Testnet based on a single environment variable (NEXT_PUBLIC_LENSFORUM_ENV).
Consistency: This ensures you never accidentally try to fetch a Mainnet profile while your wallet is on Testnet. 6. Transpilation for Speed and Compatibility
Learning: Next.js can be aggressive with minification, which sometimes breaks Web3 dependencies.

The Fix: Adding transpilePackages: ["@walletconnect", "connectkit"] to

next.config.mjs
ensures that these critical libraries are processed correctly by the Next.js compiler, preventing "Unexpected token" errors at runtime.
Summary of what we've optimized so far:
Downgraded to the "Goldilocks" React/Next versions.
Fixed build-time crashes with the Webpack fallback and ignore-loader.
Unified the Chain definitions via @lens-chain/sdk.
Modernized to Lens V3 (Canary) to match the latest protocol capabilities.

This is a deep architectural question. After auditing the

codebase.md
(the reference project) against your new project, I’ve identified exactly where we diverge, why we are doing it, and where the "old" project actually has some superior "nuggets" we should definitely steal.

1. Significant Divergences (How the Apps differ)
   Area Old Project (

codebase.md
) Your New Project Rationale
Philosophy Community-Centric (Discourse-like) Tiered/Federated (Protocol-like) Your project is designed to be a "Source of Truth" for a specific hierarchy (Commons, Vault, Embassy).
Data Flow Reactive & Hook-heavy Service-Oriented (Syncing) The old project relied heavily on client-side state. We are leaning towards "Shadow Indexing" in Supabase to make the UI feel instant.
Object Handling raw SDK objects (mostly) Explicit Interfaces You are using strict Topic and

Feed
interfaces. This is better because it insulates your UI from the Lens SDK changes. 2. The "Nuggets" (NICE things the old project did better)
There are three specific strategies in the old project that I would call "Better Engineering" than our current draft. We should integrate these as we build:

A. The "Insulation" Pattern (Domain Adapters)
In the old project, they never passed a raw Post object from Lens directly to a Page. They used Adapters (lib/adapters/thread-adapter.ts).

Why it's better: If Lens Protocol V4 comes out tomorrow and changes the post.metadata.content path to post.data.text, you only change one file (the adapter) instead of 50 UI components.
The Nugget: We should create lib/adapters/forum-adapter.ts to map Lens Publications to your Topic and Reply interfaces.
B. The "Metadata Prefix" Strategy
Lens is a general-purpose protocol. The old project solved the "How do I know this post belongs to MY forum?" problem by adding a hidden prefix to the article content: LensForum Thread: [URL].

Why it's better: It makes your content "discoverable." If someone sees your post on another Lens app (like Hey or Orb), the prefix acts as a back-link to your specific forum thread.
The Nugget: We should implement a formatTopicContent() helper that adds LearningLens: [Tier] metadata to your publications.
C. Exhaustive Server-Side Actions
The old project used Next.js Server Actions for almost everything (even data fetching).

Why it's better: It hides your API keys and the complexity of the Lens Client from the user's browser. It also makes the initial page load feel much faster.
The Nugget: We should move our ForumService logic into "use server" files. 3. Are we doing "Good"?
Yes, we are on the right track because we’ve already adopted the most important lesson from the old project: The 3-Step Handshake (Wallet → Profile → Session).

However, we can improve by moving from our current "Monolithic Service" (one big file) to the Service/Adapter/Domain structure seen in the old project. It’s more work upfront, but it makes the app "flawless" to maintain.

My Recommendation (Refined Strategy):
Keep your 3-Tier Architecture (it's unique and better for your use case).
Adopt their "Adapter" pattern immediately. Let's stop passing any or raw objects and create a mapping layer.
Use their "ConnectMonitor" pattern (which we are about to build) to handle the tricky auto-login logic.

Phase 2: "The Handshake" (Step-by-Step)
Here is exactly how we are going to build the flawless authentication flow. We will do this one step at a time, verifying each piece works before moving to the next.

Step 1: The ConnectMonitor (The Silent Watcher)
What it does: This is a headless component (returns null in the UI) that sits inside

Web3Provider
. It listens to the user's wallet via Wagmi (useAccount()).
Why we need it: If a user disconnects via MetaMask, or changes their wallet, the app needs to instantly know. The Monitor detects this and updates our AuthStore automatically.
Actionable: We will create

components/providers/connect-provider.tsx
.
Step 2: The Login Hooks (useLogin & useLogout)
What they do: These hooks wrap the complex Lens SDK logic. They will handle the fetchAccount, sign the Ethereum message using signMessageWith (the V3 "nugget" we discovered), and save the session to our AuthStore.
Why we need it: It keeps our UI components extremely clean. The UI just calls login(lensAccount) and the hook does all the heavy lifting.
Actionable: We will create

hooks/auth/use-login.ts
and

hooks/auth/use-logout.ts
.
Step 3: The Account Picker Dialog
What it does: A beautiful pop-up that appears after a wallet connects. It queries Lens V3 to ask: "Which Lens profiles are owned or managed by this Ethereum address?"
Why we need it: One wallet can own 5 Lens profiles. We can't assume which one the user wants to use. We must show them a list and let them pick.
Actionable: We will build components/auth/login-lens-accounts-dialog.tsx.
Step 4: The Final Button
What it does: The actual "Connect Wallet" button in your navbar.
Why we need it: It orchestrates the flow. Click -> Ask Wagmi to Connect -> Once Connected, trigger the Account Picker Dialog -> Once Profile Picked, call useLogin.
Actionable: We will build

components/auth/login-connect-button.tsx
and drop it into

app/layout.tsx
.
This sequence guarantees that the wallet state and the Lens Protocol state never fall out of sync.

# Lens V3 & Supabase Primitive Mapping

This document maps the **Society Protocol Forum** UI elements to their corresponding **Lens V3 Primitives** and **Supabase Shadow Index** structures.

---

## 1. Domain Object Mapping

| UI Element         | Business Logic     | Lens V3 Primitive       | Supabase Entity         |
| :----------------- | :----------------- | :---------------------- | :---------------------- |
| **Root Category**  | Unit of Governance | **Lens Group**          | `root_categories` table |
| **Sub-Category**   | Segmented Stream   | **Lens Feed**           | `sub_categories` table  |
| **Topic / Thread** | Main Discussion    | **Article Publication** | `threads` table         |
| **Reply / Post**   | Engagement         | **Comment Publication** | `replies` table         |
| **Quote / Ref**    | Back & Forth       | **Metadata Annotation** | `quote_scope` pointer   |
| **User Profile**   | Identity           | **Lens Account**        | `profiles` cache        |

---

## 2. Tiered Implementation Strategy

### Tier 1: The Public Commons (Shared Infrastructure)

_Unified for discovery, segmented for organization._

- **Lens Setup**:
  - **One Single Lens Group** (`SOCIETY_COMMONS_GROUP`) with `OpenJoinPolicy`.
  - Each **Sub-Category** (e.g., "Beginners & Help") is a **Unique Lens Feed ID** created within this group.
- **UI Logic**:
  - The landing page grid retrieves the list of Feeds from Supabase.
  - Clicking a Sub-Category (e.g., "DAO Governance") calls: `lens.getFeed(feedId: "DAO_GOV_FEED_ID")`.
- **Supabase Role**:
  - **Shadow Indexer**: Caches all publications from the Commons Group.
  - **Filtering**: Filters by `feed_id` to provide the specific sub-category view instantly.

### Tier 2: The Technical Vault (Gated & Sovereign)

_Dedicated group for security and cross-pollination._

- **Lens Setup**:
  - **One Dedicated Lens Group** (`SOCIETY_VAULT_GROUP`) with `TokenGatedJoinPolicy` (ERC-1155).
  - **Feeds**: Subsection feeds exist (e.g., "Cryptography"), but the group maintains a **Global Activity Stream** to encourage cross-pollination among researchers.
- **Sovereignty**:
  - Content is **Encrypted** via Lit Protocol.
  - Decryption is tied to the Vault Group membership.
- **Supabase Role**:
  - Stores metadata for search, but `content` field remains a pointer to encrypted storage (IPFS/Arweave).

### Tier 3: Local Embassies (Regional Autonomy)

_Individual groups for cultural and linguistic sovereignty._

- **Lens Setup**:
  - **Multiple Lens Groups** (e.g., `EMBASSY_AR`, `EMBASSY_ES`).
  - Each Embassy manages its own set of **Lens Feeds** according to local needs.
- **UI Logic**:
  - User selects "Español" $\rightarrow$ The app switches context to the Spanish Group ID.
- **Supabase Role**:
  - Maps `language_code` to `lens_group_id`.

---

## 3. Metadata Specification (Shadow Indexer)

Every "Topic" published to Lens must include standardized metadata attributes to ensure the Supabase indexer can categorize it correctly across all tiers.

```json
{
  "lens": {
    "attributes": [
      { "key": "category_type", "value": "PUBLIC | VAULT | EMBASSY" },
      { "key": "ui_section", "value": "Functions (Value System)" },
      { "key": "subcategory_name", "value": "Economic Game Theory" }
    ],
    "tags": ["#spec", "#incentives"]
  }
}
```

---

## 4. Supabase Schema Requirements (The Performance Cache)

### Table: `sub_categories`

- `id`: UUID (Primary Key)
- `name`: String (e.g., "Beginners & Help")
- `lens_feed_id`: String (Unique Lens Feed Address)
- `parent_group_id`: String (FK to the Lens Group)
- `ui_section`: String (Grouping used on landing page)

### Table: `threads`

- `lens_publication_id`: String (Unique)
- `feed_id`: String (References `sub_categories`)
- `title`: String (Standardized from Article metadata)
- `summary`: Text
- `is_encrypted`: Boolean (For Vault sections)

---

## 5. Development Workflow Checklist

1. [ ] **Step 1**: Define the `SOCIETY_COMMONS_GROUP` on ZKsync testnet.
2. [ ] **Step 2**: Create the initial set of **Lens Feeds** for each sub-category in `landing.html`.
3. [ ] **Step 3**: Configure the **Supabase Edge Function** (Shadow Indexer) to listen for `PostCreated` events in these groups.
4. [ ] **Step 4**: Test the **Unified Stream vs. Feed Filtering** logic in the frontend.
