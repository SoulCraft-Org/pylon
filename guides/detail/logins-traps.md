# Logins: traps

What goes wrong when you move accounts. The steps are in [Logins: six steps and the catalog](logins.md). The order is in [Logins](../logins.md).

| Trap | What happens | Source |
| --- | --- | --- |
| Moving codes out of Google Authenticator | Its export QR code holds every secret at once. Re-enrol each site instead | [Google Authenticator](https://support.google.com/accounts/answer/1066447), read 2026-11-22 |
| A new authenticator | On many sites it replaces the old one at once | Save recovery codes first (step 1) |
| Adding an email to an Apple Account | Every extra email and phone number on file signs in to it | [Apple Account email addresses](https://support.apple.com/en-us/102529), read 2026-12-05 |
| A passkey and a password that will not join in Passwords | A rename that changes only capitals does not take: rename to another name, then to the match. A subdomain passkey joins the main-domain password | Seen in the Passwords app, 2026-11-22 |
| Renaming a passkey entry | The passkey keeps working | Seen in the Passwords app, 2026-11-22 |
| Passkey user names | GitHub saves its passkey under the user name with its capitals. Cloudflare saves a security-key passkey under a long id, so it lands on its own entry | Seen in the Passwords app, 2026-11-22 |
| Social sign-in at DigitalOcean | Its 2FA covers password sign-ins only; with Google or GitHub, 2FA lives at that provider | [DigitalOcean 2FA](https://docs.digitalocean.com/platform/accounts/2fa/), read 2026-11-22 |
| Changing the email at Cloudflare | It unlinks Apple; signing in with Apple again makes a new account | [Cloudflare login](https://developers.cloudflare.com/fundamentals/user-profiles/login/), read 2026-11-22 |
| Together AI | Sign in only with the provider you signed up with; the email cannot be changed directly | [Together AI sign-in](https://api.together.ai/signin), read 2026-11-22 |
| Docker CLI with 2FA on | A password sign-in fails. Use a personal access token | [Docker 2FA](https://docs.docker.com/security/authentication/2fa/), read 2026-12-05 |
| Docker's recovery code | There is one. It works once, signs you in and turns 2FA off | [Recover your Docker account](https://docs.docker.com/security/2fa/recover-hub-account/), read 2026-12-05 |
| Closing a stray DigitalOcean account | First delete or hand over each team you solely own that has other members | [Deactivate an account](https://docs.digitalocean.com/platform/accounts/deactivate/), read 2026-12-05 |
| Groq sign-up with an outlook.com address | Refused, also through GitHub when the GitHub email is at outlook.com | Seen on console.groq.com, 2026-11-22 |
| Linking Google at LM Studio | The account email can no longer be changed | Seen in LM Studio account settings, 2026-11-22 |
| A social button on a site you have not used | DigitalOcean, Vast.ai and NVIDIA make a new account at once, with no question. Sign in the way you signed up | Seen 2026-11-22 |
| A second provider at NVIDIA | Apple or Google under another email makes a second, empty account; its settings can only unlink | [NVIDIA security settings](https://profile.nvgs.nvidia.com/security), seen 2026-11-22 |
| Extra accounts for more free use | NVIDIA's terms forbid using it "to avoid incurring fees or exceeding use limits or quotas" | [NVIDIA Technology Access Terms](https://developer.nvidia.com/legal/terms) 5(n), read 2026-11-22 |
| Testing in the same browser profile | The session cookie signs you in, so the test proves nothing | Use a private window (step 6) |

Every vendor's own trap is in the `trap` column of [catalog/logins.json](../../catalog/logins.json).
