## Privacy Policy

**Effective date:** 2026-01-19  
**Product:** Deadlock Match Overlay (Twitch Extension)  
**Author:** Victor Barroso Lino (admvicli)

---

### 1. Overview

This Privacy Policy explains how the **Deadlock Match Overlay** Twitch Extension (“Extension”, “we”, “our”) handles information when you use it as a **viewer** or **broadcaster** on Twitch.

The Extension is designed to:

- Display **real‑time Deadlock match data** (heroes, items, statistics) as an overlay on Twitch streams.  
- Minimize the amount of personal data collected and processed.  
- Avoid storing data longer than necessary for real‑time display.

Your use of Twitch itself remains governed by **Twitch’s** own Terms of Service and Privacy Policy.

---

### 2. Information We Process

The Extension focuses on **match and gameplay data**, not on building personal profiles of users.

Depending on how you interact with the Extension, we may process the following categories of information:

#### 2.1 Twitch Information

- **Broadcaster channel ID / user ID**  
  - Used as a **room identifier** for the Socket.IO connection between the Extension and backend.  
  - Allows the backend to send match data for the correct stream.

- **Basic extension context** from the Twitch Extensions API (for example, video resolution or player size)  
  - Used **only** to correctly position and scale the overlay on top of the Twitch video.  
  - Not used to track you across sessions or services.

The Extension does **not** have direct access to Twitch passwords, payment data, or private messages.

#### 2.2 Deadlock Match Data

The backend receives and relays data from the Deadlock game or related APIs, such as:

- Player in‑game identifiers (for example, **Steam ID** or equivalent in Deadlock data).  
- Player in‑game names (for example, “john lang”).  
- Team information (e.g., team 2 = Amber, team 3 = Sapphire).  
- Hero identifiers and images (hero ID, minimap/hero icon).  
- Match statistics:
  - Kills, deaths, assists;  
  - Souls, hero damage, objective damage, healing;  
  - Net worth, last hits/denies, etc.;  
  - Upgrades / item IDs and item data (images, costs, descriptions).

This information is **gameplay data**, which may be linked to a specific player’s Steam or in‑game identity. It is processed **only to render the live overlay** for the current match.

#### 2.3 Debug and Technical Information

For debugging and reliability, the backend and Extension may process:

- Connection state (connected/disconnected, room joined).  
- Event names and timestamps (for example, `player_controller_entity_update`, `game_end`).  
- Non‑identifying logs about connection and match lifecycle, such as:
  - `[Deadlock Match Overlay] Connected Streamer {streamer_id}`  
  - `[Deadlock Match Overlay] Disconnected Streamer {streamer_id}`  
  - `[Deadlock Match Overlay] Match Started` / `Match Ended {matchId}`

Verbose debug logs about per‑player updates have been minimized in the Extension to reduce noise and data exposure.

---

### 3. How We Use the Information

We use the information described above **only** for the following purposes:

- **Real‑time overlay rendering**  
  - To display heroes, items, and stats for each player in the current Deadlock match.  
  - To separate teams (Amber / Sapphire) and place players in the overlay.

- **Room routing and delivery**  
  - To ensure that a given Twitch channel only receives its own match data (via Socket.IO rooms keyed by Twitch ID).

- **Stability and diagnostics**  
  - To detect connection issues (connect/disconnect).  
  - To correctly reset the overlay when a match ends and wait for the next one.

We do **not**:

- Use this data for advertising or behavioral tracking.  
- Combine Extension data with third‑party datasets for profiling.  
- Sell user or player data.

---

### 4. Data Storage and Retention

The Extension and backend are designed primarily for **ephemeral, in‑memory processing**:

- Match data and player state are held in memory while a match is active.  
- When the backend or extension receives an **“end”** or **“game_end”** event, the overlay clears its internal state and waits for the next match.  
- Any server‑side logs, if present, are kept only as needed for stability, debugging, and abuse prevention, and may be aggregated or deleted periodically.

We do **not** intentionally maintain a long‑term, queryable history of every player’s match statistics via the Extension.

---

### 5. Cookies and Similar Technologies

The Extension itself:

- Does **not** set its own cookies in the viewer’s browser outside what Twitch already manages for its platform.  
- Does **not** use browser fingerprinting to track users across sites.

Twitch and other services (for example, analytics or ad services used by Twitch) **may** use cookies and similar technologies as described in their own privacy policies. Those are outside the control of this Extension.

---

### 6. Data Sharing and Disclosure

We do **not** sell or rent your personal data.

Information may be shared in the following limited ways:

- **With Twitch**  
  - Twitch has access to all extension traffic within its platform environment and may monitor or log extension behavior according to its policies.

- **Infrastructure and hosting providers**  
  - The backend and assets may be hosted on third‑party platforms (for example, Heroku or other cloud providers).  
  - Those providers may technically process IP addresses and basic connection metadata as part of providing their service.

- **Legal requirements**  
  - If required by law, regulation, or a valid legal process, we may disclose certain information to comply with such obligations.

We do not otherwise disclose personal data to third parties for marketing or unrelated purposes.

---

### 7. Security

We use **reasonable technical and organizational measures** to protect the data processed by the Extension and its backend, including:

- TLS/HTTPS where supported by Twitch and the backend host.  
- Scoped room identifiers based on Twitch IDs to avoid cross‑channel leaks.  
- Minimizing the amount of data stored and the duration of retention.

However, no system is completely secure. We cannot guarantee absolute security of information transmitted over the internet or stored on servers.

---

### 8. Children’s Privacy

This Extension is intended for use on Twitch, which has its own age requirements and policies. We do not knowingly collect personal information directly from children.

If you believe that we may have inadvertently processed personal information of a child in a manner inconsistent with applicable law, please contact us so we can review and address the situation.

---

### 9. International Users

Servers and infrastructure used by the Extension and backend may be located in different countries.  
By using the Extension, you understand that your information may be processed in countries that may have data protection laws different from those in your country of residence.

We strive to handle data in a way that is consistent with common privacy principles (data minimization, security, and limited purpose).

---

### 10. Your Choices and Controls

You can control your interaction with the Extension in several ways:

- **Viewers**  
  - You can choose not to interact with or enable panels for the Extension on Twitch.  
  - You can disable third‑party extensions on your Twitch account or in your browser, depending on Twitch’s platform options.

- **Broadcasters**  
  - You can enable or disable the Extension on your channel via the Twitch Extensions dashboard.  
  - Disabling or uninstalling the Extension stops new data from being processed for your channel.

If you have specific privacy concerns or requests about the data handled via the Extension (for example, removal of server logs containing your IDs), you may contact the author (see Section 12).

---

### 11. Changes to this Privacy Policy

We may update this Privacy Policy from time to time. When we do, we will update the “Effective date” at the top of this document.

Material changes will generally apply going forward and will not retroactively change how previously collected data was used, except as required by law.

By continuing to use the Extension after changes become effective, you accept the updated Privacy Policy. If you do not agree, you should stop using the Extension.

---

### 12. Contact

If you have questions, feedback, or requests regarding this Privacy Policy or the Extension, you can contact the author via Discord:

- **Discord server:** `https://discord.gg/PhBnBJ9pjd`  
- **User:** `admvicli`

