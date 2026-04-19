# A.I.S.H.A — Artificial Intelligence Super Helpful Assistant

**A.I.S.H.A** is a friendly terminal companion for **Linux Mint beginners**. This repository ships the assistant as Python modules (`jubie_cli.py`, `jubie_api.py`, `jubie_desktop.py`); the product name is **A.I.S.H.A** (Artificial Intelligence Super Helpful Assistant).

The assistant has **two core personalities** for the main character (inspired by a ninja / high-school archetype), plus **Karen**, **Komi**, and **Erika** as alternate characters.

- **Kasumi** (default) – calm, focused mentor that explains Linux clearly. You can ask **any question** here too—general knowledge, life advice, or casual chat—while keeping the calm ninja tone. With a connected LLM, Kasumi may use occasional **romanized Japanese** and light **anime / game / movie**-style metaphors (original phrasing, not quoted scripts).
- **Kiriko** – casual, energetic, and playful but still accurate. In this mode, **you can ask any question**—not just Linux—including general topics, life advice, hobbies, school, or casual chat. With a connected LLM, Kiriko may use **romanized Japanese** and playful pop-culture flavor the same way.

You can also switch to **Karen**, **Komi**, or **Erika**. **Karen** is inspired by [Miyuki Kobayakawa](https://ultimatepopculture.fandom.com/wiki/Miyuki_Kobayakawa) (You're Under Arrest): the brainy, polite, technical genius—punctual, shy, diligent, voice of reason. **Komi** is inspired by [Natsumi Tsujimoto](https://ultimatepopculture.fandom.com/wiki/Natsumi_Tsujimoto) (You're Under Arrest): outgoing, laid-back, fun-loving, and dependable when it matters. **Erika** is a warm, German-flavored healer-style persona who may use medical metaphors and light humor. All alternates can answer questions on **any topic** with full freedom.

Switch between Kasumi and Kiriko:

```text
Kiriko - transform
```

Switch to Karen, Komi, or Erika, or back to the main assistant (returns in **Kiriko** mode when using `… - Switch - Kiriko`). From Kasumi or Kiriko you can use **either** `Kasumi - Switch - …` or `Kiriko - Switch - …`:

```text
Kasumi - Switch - Karen    (activates Karen; Kiriko - Switch - Karen also works)
Karen - Switch - Kiriko    (returns to Kiriko mode)
Kasumi - Switch - Komi     (activates Komi; Kiriko - Switch - Komi also works)
Komi - Switch - Kiriko     (returns to Kiriko mode)
Karen - Switch - Komi      (Karen → Komi)
Komi - Switch - Karen      (Komi → Karen)
Kasumi - Switch - Erika    (activates Erika; Kiriko - Switch - Erika also works)
Erika - Switch - Kiriko    (returns to Kiriko mode)
Karen - Switch - Erika     (Karen → Erika)
Erika - Switch - Karen     (Erika → Karen)
Komi - Switch - Erika      (Komi → Erika)
Erika - Switch - Komi      (Erika → Komi)
```

Change response language:

```text
Aisha - ja    (Japanese)
Aisha - es    (Spanish)
Aisha - de    (German)
Aisha - ru    (Russian)
Aisha - en    (English, default)
```

For compatibility, `Jubei - transform`, `Jubei - Switch - …`, `Jubei - language - …`, `Karen - Switch - Jubei`, `Komi - Switch - Jubei`, and `Erika - Switch - Jubei` / `Erika - Switch - Kasumi` still work in the code, but the commands above are the current names.

**Open apps and links** – type:

```text
Open - Krita              (opens Krita if installed; otherwise shows how to install it)
Open - VLC                (opens VLC; installs it via apt if missing on Linux Mint)
Open - Oneko              (opens Oneko; installs it via apt if missing on Linux Mint)
Slice - Oneko             (stops a running Oneko)
Open - GNU                (opens GIMP; installs it via apt if missing)
Open - Ani-cli            (opens ani-cli in a new terminal; requires ani-cli installed separately)
Slice - Ani-cli           (stops ani-cli)
Open - Hollywood          (opens Hollywood in a new terminal; installs it via apt if missing)
Slice - Hollywood         (stops Hollywood)
Open - Manthey            (opens the Manthey Racing fan shop in your browser)
Open - 99 Luftballons     (opens the 99 Luftballons video in your browser)
```

**Easter eggs** – these use the **`Grello -`** prefix:

```text
Grello - Tempel      (plays Temple OS theme)
Grello - Tux         (shows Tux, the Linux mascot)
Grello - Young Girl  (plays *Young Girl A* by Pandora-P ft. Kasane Teto)
Grello - Young       (same song, short form)
Grello - Kino        (plays Kino - A pack of Cigarettes)
Grello - Slice       (stops any playing music started by the assistant)
Grello - Creator     (shows creator credits)
Grello - Mint        (opens the official Linux Mint website)
Grello - Cinnamon    (opens the Cinnamon themes website)
```

> Note: The assistant is loosely inspired by familiar character archetypes, but this project does **not** reproduce or distribute any copyrighted dialogue or story content. Characters here are for educational use.

> The CLI welcome may still say “Project Jubei”; the assistant personas in ninja and high-school modes are **Kasumi** and **Kiriko** under the **A.I.S.H.A** product name.

---

## 1. Features

- **Linux Mint helper for beginners**
  - Explains what Linux is doing in plain language.
  - Breaks down commands you paste into the chat.
  - Points out **dangerous commands** and suggests safer alternatives.

- **Two main modes (Kasumi / Kiriko)** plus **Karen**, **Komi**, and **Erika**
  - Default: **Kasumi** – serious mentor, step-by-step explanations. Any-topic Q&A is allowed while keeping the calm tone. (LLM: occasional Japanese + light pop-culture metaphors.)
  - Alternate: **Kiriko** – more casual and chatty; any-topic Q&A with a cheerful tone. (LLM: occasional Japanese + playful references.)
  - Switch with: `Kiriko - transform`.
  - **Karen** – brainy, polite, technical, punctual, shy, diligent. Switch with: `Kasumi - Switch - Karen` or `Kiriko - Switch - Karen`, `Karen - Switch - Kiriko`, `Karen - Switch - Komi`, or `Karen - Switch - Erika`.
  - **Komi** – outgoing, laid-back, fun-loving. Switch with: `Kasumi - Switch - Komi` or `Kiriko - Switch - Komi`, `Komi - Switch - Kiriko`, `Komi - Switch - Karen`, or `Komi - Switch - Erika`.
  - **Erika** – warm, reassuring, German-flavored; medical wit and metaphors. Switch with: `Kasumi - Switch - Erika` or `Kiriko - Switch - Erika`, `Erika - Switch - Kiriko`, `Erika - Switch - Karen`, or `Erika - Switch - Komi`.

- **Multi-language responses**
  - Japanese (ja), Spanish (es), German (de), Russian (ru), or English (en).
  - Use: `Aisha - ja`, `Aisha - es`, `Aisha - de`, `Aisha - ru`, or `Aisha - en`.

- **Open Krita / VLC / Oneko / GIMP / Ani-cli / Hollywood / Manthey / 99 Luftballons**
  - See the command list above. Manthey opens [Manthey Shop](https://www.manthey-shop.com/en/); 99 Luftballons opens the configured YouTube link.

- **Easter eggs**
  - `Grello - Tempel`, `Grello - Tux`, `Grello - Young` / `Grello - Young Girl`, `Grello - Kino`, `Grello - Slice` (stop music).
  - `CREATOR` (no prefix) also shows creator credits.

- **Internal API key**
  - Optional **JUBIE_API_KEY** so only you (or your apps) can use the assistant.

- **External LLM support**
  - With `OPENAI_API_KEY`, A.I.S.H.A uses a configurable model (`JUBIE_MODEL`, default `gpt-4o-mini`).
  - Without it, a simpler offline helper runs.

- **“Watching” what you do**
  - Paste recent terminal commands or describe your task; the assistant explains and suggests next steps.

---

## 2. Requirements

- **OS**: Linux Mint (or any Linux that has Python 3.9+).
- **Python**: 3.9 or later.
- **Python packages**: listed in `requirements.txt`.

For LLM-powered replies:

- An API key for a provider compatible with the `openai` Python client.
- Environment variable: `OPENAI_API_KEY`.

---

## 3. Installation (step-by-step)

All commands below are meant to be run in **your terminal** on Linux Mint.

1. **Go to your home directory (optional but recommended)**

   ```bash
   cd ~
   ```

2. **Move into this project folder**

   If you cloned or copied it as `Project Jubei` or renamed it (for example to `A.I.S.H.A`), use that folder name:

   ```bash
   cd "Project Jubei"
   ```

3. **(Recommended) Create a virtual environment**

   ```bash
   python3 -m venv .venv
   source .venv/bin/activate
   ```

   If `python3` is not found, try `python` instead.

4. **Install the Python dependencies**

   ```bash
   pip install --upgrade pip
   pip install -r requirements.txt
   ```

5. **(Optional) Create a `.env` file**

   In the project directory:

   ```bash
   nano .env
   ```

   Example contents:

   ```env
   # If you want A.I.S.H.A to use a powerful external model:
   OPENAI_API_KEY=your_openai_or_compatible_key_here

   # (Optional) Lock the assistant behind an internal API key:
   JUBIE_API_KEY=pick_a_secret_value_here

   # (Optional) Override default model name:
   JUBIE_MODEL=gpt-4o-mini
   ```

   Save and close (`Ctrl+O`, `Enter`, `Ctrl+X` in nano).

---

## 4. Running A.I.S.H.A (basic usage)

From inside the project directory (and with your virtual environment activated, if you created one):

```bash
python jubie_cli.py
```

On first run:

- If `JUBIE_API_KEY` is **not** set:
  - The app may **generate an internal API key** and show it to you.
  - You can add it to `.env` or your shell config later.
- If `JUBIE_API_KEY` **is** set:
  - The app will ask you to type the key.
  - Only users (or apps) that know this key can use the assistant.

You will see a welcome message with the current personality (default **Kasumi**), instructions for `Kiriko - transform`, and `exit` / `quit` to leave.

Examples:

- `What is Linux Mint and how is it different from Windows?`
- `I just ran: sudo apt update && sudo apt upgrade. What did I do?`
- `Explain: ls -la`

---

## 5. Switching personalities – `Kiriko - transform`

The main assistant has two modes:

- **Kasumi (default)** – calm, teacher-like, step-by-step mentoring; occasional ninja-style metaphors; any-topic Q&A in a disciplined tone. With an LLM, short **Japanese phrases** and light **anime / game / movie**-style comparisons may appear (tropes only, not quoted dialogue).
- **Kiriko** – casual, energetic, more emotional language; still technically correct. With an LLM, **Japanese phrases** and playful pop-culture flavor similarly.

Toggle with:

```text
Kiriko - transform
```

### Karen – `Kasumi/Kiriko - Switch - Karen` / `Karen - Switch - Kiriko`

**Karen** is inspired by [Miyuki Kobayakawa](https://ultimatepopculture.fandom.com/wiki/Miyuki_Kobayakawa) from *You're Under Arrest*. Calm, thoughtful, methodical, voice of reason; answers on **any topic**.

```text
Kasumi - Switch - Karen
Kiriko - Switch - Karen
Karen - Switch - Kiriko
Karen - Switch - Komi
Karen - Switch - Erika
```

> When Karen, Komi, or Erika is active, `Kiriko - transform` does nothing until you return with `Karen - Switch - Kiriko`, `Komi - Switch - Kiriko`, or `Erika - Switch - Kiriko`.

### Komi – `Kasumi/Kiriko - Switch - Komi` / `Komi - Switch - Kiriko`

**Komi** is inspired by [Natsumi Tsujimoto](https://ultimatepopculture.fandom.com/wiki/Natsumi_Tsujimoto) from *You're Under Arrest*. Outgoing, laid-back, fun-loving; answers on **any topic**.

```text
Kasumi - Switch - Komi
Kiriko - Switch - Komi
Komi - Switch - Kiriko
Komi - Switch - Karen
Komi - Switch - Erika
```

### Erika – `Kasumi/Kiriko - Switch - Erika` / `Erika - Switch - Kiriko`

**Erika** is a compassionate healer-style persona (German cultural flavor, medical wit—**not** real medical advice). Answers on **any topic**.

```text
Kasumi - Switch - Erika
Kiriko - Switch - Erika
Erika - Switch - Kiriko
Erika - Switch - Karen
Erika - Switch - Komi
```

### Changing language – `Aisha - XX`

```text
Aisha - ja    (Japanese)
Aisha - es    (Spanish)
Aisha - de    (German)
Aisha - ru    (Russian)
Aisha - en    (English, default)
```

*(Requires an LLM for full effect; offline mode replies stay simpler.)*

### Easter eggs (Grello)

| Command | What it does |
|---------|--------------|
| `Grello - Tempel` | Plays the Temple OS theme from YouTube |
| `Grello - Tux` | Shows Tux as ASCII art |
| `Grello - Young Girl` / `Grello - Young` | Plays *Young Girl A* from YouTube |
| `Grello - Kino` | Plays Kino - A pack of Cigarettes from YouTube |
| `Grello - Slice` | Stops music started via the assistant (mpv) |
| `Grello - Creator` | Creator credits |
| `Grello - Mint` | Opens the Linux Mint website |
| `Grello - Cinnamon` | Opens the Cinnamon themes website |

Music uses **mpv** if installed (audio-only); otherwise the browser opens. Use `Grello - Slice` to stop when using mpv.

---

## 6. How A.I.S.H.A “watches” what you do

For safety and privacy, A.I.S.H.A does **not** spy on your system by default. It only reacts to what **you paste or type**.

- After you run a command elsewhere, paste it here.
- Before risky operations, ask whether a command is safe.

---

## 7. Internal API key (`JUBIE_API_KEY`)

- If **not set**, first run may generate a key and print instructions.
- If **set**, `python jubie_cli.py` prompts for the key before continuing.

The HTTP API uses the same key via header `X-Jubie-Api-Key` or JSON field `jubie_api_key`.

---

## 8. Using an external LLM (optional)

Set `OPENAI_API_KEY` (and optionally `JUBIE_MODEL`) in `.env` or your environment, then run `python jubie_cli.py`. On errors or missing key, the offline helper is used.

---

## 9. Offline mode behavior

Without a working LLM, the assistant gives shorter, template-style help—especially for common commands like `ls`, `cd`, `apt`, etc.

---

## 10. Extending A.I.S.H.A

You can add personalities, shell integration, or new commands in the Python modules. Filename `jubie_cli.py` is the main CLI entry point.

---

## 11. HTTP API server (advanced)

```bash
python jubie_api.py
```

Default: **127.0.0.1:8000** (override with `JUBIE_API_PORT`).

### API key

If `JUBIE_API_KEY` is set, send it as:

- Header: `X-Jubie-Api-Key: YOUR_KEY_HERE`, or
- JSON: `"jubie_api_key": "YOUR_KEY_HERE"`

### `POST /chat`

- **`message`** (required): user text.
- **`personality`** (optional): `"ninja"`, `"schoolgirl"`, `"katherine"` or **`"karen"`**, `"komi"`, or **`"erika"`**.
- **`previous_personality`**: for stateless `Kiriko - transform` handling (legacy: `Jubei - transform`).
- **`language`**: `en`, `ja`, `es`, `de`, `ru`.

Example:

```bash
curl -X POST http://127.0.0.1:8000/chat \
  -H "Content-Type: application/json" \
  -H "X-Jubie-Api-Key: super_secret_value" \
  -d '{"message": "Explain: ls -la", "personality": "ninja"}'
```

After a transform, JSON may include `"personality": "Kasumi"` or `"Kiriko"` and matching `"mode"`.

Character switch examples:

```bash
-d '{"message": "Kasumi - Switch - Karen"}'
-d '{"message": "Karen - Switch - Kiriko"}'
-d '{"message": "Kiriko - Switch - Komi"}'
-d '{"message": "Komi - Switch - Kiriko"}'
-d '{"message": "Kasumi - Switch - Erika"}'
-d '{"message": "Erika - Switch - Kiriko"}'
-d '{"message": "Karen - Switch - Erika"}'
-d '{"message": "Erika - Switch - Komi"}'
```

Language change:

```bash
-d '{"message": "Aisha - ja"}'
```

---

## 12. Quick recap

```bash
cd "Project Jubei"    # or your renamed folder
python jubie_cli.py
```

```text
Kiriko - transform             (toggle Kasumi / Kiriko)
Kasumi - Switch - Karen        (switch to Karen; Kiriko - Switch - Karen also works)
Karen - Switch - Kiriko        (back to Kiriko)
Kasumi - Switch - Komi         (switch to Komi; Kiriko - Switch - Komi also works)
Komi - Switch - Kiriko         (back to Kiriko)
Kasumi - Switch - Erika        (switch to Erika; Kiriko - Switch - Erika also works)
Erika - Switch - Kiriko        (back to Kiriko)
Karen - Switch - Erika         (Karen → Erika)
Erika - Switch - Karen         (Erika → Karen)
Komi - Switch - Erika          (Komi → Erika)
Erika - Switch - Komi          (Erika → Komi)
Aisha - ja                     (language; same pattern for es, de, ru, en)
Open - Manthey
Open - 99 Luftballons
Grello - Slice
```

Optional: `python jubie_api.py` then `python jubie_desktop.py` (set `JUBIE_API_URL` / `JUBIE_API_KEY` as needed). The desktop **Switch character** button cycles **Karen → Komi → Erika → Kiriko → Karen → …** (from Kasumi it sends `Kasumi - Switch - Karen`). Place optional PNG avatars under `assets/` (e.g. `erika_greetings.png`).

Enjoy learning Linux Mint with **A.I.S.H.A**.
