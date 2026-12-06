# 🪜 Logins: six steps and the catalog

Order and secrets: [Logins](../logins.md) · ⚠️ [Traps](logins-traps.md)

## One account, six steps

```mermaid
flowchart LR
  O["🟢 Keep a signed-in tab open"] --> R["1 🧾 Recovery codes"] --> E["2 ✉️ Email"] --> P["3 🔑 Passkey"] --> C["4 🔢 Codes"] --> L["5 🔗 Link"] --> T["6 🧪 Test"]
```

| Step | Rule |
| --- | --- |
| 1 🧾 Recovery codes | Save new codes before you change anything |
| 2 ✉️ Email | Set the email before you link Apple: some vendors unlink Apple when the email changes |
| 3 🔑 Passkey | Add it, then check that Passwords offers it at the next sign-in |
| 4 🔢 Codes | Enrol the code in the right app, then confirm it with a fresh code |
| 5 🔗 Link | Link from account settings, never by a fresh sign-in through a second provider |
| 6 🧪 Test | Sign out, then sign in with the new method in a private window |

🏛️ Harden identity providers first: every vendor reached through one inherits its security. ✂️ Remove an old factor only after all six steps pass.

## 🔗 See what each provider links

Check after step 5, and again before you remove an old factor.

| Provider | Where | Source |
| --- | --- | --- |
| 🍎 Apple | Settings or System Settings → your name → Sign in with Apple | [Sign in with Apple apps](https://support.apple.com/en-us/102571), read 2026-12-05 |
| 🔎 Google | Google Account → Third-party connections → Manage linked apps | [Linked apps](https://support.google.com/accounts/answer/13533235), read 2026-12-05 |
| 🪟 Microsoft | Privacy → Apps and services that can access your data | [Privacy settings](https://support.microsoft.com/en-us/office/security-privacy/where-can-i-find-privacy-settings-in-microsoft-products), read 2026-12-05 |

## 📚 The catalog

| Rows | ✅ Verified | 🔑 Passkey offered | 🐙 Social sign-in only |
| --: | --: | --: | --: |
| 66 | 58 | 14 | 8 |

How a field becomes a mark in the sheet, with rows per value:

| Field → column | Stated | ❔ `null` → `?` |
| --- | --- | --: |
| `passkey` → Passkey | `signin` 🔑 sign-in 5 · `both` 🔑 both 6 · `2fa` 🔑 2FA 3 · `no` · 0 | 52 |
| `link` → Link | `settings` 🔗 3 · `email-match` 🔗 email 6 · `no` ✖️ 2 | 55 |
| `email_change` → Email change | `true` ✅ 16 · `false` ✖️ 7 | 43 |

Counts are from `catalog/logins.json`, counted on 2026-12-06. `null` means the vendor's own pages did not say. Fill one in through [CONTRIBUTING.md](../../CONTRIBUTING.md) or the Sign-in facts issue form.

## Commands

| Command | Prints |
| --- | --- |
| `bash templates/logins/sheet.sh catalog/logins.json sites.json` | 📊 The sheet, a Markdown table |
| `bash templates/logins/sheet.sh catalog/logins.json sites.json --json status.json` | 🗂️ One row per site with its checks, for the board |
