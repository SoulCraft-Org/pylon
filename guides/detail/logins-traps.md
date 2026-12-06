# Logins: traps

What goes wrong when you move accounts. The steps are in [Logins: six steps and the catalog](logins.md). The order is in [Logins](../logins.md).

| Trap | What happens | Source |
| --- | --- | --- |
| Moving codes out of Google Authenticator | Its export QR code holds every secret at once. Re-enrol each site instead | [Google Authenticator](https://support.google.com/accounts/answer/1066447), read 2026-11-22 |
| A new authenticator | On many sites it replaces the old one at once | Save recovery codes first (step 1) |
| Adding an email to an Apple Account | Every extra email and phone number on file signs in to it | [Apple Account email addresses](https://support.apple.com/en-us/102529), read 2026-12-05 |
| Social sign-in at DigitalOcean | Its 2FA covers password sign-ins only; with Google or GitHub, 2FA lives at that provider | [DigitalOcean 2FA](https://docs.digitalocean.com/platform/accounts/2fa/), read 2026-11-22 |
| Changing the email at Cloudflare | It unlinks Apple; signing in with Apple again makes a new account | [Cloudflare login](https://developers.cloudflare.com/fundamentals/user-profiles/login/), read 2026-11-22 |
| Together AI | Sign in only with the provider you signed up with; the email cannot be changed directly | [Together AI sign-in](https://api.together.ai/signin), read 2026-11-22 |
| Docker CLI with 2FA on | A password sign-in fails. Use a personal access token | [Docker 2FA](https://docs.docker.com/security/authentication/2fa/), read 2026-12-05 |
| Docker's recovery code | There is one. It works once, signs you in and turns 2FA off | [Recover your Docker account](https://docs.docker.com/security/2fa/recover-hub-account/), read 2026-12-05 |
| Closing a stray DigitalOcean account | First delete or hand over each team you solely own that has other members | [Deactivate an account](https://docs.digitalocean.com/platform/accounts/deactivate/), read 2026-12-05 |
| A social button on a site you have not used | DigitalOcean, Vast.ai and NVIDIA make a new account at once, with no question. Sign in the way you signed up | Seen 2026-11-22 |
| A second provider at NVIDIA | Apple or Google under another email makes a second, empty account; its settings can only unlink | [NVIDIA security settings](https://profile.nvgs.nvidia.com/security), seen 2026-11-22 |
| Extra accounts for more free use | NVIDIA's terms forbid using it "to avoid incurring fees or exceeding use limits or quotas" | [NVIDIA Technology Access Terms](https://developer.nvidia.com/legal/terms) 5(n), read 2026-11-22 |
| An authenticator the vendor no longer lists | The app still shows the account and its codes, but the vendor dropped the pairing, so the codes fail | Trust the vendor's list. Microsoft "Ways to prove who you are", seen 2026-12-05 |
| An email you cannot change yourself | LM Studio (while Google is linked), OpenRouter and Comfy have no setting. Ask support from the address on file | `email_change: false` in the catalog, seen 2026-12-06 |
| Testing in the same browser profile | The session cookie signs you in, so the test proves nothing | Use a private window (step 6) |

Every vendor's own trap is in the `trap` column of [catalog/logins.json](../../catalog/logins.json).
