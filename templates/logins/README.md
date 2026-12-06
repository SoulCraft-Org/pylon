# 🧰 Logins starter

Your own logins sheet and board from the vendor catalog [catalog/logins.json](../../catalog/logins.json). Bash and jq only. Guide: [guides/logins.md](../../guides/logins.md).

```mermaid
flowchart LR
  A["1 📁 Private repo<br/>copy this folder"] --> B["2 🔄 sync.sh<br/>vendor/ + PIN"] --> C["3 📝 sites.json"] --> D["4 🚫 status.json"] --> E["5 📊 sheet.sh --write<br/>README"] --> F["6 🗂️ board.html<br/>pick board.json"]
```

| Step | Do |
| --- | --- |
| 1 📁 | Make a private repository. Copy this folder into it, with its `.gitignore` |
| 2 🔄 | Run `bash sync.sh`. It copies the catalog, `sheet.sh` and `board.html` at one Pylon commit into `vendor/`, and writes that commit to `vendor/PIN` |
| 3 📝 | Copy `sites.example.json` to `sites.json`: one row per account, with the catalog id as `vendor` |
| 4 🚫 | Copy `status.example.json` to `status.json`, which stays on your machine. Replace its fake rows with one row per site id |
| 5 📊 | Put one `<!-- sheet:start -->` line, then one `<!-- sheet:end -->` line, in your README. Run the sheet. Markers missing, repeated or reversed: `--write` changes nothing and exits 2 |
| 6 🗂️ | Build `board.json`. Open `board.html` in a browser and pick `board.json` |

```bash
bash sync.sh
bash sheet.sh vendor/logins.json sites.json --write README.md
bash sheet.sh vendor/logins.json sites.json --json status.json > board.json
```

What each mark means, with counts: [the catalog](../../guides/detail/logins.md#-the-catalog).

## 📁 Files

✅ in git · 🔒 in git, private repo only · 🚫 never

| File | Holds | Git |
| --- | --- | :-: |
| `sheet.sh`, `board.html` | The sheet and the board | ✅ |
| `sync.sh` | Copies the catalog, the sheet and the board, and pins them | ✅ |
| `vendor/logins.json`, `vendor/PIN` | The catalog copy, and `owner/repo@sha` of its commit | ✅ |
| `vendor/sheet.sh`, `vendor/board.html` | That commit's copies of the two tools, to compare with yours | ✅ |
| `sites.example.json`, `status.example.json` | 7 fake example sites and their fake progress | ✅ |
| `sites.json` | Your order, your code apps, one row per site | 🔒 |
| `status.json` | How far each account is | 🚫 |
| `board.json` | The board's input, built from both | 🚫 |
| `.gitignore` | Keeps `status.json`, `board.json` and `local/` out | ✅ |

## 📝 sites.json

| Key | Holds |
| --- | --- |
| `order` | Sign-in methods, in the order you prefer |
| `codes` | The app for codes: `default`, then one per identity family (`apple`, `google`, `microsoft`) |
| `sites[]` | `id`, `vendor` (a catalog id) and `stage`. Optional `name`, `codes`, `email` and `top` override one site, so two accounts at one vendor stay apart |

## 🚫 status.json

`rows` holds one entry per site `id`. `status.example.json` has all 7 example sites.

| Key | Values |
| --- | --- |
| `login_method` | The method the account uses now |
| `email_ok` | `yes`, `no` or `na` |
| `passkey` | `passwords`, `elsewhere`, `none`, `na` or `unknown` |
| `codes_app` | `passwords`, `microsoft-authenticator`, `google-authenticator`, `none` or `na` |
| `recovery` | `passwords`, `printed`, `missing`, `na` or `unknown` |
| `links` | Sign-in methods linked to the account |
| `tested` | The date of the last private-window sign-in, or `null` |

🟢 A site is green when every check that applies passes: top sign-in, email, passkey, codes, recovery and tested.
