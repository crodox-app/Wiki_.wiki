# GitHub Integration

Crodox connects to your GitHub Enterprise account to access repositories for parsing.

---

## Linking Your Account

1. Go to the **Github** tab
2. Click **Re-link GitHub**
3. Sign in to GitHub Enterprise with your credentials
4. Click **Authorize** to grant the Crodox-DEV app access

After authorization, the page shows:
- **Connected as** — your GitHub username
- **GitHub account linked** — confirmation in green

---

## Permissions

The Crodox-DEV GitHub App requests the following permissions:

| Permission | Purpose |
|------------|---------|
| Verify identity | Confirms your GitHub account |
| Know accessible resources | Determines which repositories you can use |
| Act on your behalf | Creates branches and pull requests for [Bubbles](App-Bubbles) slicing |

---

## Changing Repository Access

To change which repositories Crodox can access:

1. Click **Change repository access (re-install GitHub App)**
2. Follow the GitHub prompts to update installation settings

---

## Re-linking

If your token expires or you need to switch accounts:

1. Click **Re-link GitHub**
2. Sign in again and authorize

---

> **See also:** [Getting Started](Getting-Started) — Full setup walkthrough · [Bubbles](App-Bubbles) — Parse repositories
