# Alta Redwood Standards for Game Design (Fourth Edition)

The Alta Redwood game engine specification—developed by **Daniel McKeown** across titles such as [*Coffee Craft*](https://github.com/pacificpelican/coffee-craft), [*Coyote Pack*](https://github.com/pacificpelican/coyote-pack), [*Dog Walker Pro*](https://github.com/pacificpelican/dog-walker-pro), [*Coffee Craft Racing*](https://github.com/pacificpelican/coffee-craft-racing) (Game 4), [*Dinosaurs & Friends Zoo*](https://github.com/pacificpelican/dinosaur-zoo) (Game 5), and [*SF3AM*](https://github.com/pacificpelican/sf3am) (Game 6)—establishes a shared framework for browser-based games, including urban simulations, racing games, and management games. Designed for desktop and mobile web, this document outlines standards for architecture, input, menus, exports, settings, visual design, persistence, and testing. Adapt genre-specific details to the game rather than implementing features that do not fit.

**World-structure distinction:** *Coffee Craft Racing* is a linear racing game built around authored courses. All the other games named here are open-world in some form, from explorable city or wilderness settings to the walkable zoo. Apply open-world generation and exploration guidance to those games where relevant; do not treat the racing game as an open-world title.

All Alta Redwood projects must link back to official studio resources at [Alta Redwood](https://altaredwood.work).

---

## 1. Code Architecture & Technical Infrastructure

The Alta Redwood architecture prioritizes local-first performance, zero-configuration web play, flexible database scaling, and modular AI integrations.

```
+-----------------------------------------------------------------------+
|                    ALTA REDWOOD TECHNICAL STACK                       |
+-----------------------------------------------------------------------+
|  Frontend: HTML5 / JS Canvas (Desktop & Mobile Web)                   |
|  Backend Environment: PHP Engine (preferred; static-host capable)     |
+-----------------------------------------------------------------------+
|  Persistence Layer:                                                   |
|    - Default: Local File-Based / SQLite (Zero-Config Local Play)      |
|    - Production: MySQL / MariaDB (Configured via config.php)          |
|    - No-PHP Fallback: Browser localStorage / IndexedDB               |
+-----------------------------------------------------------------------+
|  AI NPC Engine (Configurable via config.php):                         |
|    - Tier 1: Local Ollama API Server                                  |
|    - Tier 2: Cloud LLM API (OpenAI-compatible or native Gemini)       |
|    - Tier 3: Deterministic Rule-Based Fallback Engine                 |
+-----------------------------------------------------------------------+
```

### Backend Stack & Dual-Tier Data Persistence
All server-side operations rely on a **PHP** environment when one is available (see *Static-Host Deployability* below for the no-PHP case). To ensure high accessibility across both local development environments and production web deployments, the persistence layer utilizes a dual-tier storage driver:

*   **Default Local File Storage**: Out of the box, games utilize local file-based text storage (such as **SQLite** or structured flat-file stores). This guarantees zero-configuration local play without requiring an external database server daemon.
*   **SQL Database Driver**: When deployed to web servers or scalable database environments, data operations can be directed to a **MySQL or MariaDB** database by configuring connection string parameters in `config.php`.
*   **Deployment Configuration Pattern**: Developers must utilize the `config.local.php` configuration pattern, where deployment-specific environment overrides are stored in a file excluded from git repositories (`.gitignore`) to avoid exposing credentials.

### Static-Host Deployability & Front-End Persistence Fallback
**PHP is the preferred pattern for data persistence**, but unless there is a compelling reason otherwise, every game should also be deployable to a plain static host (no PHP). In practice this may mean serving an `index.html` rather than an `index.php` at the document root. Innovative setups are not constrained; this is a default, not a mandate.

*   **Detect, Don't Assume**: At startup the game probes for PHP availability and adapts. If PHP is absent, persistence falls back to front-end web storage techniques (`localStorage`, `IndexedDB`), and server-only features (cross-device accounts, server-side AI calls) degrade gracefully to local or fallback behavior without breaking gameplay.
*   **Honest Debug Reporting**: The Debug Panel (Section 5) must reflect the lack of PHP and the storage driver actually in use.
*   **Optional Session Storage Tip (recommended pattern)**: PHP's default session store can get jammed, especially on shared cPanel hosts, so try custom writable locations *before* the host default. The original reference is `start_session_with_fallback()` in [djmblog `post/connect.php`](https://github.com/pacificpelican/djmblog/blob/main/post/connect.php); the current one is the same function in SF3AM's `api/bootstrap.php`:
    1.  Return early if a session is already active. Use a game-specific session name (e.g., `sf3am_sid`), enable `session.use_strict_mode`, and set cookie params (`path=/`, `secure` when on HTTPS, `httponly`, `samesite=Lax`).
    2.  Try candidate directories in order: (a) an optional `session_dir` from `config.local.php`; (b) a `tmp_sessions` folder above the web root, used only if it already exists and is writable (never created by the game); (c) project-local `tmp_sessions` or `.sessions` folders; (d) a game-named folder under `sys_get_temp_dir()`. Create app-owned folders with mode `0700` and an auto-written `.htaccess` that denies all access.
    3.  For the first directory that is writable, call `session_save_path($dir)` then `session_start()`; move on to the next candidate if that fails.
    4.  Last resort: reset `session_save_path('')` and use PHP's configured default; log an error if no session can start.

    `.htaccess` does nothing on nginx or PHP's built-in server. Where a project-local session folder could be served, make it opt-in (e.g., *Dinosaurs & Friends Zoo*'s `session.allow_webroot_fallback`), enable it only after confirming the server denies access, and never serve session files publicly.

    Games may additionally prefer client-side session state (browser storage) ahead of any PHP session when PHP is unavailable or for non-sensitive state.

### Stale Session Cleanup
*Added from [SF3AM](https://github.com/pacificpelican/sf3am), [Coffee Craft](https://github.com/pacificpelican/coffee-craft), [Coffee Craft Racing](https://github.com/pacificpelican/coffee-craft-racing), [Coyote Pack](https://github.com/pacificpelican/coyote-pack), [Dinosaurs & Friends Zoo](https://github.com/pacificpelican/dinosaur-zoo), and Popcorn Silo practice (December 2026).*

Storing sessions in a game-owned directory has a cost. Many hosts turn off PHP's request-based session garbage collection (`session.gc_probability = 0`) and use a cron job that only cleans the default session path, so files in custom directories pile up indefinitely. Every game that selects its own session directory must also clean it:

*   **Clean only what the game owns**: Enable or trigger cleanup only for the game-selected directory and only when the handler is `files` (`session_module_name() === 'files'`). Never change cleanup for the host's default session path or for non-file handlers. If the custom directory can't be used, leave host settings unchanged.
*   **Use PHP's own collector**: Expire sessions with `session_gc()` or the `session.gc_*` settings, measured against `session.gc_maxlifetime`, rather than hand-written deletion loops. Cleanup must remove only session files, never accounts, saves, or rate-limit data.
*   **Throttle it**: Choose one of these approaches:
    *   **Time-gated** (SF3AM, preferred for busy sites): Only when the host has set `gc_probability` to 0, keep a `.session-gc` marker file in the session directory. Take a non-blocking `flock`, check its mtime, and run `session_gc()` at most once per hour per directory. Update the marker *before* collecting so a failing collection doesn't trigger a scan on every request.
    *   **Probabilistic** (Coffee Craft, Coffee Craft Racing, Popcorn Silo): Set `session.gc_probability=1` and `session.gc_divisor=100` for the app-local directory so about 1 in 100 session starts collects. *Dinosaurs & Friends Zoo* enables `gc_probability` only when the host has set it to 0, keeps the host's divisor, and restores the original value if the session fails to start. *Coyote Pack* calls `session_gc()` on about 1 in 100 API requests.
*   **Choose and document a lifetime**: Use the host's `gc_maxlifetime` unless the game needs its own (*Coyote Pack* uses 24 hours, Popcorn Silo uses 7 days). Explain the player-visible effect in the README, such as idle players being signed out after a week.
*   **Never expose cleanup over HTTP**: Don't add a public "cleanup" endpoint. *Coyote Pack* removed its `?a=cleanup-sessions` action. For an optional cron job, keep the CLI script outside the public web directory.
*   **Fail soft and log**: Log a failed `ini_set`, lock, marker write, or collection, but never block or fail the player's request because of cleanup.
*   **Backups and tests**: Session directories hold only temporary sign-in state and can be excluded from backups. After a restore, confirm that they exist and are writable. Cover the throttle and the handler/directory guards in the PHP test runner using temporary directories.

### Tiered AI Integration Framework
Alta Redwood titles incorporate dynamic NPC dialogue generation, animal behavioral modeling, automated banking decisions, and TOWS strategic threat identification. The backend manages AI connectivity through a three-tiered fallback hierarchy configured in `config.php`:

1.  **Local Ollama Server (Default)**: By default, the engine connects to a local **Ollama** API instance running on the host machine, providing fast, cost-free, and private AI inference.
2.  **Cloud LLM Provider API**: When deployed to web hosts, `config.local.php` specifies the provider, endpoint URL, API key(s), and model for an OpenAI-compatible `/chat/completions` endpoint or Google Gemini's native `:generateContent` API (see *Cloud Providers & Gemini* below).
3.  **Deterministic Fallback Logic**: If no AI API is configured or available, the engine seamlessly falls back to pre-programmed dialogue trees, static greeting tables, and rule-based state machines without interrupting gameplay.

**Field notes from [*SF3AM*](https://github.com/pacificpelican/sf3am)** (recommended patterns):

*   **One client call, null means fallback**: Route every AI request through a single client (e.g., `ai.chat({ system, messages, json, max_tokens })`) that tries the PHP proxy, then a browser-direct local Ollama (works on static hosts when Ollama allows the origin via `OLLAMA_ORIGINS`), then returns `null`. Each call site owns a written fallback in `data/` JSON, so the game reads the same with or without AI. Tune the fallbacks with the prompts, or the tone jumps when AI drops out.
*   **Label AI text**: Mark AI-written lines with a small, consistent `AI` tag wherever they appear (dialogue, texts, chat overlays).
*   **Tone by style, not rating**: Keep one shared tone clause that call sites interpolate. Describe the style wanted plus explicit hard limits; rating labels ("family-friendly") make small models blander and get echoed into output. Don't describe the game to the model unless needed, clean structural sloppiness (preambles, numbering) in code, and review 5–10 samples per change. Keep a call-site inventory document.
*   **Spend AI only when watched**: Request generated content only while a player can see it (e.g., inside a venue or with its stream app open), and cap cadence for background generators.
*   **Agent apps**: An in-game AI agent that plays for the player (walks, rides, talks) must refuse out-of-world requests, yield instantly when the player moves or says stop, and show an "unavailable" screen when no capable model is configured. Agents may observe and operate the in-game phone through the same actions the player uses.
*   **AI opponents**: When AI plays one side of a mini-game (e.g., SF3AM's *Four Piece Chess*), show a visible indicator that AI is playing and fall back to a deterministic opponent when AI is unavailable.

### Cloud Providers & Gemini
*Added from [SF3AM](https://github.com/pacificpelican/sf3am) practice (December 2026).*

*   **Two request shapes, one config block**: `ai.cloud` accepts `provider` (`openai-compatible` or `gemini`), `url`, `key` or a `keys` list, `model`, `timeout`, optional `reasoning_effort`, and an optional ordered `fallbacks` list of alternate models or endpoints. The server builds either an OpenAI `/chat/completions` request or a native Gemini `:generateContent` request from the same internal `{ system, messages, json, max_tokens }` call. The client and fallback contract are unchanged.
*   **Prefer native Gemini**: For Google AI Studio or Gemini API keys, use `https://generativelanguage.googleapis.com/v1beta/models/{model}:generateContent`, with `{model}` substituted at request time. In SF3AM it was roughly 5× faster than Google's `/openai/` compatibility wrapper. Use a fast, inexpensive "flash-lite" model as the primary and list other models in `fallbacks`.
*   **Credentials in headers only**: Send Gemini keys in `x-goog-api-key` (OpenAI-compatible keys in `Authorization: Bearer`). Strip any `?key=` from configured URLs, keep keys in `config.local.php`, and never log them.
*   **Translate the conversation**: Gemini needs `user`/`model` roles that alternate and start and end with `user`. Map `assistant`→`model`, merge consecutive same-role turns, add a short user context turn when needed, send the system prompt as `systemInstruction`, and request JSON with `generationConfig.responseMimeType: application/json`. Apply the same alternation rule when sending Gemini models through an OpenAI-compatible endpoint.
*   **Budget for thinking**: Newer Gemini models spend output tokens on reasoning. Set a low `thinkingLevel` by default (or `thinkingBudget: 0` on older flash models) and add headroom to `maxOutputTokens` so reasoning cannot leave an empty reply. Ignore `thought` parts when extracting text.
*   **Ordered failover**: Expand the config into ordered `(provider, url, key, model)` targets, de-duplicate them, and skip HTTPS targets when the server lacks HTTPS support. Try the targets in order. Skip a model/host for the rest of that request after a 404 or a non-key 400. Log the model, host, and status for empty replies or errors. Quota errors (429) can exhaust low-quota fallbacks quickly, so consider remembering them briefly instead of retrying the full chain on every request.

### Protecting Server AI & Planning the AI Budget
*   **Session-gated proxy**: The PHP AI proxy requires the game's own session cookie (the client sends `credentials: 'same-origin'`). Requests without one get HTTP 401, so the endpoint can't serve as an open relay for the configured keys. Static-host play with browser-direct local Ollama is unaffected.
*   **Generous, configurable quotas**: Count requests before calling Ollama or the cloud API. Configure limits under `ai.limits`; SF3AM uses 120 per IP per minute, 400 per guest session per day, and 1,000 per account per day. Key guest counters by a hash of the session ID. If the counters can't be stored, fail closed with HTTP 503 instead of skipping the limits.
*   **Clamp every input**: Bound the request body (e.g., 64 KiB), system prompt, message count and length, `max_tokens`, and any caller-requested timeout. Every response that does not include AI text returns `tier: 'fallback'`, so the client uses its written fallback.
*   **Audit the call volume**: Keep an AI token-usage audit that inventories each call site as *ambient/background*, *watched/listened*, or *player-initiated*, along with its token size and cadence. Translate the quota into play time. SF3AM estimates about 3⅓ hours of ordinary play per 300 guest requests, and less with heavy agent or streaming-app use. Use the audit to choose caching, lazy generation, and cadence limits.
*   **Throttle invisibly**: When budgets tighten, degrade quietly to the written fallbacks without player-facing quota toasts, unless the game becomes a paid product.

### Feature Modules & Interaction Registry
*   **Fault-tolerant modules**: Load gameplay systems as independent feature modules from one ordered list (`init(G)`, optional `update(dt)`). A module that fails to load logs a warning and the game continues. Modules reach each other through a registry (`G.mods.<name>`) and a small event bus rather than direct imports.
*   **Interaction registry**: Anything the player can use registers `{ pos, r, label, talk?, act?, talkLabel?, actLabel? }`. The nearest (facing-weighted) entry drives a prompt that shows the exact key for each available action, so new content gets controls and prompts for free.
*   **Debug handle**: Expose the game state on `window` (e.g., `window.GAME`) for console inspection and browser automation.
*   **Constant light count**: Keep optional real-time lights (e.g., player headlights) permanently in the scene at intensity 0 when unused, so toggling them never triggers shader recompiles.

### Modular World Layout & Extensibility
To support future world-builder tools and user modifications, game world layouts—including street grids, traffic pattern probabilities, building placements (such as Craftsman bungalows, indie coffee stands, local taverns, and libraries containing single accessible volumes like Soseki Natsume's *Kusamakura* or *Hamlet* First Quarto)—must be defined in modular text or JSON configuration files.

*   **Seeded city, pinned specials**: A world `seed` can generate the ordinary blocks while named places are a `specials` list that claims the nearest suitable generated building by coordinates (`near`), with style, interior, sign, hours and optional decorations such as a wall mural. This keeps hand-placed content stable while the city stays generated.
*   **Saves store ids, not data**: Saves reference item, NPC, race and story-step ids, so content can be added safely but ids must never be renamed or removed. Map changes (seed, streets, specials) can strand saved positions.
*   **Modding guide**: Ship a `MODDING.md` that documents every data schema, step-by-step recipes (add a building, NPC, item, race, app, interior, module), where the tuning constants live, and how to validate changes (JSON parse check, `node --check`, reload). Update it with every schema change.
*   **Asset budget**: Keep large artwork lightweight (e.g., AVIF under ~200 KiB per mural or poster) so the city stays fast to load.
*   **One NPC, one place**: Don't let a scheduled NPC also be placed at a second location, where the player can find them in two places at once (the "Schrödinger's NPC" problem). Give each fixed post its own NPC.
*   **Generated printable map**: Generate a printable SVG map from the same world data (e.g., `scripts/build-printable-map.mjs`) instead of drawing it by hand. Keep labels readable after conversion to PNG and other pixel formats, and regenerate it when streets, water, or specials change.

---

## 2. On-Screen Controller & Input Standards

To guarantee consistent user ergonomics across desktop browsers and touch-enabled mobile devices, all games feature an embedded on-screen control interface inspired by modern/retro platformer gamepads ("white controller" aesthetic styling).

### Ergonomic Layout Architecture
The control interface is divided into two ergonomic clusters positioned on the lower left and right corners of the viewport:

*   **Left Cluster (Directional Touch Pad)**: A four-way touch directional pad (D-pad) handling cardinal movement (Up, Down, Left, Right) alongside hidden diagonal touch vectors for 360-degree urban navigation.
*   **Right Cluster (Four-Button Action Pad)**: A four-button console-style cluster arranged in a circular formation (top, right, bottom, left). Buttons utilize distinctive visual treatments, such as light purple psychedelic gradients (*Coyote Pack*) or functional color coding (*Dog Walker Pro*).

### Contextual Action Mappings Across Titles
Buttons on the right cluster map to contextual interaction types across games, providing predictable usability while accommodating specific title mechanics:

| Button Position | Keyboard Shortcut | *Coffee Craft* Action | *Coyote Pack* Action | *Dog Walker Pro* Action | *SF3AM* Action |
| :--- | :--- | :--- | :--- | :--- | :--- |
| **Top / Left Action** | `/` (Slash) | 💬 NPC Dialogue / Scooter Boost | 🐾 Paws: Interact / Socialize | `/` (Yellow): Start Dialogue / Bird Jobs | 💬 Talk (top; 💡 headlights while driving) |
| **Right Action** | `.` (Period) | 👍 Pick Up / Interact / Affirmative | 🐺 Wild Canine: Hunt / Growl | `+` (Green): Pet Animal / Buy Coffee | 👍 Interact / Enter / Use Held Item (talk or honk while driving) |
| **Bottom Action** | `,` (Comma) | ⛔ Say No / Avoid / Yell / Stop | 🥩 Consume: Drink Water / Eat | `-` (Red): Hostile Physical/Verbal Act | ⛔ Stop / Brake / Say No / Exit Vehicle |
| **Top / Select Action** | `'` (Apostrophe) | ▶️ Friendly Phrase / Power-slide / Sit | 🔘 Select / Confirm Action | `x` (Blue): Verbally Encourage Animal | 🎒 Bag / Select Item (left) |

*Layout note*: In *SF3AM* the four buttons sit in a diamond: top `/`, right `.`, bottom `,`, left `'`. New titles should name positions unambiguously (top, right, bottom, left) in their Controls tab and README.

### Context-Sensitive Buttons & Automatic Systems
*   **Swap the face, not just the function**: When a mode changes a button's meaning (e.g., driving turns *Talk* into a *Headlights* switch), the button's icon and `aria-label` change with it and revert when the mode ends.
*   **Never strand an action**: If a mode takes over a button, any action it displaces moves to another button and the nearby-interaction prompt shows the new key (e.g., talk-only targets move to `.` while driving), rather than becoming unreachable or randomly winning over the mode.
*   **Automatic by default, overridable, reset on entry**: Convenience systems (headlights in the dark or rain) act automatically; the player can override them, and the override resets to automatic on the next entry (like modern cars' auto lights).
*   **Keep controls documentation in sync**: Any mapping change updates both the in-game Controls tab and the README's controls section.

### Small-Screen Robustness
*   The on-screen controller never scales with camera zoom or pinch.
*   Respect safe-area insets and provide a landscape controller size.
*   Check individual HUD elements against the viewport edges at narrow widths (e.g., 390 px portrait): a page with no document-level overflow can still clip a Pause button off-screen.
*   The in-game phone may dock beside the scene on desktop and turn translucent on mobile so the world stays visible while typing.

### Auxiliary Controls & Audio Toggles
Positioned adjacent to the controller clusters on the right side:
*   **Mute Button**: Instantly toggles ambient soundtrack streams, white noise channels, and trance music triggers.
*   **Pause Button**: Halts active simulation loops and opens the system menu.

---

## 3. Pause Menu & Simulation Flow Control

Pressing the on-screen **Pause button** (or `ESC` key) immediately freezes the active simulation loop, including NPC pathfinding, vehicle traffic movement, weather progression, and economic tick cycles.

The Pause Menu interface renders a clean, focused overlay providing immediate access to key operational tasks:
1.  **Resume Game**: Unfreezes the engine and closes the overlay.
2.  **Take Screenshot**: Triggers the system screenshot engine.
3.  **Settings**: Opens the full tabbed smartphone settings modal.
4.  **Exit / Main Menu**: Returns the user to the opening title modal.

---

## 4. Screenshot Engine & Report Export Systems

Capturing gameplay moments and exporting detailed performance reports are core features across all Alta Redwood titles.

### In-Game Screenshot System
When the user triggers the **Screenshot** button from the Pause menu (or via inventory items like a **Drone** for zoomed-out overhead map views or a **Vintage Camera** for black-and-white filters), the game executes an inline canvas render:
*   **Preview Modal**: The captured image is displayed inside a modal window with a **Save** button.
*   **Mandatory Watermark**: Every captured screenshot must automatically burn a persistent attribution bar onto the top or bottom edge of the image, strictly adhering to this template:

`$$\text{[Game Name]} \text{ by Daniel McKeown } \text{ https://altaredwood.work } \text{ -- [Timestamp]}$$`

*   *Example (Coffee Craft)*: `Coffee Craft by Daniel McKeown https://altaredwood.work -- 2026-11-01 14:00:00`
*   *Example (Coyote Pack)*: `Coyote Pack by Daniel McKeown https://altaredwood.work -- 2026-11-01 14:00:00`
*   *Example (Dog Walker Pro)*: `Dog Walker Pro created by Daniel McKeown https://altaredwood.work -- 2026-11-01 14:00:00`
*   **Single Source of Truth**: Define the game name, credit name, credit URL and watermark template once as shared constants (e.g., `GAME_NAME`, `CREDIT_NAME`, `CREDIT_URL`, `WATERMARK()` in `core.js`) and reuse them in the watermark, PDF footer and Credits tab so attribution can never drift between surfaces.
*   **Save Behavior**: On desktop, **Save** downloads the watermarked image file. On mobile devices, **Save** first attempts to share that same image file through the system share sheet, so the player can choose where to send or save it. Do not select mobile behavior based only on viewport width.
*   **Mobile Compatibility and Fallback**: Prepare the image file before the button is pressed, then use the Web Share API directly from the user's action when file sharing is supported (checking `navigator.canShare` with the file). If file sharing is unavailable or fails, notify the player and offer a download instead. If the player cancels the share sheet, leave the preview open without treating cancellation as an error or starting a download.

### Formatted PDF & Printer Export System
For text-heavy interactions—such as NPC conversation logs or player stat summaries—the interface provides a **Printer / PDF Export** button. Clicking this icon generates a formatted PDF or printable page (e.g., `Coffee_Craft__conversation_TIMESTAMP.pdf`) containing:
1.  **Header**: Game logo and title block.
2.  **Body**: Player username, session context, full conversation transcripts, or itemized stats (time played, points, businesses owned, dogs walked, coffees consumed).
3.  **Footer Attribution**: Mandatory credit stating `Created by Daniel McKeown https://altaredwood.work`.

---

## 5. Smartphone Settings Interface & Tab Architecture

The Settings page is styled as an in-game **smartphone interface** that slides up from the edge of the viewport. It is accessible either via the Pause menu or through a dedicated smartphone icon in the top utility bar.

The smartphone interface uses a tabbed navigation bar containing eight standardized modules:

```
+-------------------------------------------------------------------------------------+
|                              SMARTPHONE SETTINGS                                    |
+---------+---------+-----------+----------+-------+---------+-------+---------------+
| Account |  Stats  | Save/Load | Controls | Debug | Credits | Terms | Privacy Policy |
+---------+---------+-----------+----------+-------+---------+-------+---------------+
```

1.  **Account Tab**: Manages user registration, login, logout, and permanent account/data deletion.
2.  **Stats & Bank Tab**: Displays player statistics (time played, points, dogs walked, food diary entries). In business titles like *Coffee Craft*, this integrates the **Bank Sub-Tab** (loan management, automated banking toggles, TOWS strategic analysis, and supplier configuration for beans, cups, and cash-only payment processors).
3.  **Save / Load Tab**: Allows manual committing of current game state or loading previous save files for authenticated users.
4.  **Controls Tab**: Displays an interactive key explaining the on-screen controller mapping and physical keyboard shortcuts.
5.  **Debug Panel**: Displays real-time system indicators:
    *   **PHP Status**: Flags `PHP Available` or `PHP Unavailable (static host)`, detected at runtime (e.g., a failed or non-JSON response from a lightweight PHP probe endpoint).
    *   **Active Storage Driver**: Explicitly flags `Local (SQLite/JSON)`, `SQL`, or `Browser (localStorage/IndexedDB)`. When the driver is SQL, keep it terse: show only the DB type (e.g., `SQL (MySQL)`), with no connection details or extra verbosity.
    *   **Session Storage**: Flags where the session is currently held (`Browser`, `PHP Session`, or `None`).
    *   **AI API Connection**: Flags `Ollama (Local)`, `Cloud Provider`, or `Fallback Mode`, plus the active model name when known (the probe reports it as `aiModel`).
    *   **Minimal disclosure**: The public probe behind these indicators reports only what the panel needs: PHP major.minor version (no patch level), driver, session type, and AI tier and model. It must never include paths, hosts, or keys. Deeper diagnostics belong in a token-gated endpoint (Section 8).
6.  **Credits Tab**: Displays the game title, logo, and credits linking to [Daniel McKeown](https://altaredwood.work).
7.  **Terms Tab**: Contains the full Terms of Service and displays a `Last updated: [date]` notice.
8.  **Privacy Policy Tab**: Contains the full Privacy Policy and displays a `Last updated: [date]` notice.

---

## 6. Visual Aesthetics & `./art` Directory Influence

Art direction across the Alta Redwood studio is directly influenced by custom digital artworks stored inside a local `./art` repository folder within the project directory.

### Color Palette Directives
Games must incorporate Daniel McKeown's trademark color palettes:
*   **Primary Accent**: Saturated deep purples and vibrant oranges.
*   **Secondary Palette**: Bright greens, warm earth tones, soft yellows, and rainy blues.
*   **Selective Red Usage**: Red hues are reserved strictly for high-priority alerts or critical UI warnings, preferring orange for reddish hues in ambient scenes.

### Visual Style Paradigms
Visual execution must align with one of three approved aesthetic paradigms:
*   **Mid-90s Polygon 3D**: Low-poly 3D models with crisp geometric edges, damp reflective street textures, and subtle tilt-shift camera perspectives (*Coffee Craft*).
*   **Surreal 3D / Set-Back Top-Down**: A set-back 3rd-person view featuring slightly sketchy, surreal environmental details, dynamic lighting, 3-minute day/night cycles, and ~20% rain weather frequency (*Coyote Pack*).
*   **Stylized Pixel Detail**: 2D-to-3D top-down grid perspectives featuring highly detailed pixel art for characters, hats, and varied animal breeds (*Dog Walker Pro*).

### Official Game Logos
Logos must reflect the thematic core of each title:
*   *Coffee Craft*: A coffee mug with the city skyline or streetcar in negative space.
*   *Coyote Pack*: A gray coyote wearing a bold purple bowler hat in a clean flat design.
*   *Dog Walker Pro*: An excited golden doodle with coat colors accentuated by psychedelic green and shiny orange-pink highlights.

---

## 7. Accounts, Data Saving & Account Deletion Standards

Player identity and progress persistence are managed through a standardized account handling workflow.

### User Authentication & Identity Badge
*   **Registration & Login**: Users register a unique username and password within the Settings > Account tab.
*   **On-Screen Status Indicator**: An on-screen UI badge near the controller displays the active username. Unauthenticated sessions default to displaying `Player 1`.

### Progress Persistence & State Restoration
*   **State Saving**: Game state—including player coordinates, bank balances, inventory items, active dog-walking tasks, or coyote pack cohesion levels—is serialized and saved to the active backend storage driver (SQLite or MySQL).
*   **State Loading**: Authenticated users can retrieve saved states upon logging in from any browser session.
*   **Separate Slots & Offline Copies**: Keep guest and account saves in separate slots so logging in or out never overwrites the other. Keep a browser copy of server saves and choose the newer of the offline copy and the server save when loading, so a dropped connection doesn't lose progress. Accept older save formats.
*   **Load on Login, Confirm Before Replacing**: When a logged-out player logs in, load the account's saved game automatically. If a logged-in player starts a New Game that would replace an existing account save with a fresh auto-save, warn first and require confirmation.
*   **Size Saves for Real Content**: Set an explicit server limit that fits what saves actually carry. SF3AM allows 8 MiB (`SAVE_MAX_BYTES`) because saves include gallery art, photos, and illustrated menus. Keep PHP `post_max_size` and any reverse-proxy body limit above it (SF3AM: at least 10 MiB). Write the browser copy first, tell the player in-game when the server rejects a save, and document the limit in the API and modding docs.
*   **Flat-File Safety**: When the PHP backend falls back to a flat-file store, write it as a `.php` file that begins with a denial guard, and deny web access to runtime data directories.
*   **Static-Mode Accounts**: Without PHP, accounts live only in that browser (salted hashes). Treat them as convenience profiles, not production authentication, and say so in the docs.

### Account Deletion & Data Purge Protocol
Every Alta Redwood game must include an unrecoverable **Account Deletion** feature to ensure user privacy and compliance:
1.  **Deletion Trigger**: Located in Settings > Account when a user is actively logged in.
2.  **Confirmation Warning**: Selecting deletion triggers a mandatory warning modal: *"Warning: This action will permanently erase your account, profile stats, and all saved game progress. This operation cannot be undone."*
3.  **Data Purge Execution**: Upon user confirmation, the PHP backend executes a complete purge of the user's record and save tables from SQLite/MySQL, logs the user out, and resets the game state to default. Remove the user record and the save in the same storage operation so a failure can't leave an orphaned save.

---

## 8. Testing, Audits & Project Documentation

*Added from [SF3AM](https://github.com/pacificpelican/sf3am) practice.*

### Automated Tests
*   **Dependency-light suites**: `npm test` runs front-end checks on Node's built-in test runner (module graph, JSON data, routes, save logic; no browser or WebGL needed) plus a small dependency-free PHP runner that uses temporary storage, never the configured database.
*   **Browser playthroughs**: Playwright tests drive real flows (e.g., a robotaxi ride with fare, a music app playback with mocked AI) using fresh contexts and only local assets, so no server, account or AI provider is required.
*   **Hidden-tab automation**: Embedded or background browser tabs may not fire `requestAnimationFrame`; automated tests should install a `setTimeout`-based override in an init script.
*   **CLI-only test runners**: A PHP test runner kept in the repository must return 404 and exit unless `PHP_SAPI === 'cli'`, because a deployment that serves the repository tree could otherwise run it over HTTP.

### Startup Readiness
*   **Open the title menu only when ready**: Don't show the start menu until the modules it depends on are ready, so early clicks can't start a half-initialized game.
*   **Defer non-critical calls**: Hold back background network or AI requests (e.g., ambient content generators) until the splash or first scene has loaded, so they don't slow the first screen.

### Security Review & Deployment Diagnostics
*   **Dated PHP security review**: Keep a `docs/SECURITY-REVIEW.md` that lists every PHP entry point, whether it is authenticated, and whether the application calls it. Record a severity and confidence for each finding, delete unused helper scripts instead of leaving them deployable, and add dated follow-ups that mark each item *Fixed* or *Noted, no change* with the reason.
*   **Token-gated diagnostics endpoint**: An optional `api/debug.php` returns 404 unless a `debug_token` of at least 16 characters is configured and supplied, preferably in a header (e.g., `X-SF3AM-Debug`) rather than a query string that can end up in logs. Compare tokens with `hash_equals`, rate-limit both failures and successes, and mask keys and scrub configured secrets from all output, including log tails. Live provider probes may use only preset endpoints, never a caller-supplied URL (avoiding SSRF). Leave the token empty except while troubleshooting.
*   **Keep secrets out of the web root where possible**: An Apache deny rule for `config*.php` helps if the PHP handler breaks, but it does nothing on nginx. Storing secrets outside the web root is the general fix.

### Accessibility
*Added from SF3AM's December 2026 accessibility audit.* New titles should build these in from the start; existing titles should treat them as the first milestones:

*   **Operable shell (P0)**: Don't intercept Tab. Show high-contrast focus indicators. Give pause, phone, modal, dialogue, and lightbox surfaces dialog roles and names, trap focus while they are open, close the top layer with Escape, and return focus to the control that opened it. Never disable browser zoom; keep every control visible and usable at 320 CSS px and 200% zoom. Announce dialogue, errors, and essential status changes in a live region.
*   **Accessibility settings (P1)**: Provide reduced motion, flash, and lighting effects; high contrast and larger UI text; remappable controls with an option to turn off character-key shortcuts; adjustable notification duration with a viewable history; and assistance or untimed alternatives for holds, double-taps, and timed challenges. Persist these settings.
*   **Non-visual play (P2)**: Provide a text panel for nearby objects and interactions, plus navigable inventory, contacts, and places views. Generate visual and text state from the same game events, and avoid frame-by-frame announcements.
*   **Acceptance check**: Using only the keyboard, complete the title, start-game, pause, settings, modal, and phone flows.

### Audits & Living Documents
*   **Dated audits with provenance**: Playthrough, mobile and waypoint audits record the date, tested commit, platform and method, separate direct observations from source-backed analysis, and state their limits (e.g., desktop viewport emulation is not a real-device test).
*   **Status vocabulary**: Track known limitations as *Observed*, *Not observed*, *Current limitation*, or *Intentional tradeoff*, and move the list out of the README into its own archive as it grows.
*   **Developer references**: Alongside the README, keep an API contract document (endpoints, storage, configuration, quotas, session cleanup), an AI content guide (call-site inventory, tone levers, testing a tone change), an AI token-usage audit, a security review, and an accessibility audit. Link each one from the README.

---

## 9. Genre-Specific Systems & Field Lessons

The shared standards above apply across titles, but genre-specific controls and simulation rules should be designed and documented explicitly. These lessons draw on [*Coffee Craft Racing*](https://github.com/pacificpelican/coffee-craft-racing), [*Dinosaurs & Friends Zoo*](https://github.com/pacificpelican/dinosaur-zoo), and subsequent [*SF3AM*](https://github.com/pacificpelican/sf3am) development.

### Racing Games
*   **Treat the course as linear, not open-world**: *Coffee Craft Racing* uses authored courses with a defined start-to-finish route. Keep route progression, hazards, and roadside stops ordered along that course; do not apply the seeded open-world city model to a linear racer.
*   **Give driving its own control map**: Steering, throttle, brake/reverse, horn, and vehicle-specific actions are not interchangeable with on-foot movement and dialogue controls. Document both keyboard and on-screen mappings by position. In *Coffee Craft Racing*, the D-pad steers; right is gas, bottom is brake/reverse, left is horn, and top is coffee/boost or a roadside-stop interaction.
*   **Keep tracks data-authored and explicitly staged**: Store each course's stable ID, display name, route/waypoints, hazards, roadside stops, and readiness state in data rather than burying course layout in the game loop. Show only ready courses as playable, and validate that every referenced route, stop, and hazard belongs to a known course.
*   **Make race rewards and progression legible before play**: Explain placement rewards, unlock thresholds, and difficulty multipliers where players choose a race or car. Persist stable IDs for unlocked cars and course progress, not copies of mutable catalog records.
*   **Protect the driving view**: Keep race HUD overlays readable but translucent, and test them at narrow mobile sizes where steering and braking controls compete for screen space.

### Zoo & Management Simulations
*   **Separate species definitions from individual animal state**: Keep species IDs, form, diet, dimensions, speed, lifespan, visual parameters, and educational facts in a data catalog; store each animal's species ID, habitat, and changing state separately. Document units and validate catalog references so new species can be added without rewriting simulation code.
*   **Use bounded behavioral state machines**: Give animals a small set of visible behaviors (for example wandering, eating, resting, bathing, or flying) with habitat-aware goals and clear boundaries. Reuse shared geometry/materials for procedural creatures, and avoid constructing expensive meshes during routine simulation updates.
*   **Make simulation time and interruption rules player-controlled**: Clearly communicate the length and behavior of a game day, night skips, speed controls, and whether the simulation continues while a phone or menu is open. A pause/running control should state its effect; UI visibility alone should not create an ambiguous pause state.
*   **Persist settings with compatible defaults**: Save gameplay preferences such as simulation speed or escape behavior when they affect the player's world. When loading older saves without a newer setting, use the current device/default preference instead of failing or silently imposing a stale value; keep presentation-only options separate when they should not travel with a save.
*   **Make long-session and money constraints visible**: If admission, withdrawals, opening hours, or daily limits shape play, surface the rules before the player reaches a blocking state and provide a clear recovery route such as sleeping to the next day.
*   **Treat each creature as a reusable content and accessibility surface**: Species facts, viewing interactions, feeding, research unlocks, camera photos, and habitat views can reinforce one another. Keep the underlying species identity stable so new activities do not fragment the player's progress.

### Simulation Correctness, Input, & Content Review
*   **Test transitions, not only steady-state play**: Exercise missions and spawned entities across midnight/day rollover, modal transitions, save/load, and canceled activities. Time-bound entities required by a mission must be recreated or preserved when the game clock advances; abandoning a race must not accidentally count as completing it.
*   **Test text limits with Unicode boundaries**: If save payloads or server requests are truncated to a byte or character limit, ensure truncation cannot leave malformed UTF-16 or invalid UTF-8. Include a focused test where a multibyte character or emoji straddles the boundary.
*   **Test every advertised input path**: Cover keyboard, number-pad diagonals where supported, touch controls, focused text fields, and hold/release actions. Keep virtual-stick indicators centered at rest and ensure text-entry focus does not unexpectedly disable movement or selection.
*   **Audit substantive generated and authored content**: After large additions to dialogue, characters, or AI prompts, review representation, stereotypes, and where humor is aimed. Record the scope, method, findings, and untested areas; use the review to prioritize improvements rather than treating a clean audit as proof of universal safety.
*   **Offer a constrained-machine browser-test option**: Keep a serial/low-worker end-to-end command alongside the default command so browser tests remain usable on systems with limited memory or CPU.
*   **Keep visuals and documentation aligned with the shipped game**: Recheck road markings and layered geometry for z-fighting, mission order for redundant objectives, and HUD readability after major art or layout changes. Treat audits as dated evidence with explicit limits, not as claims that every device or play path was tested.

---

*This document serves as the official Fourth Edition specification for game development at Alta Redwood. The [Third Edition](alta-redwood-standards-for-game-design-v3.md) and [Second Edition](alta-redwood-standards-for-game-design-v2.md) remain available as archives. For technical updates and portfolio inquiries, visit [Alta Redwood](https://altaredwood.work).*

*Fourth Edition (December 2026): added cloud LLM guidance from SF3AM, including native Gemini `generateContent` support, header-only keys, role translation, thinking-token headroom, and ordered key/model failover. It also adds the session-gated AI proxy with per-IP, per-guest, and per-account quotas; AI token-usage budgeting; and stale PHP session cleanup patterns from SF3AM, Coffee Craft, Coffee Craft Racing, Coyote Pack, Dinosaurs & Friends Zoo, and Popcorn Silo. The session-directory fallback was updated, and new guidance covers token-gated diagnostics, minimal probe disclosure, CLI-only test runners, PHP security reviews, accessibility priorities, startup readiness, automatic loading on login with confirmation before replacing a save, appropriate save-size limits, AI opponents, single-location NPCs, and generated printable maps.*

*Third Edition revision (December 2026): added Game 4 racing controls and track-data practices, Game 5 zoo species and simulation lessons, and further SF3AM guidance on transition testing, Unicode-safe saves, input coverage, content audits, and low-resource browser testing. Earlier SF3AM patterns include the AI client and tone practices, feature modules and interaction registry, seeded worlds with pinned specials, context-sensitive buttons, small-screen checks, attribution constants, save-slot handling, and testing/audit documentation.*
