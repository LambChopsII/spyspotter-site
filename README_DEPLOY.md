# Deploying spyspotter.app on GitHub Pages + Porkbun

## 1. Push to GitHub
1. Create a public GitHub repository (for example, `spyspotter-site`).
2. Unzip `spyspotter-website.zip` and push all files (`index.html`, `privacy-policy.html`, `terms.html`, `CNAME`, and `assets/`) to the `main` branch.
3. In the repository, go to **Settings -> Pages**:
   - **Source:** Deploy from a branch
   - **Branch:** `main` / `(root)` -> **Save**
   - **Custom domain:** `spyspotter.app` (loaded automatically from the `CNAME` file)

## 2. Add DNS Records in Porkbun
In Porkbun -> **Domain Management -> spyspotter.app -> DNS**, add these 5 records (keep your existing Proton Mail MX/TXT/DKIM records untouched!):

| Type | Host | Answer / Value |
| :--- | :--- | :--- |
| `A` | *(leave blank / root)* | `185.199.108.153` |
| `A` | *(leave blank / root)* | `185.199.109.153` |
| `A` | *(leave blank / root)* | `185.199.110.153` |
| `A` | *(leave blank / root)* | `185.199.111.153` |
| `CNAME` | `www` | `LambChopsII.github.io` |

*(If Porkbun has any default `ALIAS` or `A` parking record on the root domain, delete that parking record first so it doesn't conflict.)*

## 3. Enable HTTPS (Required for `.app` Domains)
Wait 5–15 minutes for DNS propagation, then return to GitHub **Settings -> Pages** and check **Enforce HTTPS**. Once the certificate provisions, verify:
- `https://spyspotter.app`
- `https://spyspotter.app/privacy-policy.html`
- `https://spyspotter.app/terms.html`
