# Logins

Sign in to every vendor one way, in one order, with each passkey and code in a known place. [catalog/logins.json](../catalog/logins.json) holds what each vendor offers. [templates/logins/](../templates/logins/README.md) turns it into your own sheet and board.

```mermaid
flowchart LR
  C[catalog/logins.json<br/>vendor facts] --> S[sheet.sh]
  Y[sites.json<br/>your sites] --> S
  T[status.json<br/>never in git] --> S
  S --> R[Your sheet<br/>private repo README]
  S --> B[board.html<br/>loads nothing]
  R -.-> H[Host not confirmed<br/>OpenCode Desktop App]
```

| Choice | Starter default | Why |
| --- | --- | --- |
| Sign-in order | GitHub, Apple, Microsoft, Google, then email and password | One order is one habit. Change `order` in `sites.json` |
| Identity providers | Their own passkey, never another provider | A provider reached through another one falls with it |
| Email | Apple, Microsoft and Google services use that company's account. All else uses one public address | The address that signs in to your password vault stays private |
| Hide My Email | Not on accounts you link | A relay address matches none of your other sign-ins, so a link fails or makes a second account |
| Codes | Apple Passwords. Microsoft accounts in Microsoft Authenticator, Google accounts in Google Authenticator | Change `codes` in `sites.json` |

## Wiring

| Host | Plugs in as | Source, read 2026-11-24 |
| --- | --- | --- |
| OpenCode Desktop App | No page read names this host. | [templates/logins](../templates/logins/README.md) |

## Where each secret lives

| Secret | Place | Source |
| --- | --- | --- |
| Passwords, passkeys, codes | Apple Passwords, synced by iCloud Keychain | [Passwords app](https://support.apple.com/en-us/120758), read 2026-11-22 |
| A code in Passwords | Edit the site's entry, choose Set Up Code, paste the setup key | [Verification codes](https://support.apple.com/guide/passwords/mchl873a6e72/mac), read 2026-11-22 |
| Your Apple Account passkey | Apple makes it for you. Signing in with it needs a device on iOS 17 or later. No Passwords entry to save | [Apple Account sign-in](https://account.apple.com/sign-in), seen 2026-12-06 |
| Passkeys made in Chrome | iCloud Keychain, once Chrome is allowed to use it | [Passkeys on iCloud Keychain](https://developer.chrome.com/blog/passkeys-on-icloud-keychain), read 2026-11-22 |
| Recovery codes | The site's Passwords entry, plus one printed copy per identity provider | Print it: it is the way in when the vault is locked |
| One entry per site | Give the password entry exactly the passkey entry's user name, capitals included: the two join. A Sign in with Apple entry stays apart and holds no code | [WWDC24 session 10125](https://developer.apple.com/videos/play/wwdc2024/10125/), read 2026-12-05. Seen in the Passwords app, 2026-11-22 |

Six steps for one account: [Logins: six steps and the catalog](detail/logins.md). Traps: [Logins traps](detail/logins-traps.md).
