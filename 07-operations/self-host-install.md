# Self-host install (release zip)

## Summary

Install Birkly on **your own server or local PHP** using the **official CMS release zip** from GitHub (not Composer). Official plugins are **not** bundled — install them from **Plugins → Hub** after onboarding. Support for blockers: **hello@birkly.io**.

## Beginner

### What you need

- **PHP** **8.1+** to run Birkly; **PHP 8.3** with the **latest security patch** is recommended for any install on the internet (see [PHP runtime security](php-runtime-security.md))
- A **web server** (Apache/Nginx) or the included `./start-server.sh` for local trials
- Writable folders: `content/`, `media/`, `users/`, `settings/`, `logs/` (`data/` is created automatically on first run)

### Steps

1. **Download** the release zip for the tagged version you are using (GitHub → Releases, or a secure link from your team).
2. **Extract** so `admin/`, `api/`, `core/`, and **`0_START-HERE.html`** sit in the **same folder** (not nested twice).
3. Open **`0_START-HERE.html`** in a browser. Confirm the folder check passes.
4. Choose **local** or **server** path, then **Start setup** → admin onboarding.
5. Pick **admin UI language** during onboarding (separate from site language — see [Admin language vs site language](../01-admin/admin-language-vs-site-language.md)).
6. In **Settings → Site delivery → Hosting URLs**, set **CMS URL** (and public site URL if you use `project/`).
7. Configure **Connections** (SMTP) and send a test email before User signup flows.
8. Install official plugins from **Plugins → Hub** (for example User Management, Commerce, Automation, or Events as needed).

### Locked out of the admin {#locked-out-of-the-admin}

If you cannot sign in to the admin:

1. If an email connection is set up, use **Forgot password?** on the admin login page. It sends a short-lived reset link to CMS accounts only.
2. If email is not set up (or the reset link does not help), run the CLI reset from the Birkly root (see [Security](security.md)): `BIRKLY_RESET_PASSWORD='your-new-password' php scripts/reset-admin-password.php --email=you@example.com`. Without the env variable in a terminal, the script prompts for the new password.
3. If **no** admin account exists yet, create one with `BIRKLY_ADMIN_PASSWORD='your-new-password' php scripts/create-default-user.php`. That script creates a default admin only when no admin exists; it does not overwrite an existing user.

### Plugins

The zip ships an empty `plugins/` folder. Do not copy unofficial plugin trees into the CMS repo — use Hub install/upgrade. See [Official plugins](../06-plugin-economy/official-plugins.md).

## Advanced Users

- **Docker:** [Hosting on Dokploy](dokploy-hosting.md) and root `docker-compose.yml` in the release.
- **Updates:** [Updates](../06-extensibility/updates.md) — self-host instances do not use removed legacy `api/update.php`; use Hub + documented upgrade path.
- **Backup:** [Backup and restore](backup-and-restore.md) before upgrades.
- **PHP security patches:** [PHP runtime security](php-runtime-security.md) — upgrade PHP on the host or rebuild Docker; Hub/CMS updates alone are not enough.

## Related

- [Getting started](../00-overview/getting-started.md)
- [PHP runtime security](php-runtime-security.md)
- [Deployment](deployment.md)
- [Troubleshooting](troubleshooting.md)
- [Known issues](../00-overview/known-issues.md)