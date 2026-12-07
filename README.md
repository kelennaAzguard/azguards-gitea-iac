# Azguards Gitea infrastructure

Ansible-only configuration for the existing Ubuntu VPS `38.247.151.233`. This project is separate from application repositories and from `sip-and-throw-iac`. It does not use Terraform. Jenkins and application deployments remain separate.

## Current design

- Gitea Open Source `1.27.3` and PostgreSQL `16.10` in Docker Compose.
- Apache reverse proxy on HTTPS at `git.azguardstech.com`; Certbot obtains a hostname certificate and renews it automatically. The proxied Cloudflare A record must target `38.247.151.233`; after the origin certificate is installed, Cloudflare should use Full (strict) TLS mode.
- Git clone and push use HTTPS on port `443` through Cloudflare. Gitea SSH is disabled because the standard Cloudflare proxy does not carry SSH on port `2222`. Cloudflare's upload-size limit depends on the account plan, so test a large repository and LFS transfer before a bulk migration.
- The administrator contact and configured future sender are `kelenna.f@azguardstech.com`. Gitea email delivery remains disabled until valid SMTP settings are available; the sender address alone cannot deliver messages.
- Backups are deferred for the initial Gitea setup (`gitea_backup_enabled: false`). Configure and restore-test an off-site backup before moving production repositories.
- The prepared Restic backup flow stops the Gitea app, creates a PostgreSQL dump, snapshots Gitea data/config, resumes Gitea, and prunes old snapshots. It can use a dedicated private AWS S3 bucket; use a bucket-scoped IAM identity, not SES SMTP credentials.

## Prepare the local Ansible controller

Use Ubuntu/WSL. From this project directory:

```bash
ansible-galaxy collection install -r requirements.yml
mkdir -p ~/.ssh
cp -n /mnt/c/Users/PC/.ssh/gitea-vps ~/.ssh/gitea-vps
chmod 600 ~/.ssh/gitea-vps
```

If the Windows username is not `PC`, adjust the source key path. The inventory and key are dedicated to the existing VPS; no Terraform is involved.

## Configure variables and secrets

`ansible/vars.yml` has the admin contact and backups disabled for now. AWS bucket details and backup credentials are not required for the initial Gitea deployment.

Create the local Ansible Vault file. Replace the three Gitea secret placeholders with strong unique values. Backup secrets can be added later when a destination is selected. Encrypt the file before use:

```bash
cp ansible/vault.yml.example ansible/vault.yml
nano ansible/vault.yml
ansible-vault encrypt ansible/vault.yml
```

Keep `ansible/vault.yml` out of Git. Store its vault password in the approved team password manager. No SMTP credentials are required while Gitea mail is disabled. When valid SES SMTP settings are available, they can be added to the encrypted Ansible Vault and mail delivery enabled without changing the sender address.

## Preview and apply

From the project root, preview first:

```bash
ansible-playbook -i ansible/inventory.ini ansible/site.yml --private-key ~/.ssh/gitea-vps --ask-become-pass --ask-vault-pass --check --diff
```

Review the plan. Apply with the same command after removing `--check --diff`:

```bash
ansible-playbook -i ansible/inventory.ini ansible/site.yml --private-key ~/.ssh/gitea-vps --ask-become-pass --ask-vault-pass
```

The become prompt is the `administrator` sudo password; the vault prompt is a separate password. The playbook opens the required host firewall ports through UFW but does not change UFW's default policy or the VPS provider firewall. Ensure the provider firewall allows TCP `22`, `80`, and `443` before applying.

## Gitea administrator and validation

After the first apply, create the site administrator using the Gitea CLI. Use a shared Azguards admin address if available; the mailer remains disabled until a later SES setup.

```bash
ssh -i ~/.ssh/gitea-vps administrator@38.247.151.233
sudo docker exec -it -u git gitea gitea admin user create --username <admin-user> --password '<new-unique-password>' --email <admin-contact-address> --admin
```

Open `https://git.azguardstech.com`, log in, and create the destination organization and migration account. Create a short-lived Gitea token for API and Git-over-HTTPS access. Verify HTTPS cloning and pushing through Cloudflare on port 443.

## Backups

To add backups later, select an off-site destination, configure its credentials in Ansible Vault, set `gitea_backup_enabled: true`, and apply Ansible again. Then confirm a backup exists at the destination and complete a restore rehearsal on an isolated host before migrating production repositories. Inspect logs with `journalctl -u gitea-backup.service`.

Do not migrate production repositories until a backup and restore have both succeeded. Keep GitHub available as the rollback source during the cutover period.
