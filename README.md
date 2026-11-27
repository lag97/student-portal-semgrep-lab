# Northstar Student Portal

A full-stack student portal prototype based on the Lab 1 ASVS requirements and Lab 2 STRIDE boundaries. It uses Node.js built-ins and SQLite, so it has no npm dependencies.

## Included

- Student, lecturer and administrator accounts with scrypt password hashes.
- Authenticator-app TOTP MFA; first sign-in requires enrollment.
- Login throttling and generic credential errors.
- Opaque, expiring, HttpOnly/SameSite sessions; CSRF tokens on state-changing requests.
- Course/grade queries restricted by enrollment and lecturer ownership.
- Messages restricted to course participants and rendered as text.
- Profile edits limited to the signed-in user's phone and address.
- PDF assignment submissions with size and file-signature checks, ClamAV scanning, private storage, and authorized downloads.
- SQLite audit events for sign-in, profile changes, messages and submissions.
- Kali Linux systemd and Nginx templates in deploy/.

This is a coursework deployment starter. Before using real student records, have the university review identity integration, account recovery, retention/backup policy, monitoring, network exposure, and privacy requirements. The prototype does not include a third-party CAPTCHA or university identity-provider integration.

## Run locally on Windows

1. Install Node.js 22.13 or later.
2. From this folder, start the app:

   ~~~powershell
   node server.js
   ~~~

3. Open http://localhost:3000.

A local .env is present for this workspace. It contains a generated MFA encryption key and sets AV_SCAN=off for local development only. Local uploads therefore do not receive an antivirus scan. Keep the server on localhost and use sample data.

### Create accounts and sample course data

Run these commands in a second PowerShell window from this folder. Quote the full name as one argument. The password is entered at a hidden interactive prompt and must be at least 12 characters.

~~~powershell
node server.js user-add lecturer lecturer@northstar.edu "Dr Nurul Huda"
node server.js user-add student aina@northstar.edu "Aina Rahman" S2403816
node server.js course-add ASS302 "Secure Software Engineering" lecturer@northstar.edu
node server.js enroll aina@northstar.edu ASS302 A- 88.4 96
node server.js assignment-add ASS302 "Threat Model Report" 2026-11-19
~~~

Each account must enroll an authenticator app at first sign-in. The setup key is shown once; add it to an authenticator app, then enter its current six-digit code. Save the key only in the authenticator app.

## Move it to Kali Linux in VMware

The configured VM is available at http://192.168.153.132/ from the VMware host network. Its local HTTP Nginx site permits 192.168.153.0/24 only. This lab setup is not configured for internet exposure or real student data.

### 1. Prepare the VM

Use a Kali Linux VM with Node.js 22.13 or later. Kali is a rolling-release distribution; take VMware snapshots before major system upgrades and keep tested backups. Check the Node.js version with node --version; install from Kali packages if the version meets the requirement, or use the official Node.js Linux binaries. Give the VM a stable address. In VMware, use Bridged networking to reach the VM from your LAN, or NAT with a host port-forward for local access. Keep SSH restricted to your host/LAN.

Install the web server and malware scanner:

~~~bash
sudo apt update
sudo apt install -y nginx certbot clamav clamav-daemon clamav-freshclam
sudo systemctl enable --now clamav-freshclam clamav-daemon
sudo clamdscan --ping 3
~~~

Wait for ClamAV definitions to finish updating. The app rejects submissions if its scanner is missing or unavailable.

### 2. Copy the project

Copy the project source to /opt/northstar (for example with scp -r from Windows, or clone your private Git repository). Do not copy node_modules; this project has no dependencies. Copy the local SQLite database and uploads only if you intentionally want to migrate existing data.

~~~bash
sudo adduser --system --group --home /opt/northstar northstar
sudo chown -R northstar:northstar /opt/northstar
sudo install -d -o northstar -g clamav -m 0750 /var/lib/northstar /var/lib/northstar/uploads
sudo usermod -aG clamav northstar
~~~

The production database and private PDFs live under /var/lib/northstar, outside the served public/ folder.

### 3. Configure production secrets

Create /opt/northstar/.env with mode 0600. Generate a fresh key with openssl rand -hex 32 and set:

~~~dotenv
PORT=3000
HOST=127.0.0.1
DATA_DIR=/var/lib/northstar
UPLOAD_DIR=/var/lib/northstar/uploads
TOTP_ENCRYPTION_KEY=<64 hex characters from openssl>
NODE_ENV=production
COOKIE_SECURE=1
TRUST_PROXY=1
AV_SCAN=required
~~~

Keep this key private and include it in encrypted backups. Losing it makes enrolled MFA secrets unreadable. If migrating an existing database, preserve its original key. Set permissions:

~~~bash
sudo chown northstar:northstar /opt/northstar/.env
sudo chmod 600 /opt/northstar/.env
~~~

### 4. Start the service

Install the supplied unit and start the app:

~~~bash
sudo cp /opt/northstar/deploy/northstar.service /etc/systemd/system/
sudo systemctl daemon-reload
sudo systemctl enable --now northstar
sudo systemctl status northstar
sudo journalctl -u northstar -f
~~~

The service binds only to 127.0.0.1; public traffic should reach it through Nginx over HTTPS.

### 5. Configure HTTPS

Replace portal.example.edu and the certificate paths in deploy/nginx-site.conf with your DNS name. Point DNS to the VM/reverse proxy and obtain a certificate before enabling the TLS Nginx file. For example, stop Nginx briefly and use Certbot standalone: sudo systemctl stop nginx; sudo certbot certonly --standalone -d portal.example.edu; sudo systemctl start nginx. Then install the Nginx site:

~~~bash
sudo cp /opt/northstar/deploy/nginx-site.conf /etc/nginx/sites-available/northstar
sudo ln -s /etc/nginx/sites-available/northstar /etc/nginx/sites-enabled/northstar
sudo nginx -t
sudo systemctl reload nginx
~~~

Use a trusted TLS certificate for real accounts. For a private lab VM without DNS, install deploy/nginx-local-http.conf, set COOKIE_SECURE=0, keep AV_SCAN=required, and restrict port 80 to the VMware host-only/LAN network. Do not expose that configuration to the internet. The supplied production Nginx file intentionally redirects HTTP to HTTPS.

### 6. Add university users and course data

No accounts or university records are preloaded. Create the first administrator from /opt/northstar. Replace the example email/name with your own; the password is entered at a hidden terminal prompt.

~~~bash
cd /opt/northstar
sudo -u northstar node server.js user-add admin portal-admin@your-university.edu "Portal Administrator"
~~~

Then add lecturer accounts, students, courses, enrollments and assignments. For example:

~~~bash
sudo -u northstar node server.js user-add lecturer lecturer@your-university.edu "Dr Nurul Huda"
sudo -u northstar node server.js user-add student student@your-university.edu "Student Name" S2400001
sudo -u northstar node server.js course-add ASS302 "Secure Software Engineering" lecturer@your-university.edu
sudo -u northstar node server.js enroll student@your-university.edu ASS302 A- 88.4 96
sudo -u northstar node server.js assignment-add ASS302 "Threat Model Report" 2026-11-19
~~~

Each account enrolls an authenticator app at first login. The VM login page is http://192.168.153.132/ from the allowed VMware subnet.
### Data migration and backups

Stop the app before copying a live SQLite database. Transfer /var/lib/northstar as a unit so the database and private uploads stay together. Keep the matching TOTP_ENCRYPTION_KEY separately in encrypted backup storage. Test restore procedures before relying on the VM as the only copy.

## Scope notes

- The user and course data are empty until provisioned with the CLI.
- Assignment uploads currently accept PDF only, up to 10 MiB; the server checks the PDF signature and requires a clean ClamAV scan.
- The local .env is development-only and excluded from Git. Never copy AV_SCAN=off or COOKIE_SECURE=0 into an internet-facing deployment.
- The UI is responsive and served by the app. Open the app at http://localhost:3000 locally; do not open the old demo file directly.

## Lab 7: GitHub Actions SAST automation

The workflow in `.github/workflows/semgrep.yml` runs Semgrep on pushes and pull requests targeting `main`, then uploads `semgrep-results.json` as a workflow artifact. The scan runs against this Node.js project; the Flask/MySQL example in the lab handout does not describe this application.

To publish the project, create a GitHub repository named `student-portal-semgrep-lab` and do not initialize it with a README. From this project directory, initialize Git and push the `main` branch:

~~~bash
git init
git config user.name "Your Name"
git config user.email "your_email@example.com"
git add .
git status --short
git commit -m "Initial commit - secure student portal application"
git branch -M main
git remote add origin git@github.com:YOUR_USERNAME/student-portal-semgrep-lab.git
git push -u origin main
~~~

Replace the name, email, and GitHub username. Configure an SSH key with GitHub before pushing, or use GitHub CLI authentication. Never put a personal access token in the remote URL or commit it to the repository. Confirm `git status --short` does not list `.env`, `data/`, or `private_uploads/` before committing.

After the push, open the repository's **Actions** tab and inspect the **Semgrep SAST** run. Download `semgrep-results` from the run's artifacts to review the JSON report. A green run means the scan and artifact upload completed; review the report separately because a completed scan can still contain findings.





