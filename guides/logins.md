# 🔐 Logins

One sign-in order for every vendor. Every passkey and code in a known place.

```mermaid
flowchart LR
  C["📚 catalog/logins.json<br/>vendor facts"] --> S(["sheet.sh"])
  Y["📝 sites.json<br/>your sites · order"] --> S
  T["🚫 status.json<br/>your progress"] --> S
  S --> R["📊 sheet<br/>your private README"]
  S --> B["🗂️ board.html<br/>loads nothing"]
```

🚫 = never in git · 🧰 [Starter](../templates/logins/README.md) · 🪜 [Six steps and the catalog](detail/logins.md) · ⚠️ [Traps](detail/logins-traps.md)

## 🧭 Starter defaults

| Choice | Default | Why |
| --- | --- | --- |
| ① Sign-in order | 🐙 GitHub → 🍎 Apple → 🪟 Microsoft → 🔎 Google → ✉️ email + password | One order is one habit. Change `order` in `sites.json` |
| 🏛️ Identity providers | Their own passkey, never another provider | A provider reached through another one falls with it |
| ✉️ Email | 🍎 🪟 🔎 services: that company's account. All else: one public address | The address that signs in to your password vault stays private |
| 🙈 Hide My Email | Not on accounts you link | A relay address matches no other sign-in, so a link fails or makes a second account |
| 🔢 Codes | 🔐 Apple Passwords. 🪟 accounts: Microsoft Authenticator. 🔎 accounts: Google Authenticator | Change `codes` in `sites.json` |

## 🔑 Where each secret lives

| Secret | Place | Source |
| --- | --- | --- |
| 🔑 Passwords, passkeys, codes | 🔐 Apple Passwords, synced by iCloud Keychain | [Passwords app](https://support.apple.com/en-us/120758), read 2026-11-22 |
| 🔢 A code in Passwords | Edit the site's entry → Set Up Code → paste the setup key | [Verification codes](https://support.apple.com/guide/passwords/mchl873a6e72/mac), read 2026-11-22 |
| 🍎 Your Apple Account passkey | Apple makes it. Signing in with it needs a device on iOS 17 or later. No Passwords entry to save | [Apple Account sign-in](https://account.apple.com/sign-in), seen 2026-12-06 |
| 🌐 Passkeys made in Chrome | iCloud Keychain, once Chrome may use it | [Passkeys on iCloud Keychain](https://developer.chrome.com/blog/passkeys-on-icloud-keychain), read 2026-11-22 |
| 🧾 Recovery codes | The site's Passwords entry + 1 printed copy per identity provider | Print it: the way in when the vault is locked |
| 1️⃣ One entry per site | Give the password entry the passkey entry's exact user name, capitals included: the two join. A Sign in with Apple entry stays apart and holds no code | [WWDC24 session 10125](https://developer.apple.com/videos/play/wwdc2024/10125/), read 2026-12-05. Seen in the Passwords app, 2026-11-22 |
