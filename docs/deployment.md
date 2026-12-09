# First-time free cloud demo deployment

Follow this guide from top to bottom. It deploys a small demo, not a production
service:

| Part | Free service | What it runs |
|---|---|---|
| Web UI | [Vercel Hobby](https://vercel.com/docs/plans/hobby) | Next.js frontend |
| API and data | [Oracle Cloud Always Free](https://www.oracle.com/cloud/free/) | FastAPI, PostgreSQL, Qdrant, and Ollama on one VM |
| Temporary HTTPS | [Cloudflare Quick Tunnel](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/) | Secure URL to the API without opening an API port |
| GPU experiments | [Kaggle Notebooks](https://www.kaggle.com/code) | Optional temporary GPU experiments; not the live model server |

The free-for-dev snapshot you provided lists up to 2 Ampere OCPUs and 12 GB
RAM for Oracle Always Free. Oracle's [official limits and idle reclamation
rules](https://docs.oracle.com/en-us/iaas/Content/FreeTier/freetier_topic-Always_Free_Resources.htm)
can change. Choose only resources marked **Always Free eligible**. If Oracle
reports no free capacity, wait or try another availability domain; do not
switch to a paid shape.

The VM has no GPU. Qwen3 4B and BGE-M3 run on CPU, so expect slow first
responses and test with one person at a time. Oracle may reclaim an idle free
VM. Cloudflare Quick Tunnel URLs are temporary, change when recreated, and
have no uptime guarantee.

The free-for-dev snapshot lists up to 30 Kaggle GPU-hours per week after phone
verification. That is useful for notebook experiments and batch jobs, but
Kaggle sessions are temporary and should not host the live API/model endpoint.

## What you need before starting

- A GitHub account and this repository pushed to GitHub.
- An Oracle Cloud account and a Vercel account.
- A Windows PC with PowerShell and the built-in OpenSSH client.
- Allow a few hours for first-time account verification, VM setup, and model
  downloads. Oracle free capacity is not guaranteed to be immediately available.

Never put passwords, API keys, or the real `oracle.env` file in GitHub. This
plan does not require a paid model API.

## Step 1: Push the deployment files to GitHub

Vercel and the VM need to download the project from GitHub. From PowerShell,
open the local project folder and check which changes are present:

```powershell
Set-Location 'C:\Users\Public\Documents\Vaibhav-projects\Life teachings'
git status --short
git remote get-url origin
```

The last command prints the GitHub clone URL. Make sure the deployment files
are committed and pushed before continuing. To stage only the deployment work
from this guide:

```powershell
git add .gitignore README.md apps/api/.dockerignore apps/api/Dockerfile apps/api/app/config.py apps/api/tests/test_auth.py docs/deployment.md infrastructure/docker/docker-compose.oracle.yml infrastructure/docker/oracle.env.example
git status --short
```

Check that `apps/api/.env`, `infrastructure/docker/oracle.env`, and any other
secret files are **not** staged. This workspace may also show other modified
files; inspect them with `git diff` and only stage them if you intend to deploy
those changes too. Do not stage unrelated changes just to deploy. Commit and
push the intended files. Vercel and the Oracle VM only receive committed
changes, not unsaved or unpushed workspace changes:

```powershell
git commit -m "Prepare free cloud demo deployment"
git push -u origin HEAD
```

If GitHub asks you to authenticate, follow its browser sign-in. Do not put a
GitHub password or personal access token in a clone URL.

If `git remote get-url origin` prints an error, the project has no GitHub remote
yet. Create a private repository at [github.com/new](https://github.com/new),
then follow GitHub's **…or push an existing repository from the command line**
instructions. Do not initialize the new remote with a README if the local
project already has commits.

## Step 2: Create the Vercel frontend project

1. Open [Vercel sign up](https://vercel.com/signup) and sign in using the GitHub
   account that can access this repository.
2. In the Vercel dashboard, select **Add New...** then **Project**.
3. Find this repository under **Import Git Repository** and select **Import**.
   If it is not shown, select **Adjust GitHub App Permissions** and grant
   Vercel access to this repository.
4. On **Configure Project**, set **Root Directory** to `apps/web`.
   Vercel should detect Next.js. Leave the detected build settings unchanged.
5. Select **Deploy**. The first deployment may show a temporary app error
   because the API URL has not been configured yet; the purpose of this first
   deploy is to get the permanent Vercel web address.
6. When the deployment completes, copy its production domain. It looks like
   `https://your-project.vercel.app`. Keep this address; it is the web origin
   used by the API's CORS allowlist.
7. If you deployed a non-production branch, either merge it into the
   production branch or open **Project Settings -> Git** and set the
   **Production Branch** to the branch you deployed.

Vercel's [monorepo instructions](https://vercel.com/docs/monorepos) describe
the Root Directory setting. Later, the API URL will be added under
**Project Settings -> Environment Variables**.

## Step 3: Create an SSH key on Windows

The SSH key lets PowerShell connect to the Oracle VM. Open PowerShell on your
PC (not the Oracle Console). Ensure the `.ssh` folder exists, then create the
key:

```powershell
New-Item -ItemType Directory -Force "$env:USERPROFILE\.ssh" | Out-Null
ssh-keygen -t rsa -b 4096 -f "$env:USERPROFILE\.ssh\krishna-guidance-oci"
```

Press Enter to accept the file path. You may set a passphrase; if you do, keep
it safe. If `ssh-keygen` says the file already exists, use a different file
name rather than overwriting a key you still need. This creates two files:

- Private key: `C:\Users\<your-user>\.ssh\krishna-guidance-oci` — keep private;
  never upload or send it.
- Public key: `C:\Users\<your-user>\.ssh\krishna-guidance-oci.pub` — this is
  safe to paste into Oracle.

Display and copy the **public** key:

```powershell
Get-Content "$env:USERPROFILE\.ssh\krishna-guidance-oci.pub"
```

Copy the entire line beginning with `ssh-rsa`.

## Step 4: Create the free Oracle VM

1. Open [Oracle Cloud Free Tier](https://www.oracle.com/cloud/free/) and create
   an account. Oracle may ask for identity and payment-card verification. Do
   not accept a paid upgrade for this demo.
2. Sign in at the [Oracle Cloud Console](https://cloud.oracle.com/).
3. Select your **Home Region** from the region menu. Always Free Ampere
   capacity is allocated in the home region; changing it later is difficult.
4. Open the navigation menu and choose **Compute -> Instances**.
5. Select **Create instance** and enter a name such as `life-teachings-demo`.
6. Under **Image and shape**, select **Change image**, choose an Ubuntu image
   for **ARM64/AArch64**, and confirm it.
7. Select **Change shape**, choose **Ampere** / `VM.Standard.A1.Flex`, and set
   **OCPU count** to `2` and **Memory** to `12 GB`. Verify the page labels the
   shape **Always Free eligible** before creating it.
8. Under **Networking**, create a new Virtual Cloud Network using the
   **Create VCN with Internet Connectivity** option if you do not already have
   one. This creates a public subnet and internet route. Assign a public IPv4
   address. The
   [Oracle first-instance guide](https://docs.oracle.com/en-us/iaas/Content/Compute/Tasks/launchinginstance.htm)
   links to the VCN wizard if needed.
9. Under **Add SSH keys**, choose **Paste public keys** and paste the `ssh-rsa`
   line copied in Step 3.
10. Set the boot volume to about `50 GB` (within the free storage allowance).
    Leave paid add-ons unchecked.
11. Select **Create**. Wait until the instance state shows **Running**.
12. On the instance details page, copy the **Public IP address**.

### Restrict SSH access

The VM only needs inbound SSH. It does **not** need public inbound access to
ports 80, 443, 8000, 5432, 6333, or 11434; the API will use an outbound
Cloudflare tunnel.

1. In a separate PowerShell window on your PC, get your current public IP:

   ```powershell
   (Invoke-WebRequest -Uri 'https://api.ipify.org').Content
   ```

2. In the Oracle Console, open **Networking -> Virtual cloud networks**,
   select the VCN and its public subnet, then open the associated **Security
   List** (or Network Security Group).
3. Edit the SSH ingress rule for TCP port `22` so **Source CIDR** is your
   public IP followed by `/32`, for example `203.0.113.25/32`.
4. Do not add ingress rules for the application or database ports listed above.

Oracle's [security list documentation](https://docs.oracle.com/en-us/iaas/Content/Network/Concepts/securitylists.htm)
explains ingress rules. If your ISP changes your public IP, update the SSH rule
before reconnecting.

## Step 5: Connect to Ubuntu and install Docker

From PowerShell on your PC, paste the IP copied from the Oracle Console:

```powershell
$VM_IP = Read-Host 'Paste the Oracle VM public IP'
ssh -i "$env:USERPROFILE\.ssh\krishna-guidance-oci" "ubuntu@$VM_IP"
```

Type `yes` if asked to trust the host key. You are now at a Linux prompt on the
Oracle VM. The following commands are for that Linux prompt.

Install Docker Engine and its Compose plugin using
[Docker's official Ubuntu instructions](https://docs.docker.com/engine/install/ubuntu/):

```sh
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc
echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "${UBUNTU_CODENAME:-$VERSION_CODENAME}") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null
sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin docker-compose-plugin
sudo usermod -aG docker "$USER"
```

Log out of the VM by typing `exit`, then reconnect with the same `ssh` command
from PowerShell. Verify Docker works:

```sh
docker --version
docker compose version
```

If either command says it is missing, repeat the Docker installation and check
for an error before continuing.

## Step 6: Clone the repository and create private settings

Reconnect over SSH if needed. Clone the repository using the URL printed by `git remote get-url origin` in
Step 1. If the repository is public, replace the placeholder with its HTTPS
clone URL:

```sh
REPO_URL='paste-the-GitHub-clone-URL-from-Step-1-here'
git clone "$REPO_URL" life-teachings
cd life-teachings
```

If the GitHub repository is private, **skip the HTTPS clone command above**
and use a read-only deploy key rather than a personal access token:

1. On the VM, generate a separate key:

   ```sh
   mkdir -p "$HOME/.ssh"
   chmod 700 "$HOME/.ssh"
   ssh-keygen -t ed25519 -C "life-teachings-oracle-readonly" \
     -f "$HOME/.ssh/life-teachings-readonly"
   ```

2. Display the public key and copy its full output:

   ```sh
   cat "$HOME/.ssh/life-teachings-readonly.pub"
   ```

3. On GitHub, open the repository **Settings -> Deploy keys -> Add deploy
   key**. Give it a title, paste the public key, and leave **Allow write
   access** unchecked. See [GitHub deploy key
   instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/managing-deploy-keys).
4. Back on the VM, clone using the SSH URL shown by GitHub's **Code -> SSH**
   button. Replace `OWNER` and `REPOSITORY`:

   ```sh
   GIT_SSH_COMMAND='ssh -i ~/.ssh/life-teachings-readonly -o IdentitiesOnly=yes' \
     git clone git@github.com:OWNER/REPOSITORY.git life-teachings
   cd life-teachings
   ```

Do not copy the Windows private SSH key to the VM.

Copy the safe example settings file:

```sh
sudo apt-get install -y nano
cp infrastructure/docker/oracle.env.example infrastructure/docker/oracle.env
nano infrastructure/docker/oracle.env
```

Replace `https://your-project.vercel.app` with the exact Vercel production
origin from Step 2. Generate **two different** secrets on the VM:

```sh
openssl rand -hex 32
openssl rand -hex 32
```

Put the first output after `JWT_SECRET=` and the second after
`POSTGRES_PASSWORD=` in `nano`. Keep `POSTGRES_DB=krishna_guidance` and
`POSTGRES_USER=appuser`. Save in nano with **Ctrl+O**, Enter, then **Ctrl+X**.
Restrict the file permissions:

```sh
chmod 600 infrastructure/docker/oracle.env
```

The real `oracle.env` file is ignored by Git. Never paste its contents into
chat, GitHub, or the Vercel frontend settings.

## Step 7: Start the API, database, vector store, and Ollama

Run this from the repository root on the Oracle VM:

```sh
docker compose --env-file infrastructure/docker/oracle.env \
  -f infrastructure/docker/docker-compose.oracle.yml up -d --build
```

The first build downloads container images and may take several minutes. The
API container runs database migrations automatically. Confirm all four
containers are running:

```sh
docker compose --env-file infrastructure/docker/oracle.env \
  -f infrastructure/docker/docker-compose.oracle.yml ps
```

Download the models into Ollama's persistent volume. These are large downloads
and may take time:

```sh
docker compose --env-file infrastructure/docker/oracle.env \
  -f infrastructure/docker/docker-compose.oracle.yml exec ollama ollama pull qwen3:4b
docker compose --env-file infrastructure/docker/oracle.env \
  -f infrastructure/docker/docker-compose.oracle.yml exec ollama ollama pull bge-m3
```

Build the verse index once using the same BGE-M3 model that will handle live
questions:

```sh
docker compose --env-file infrastructure/docker/oracle.env \
  -f infrastructure/docker/docker-compose.oracle.yml exec api \
  python -m app.scripts.ingest_sanskrit_embeddings
```

It indexes 700 verses and stores them in the persistent Qdrant volume. Do not
add `--replace` unless intentionally rebuilding the index.

Check API and model logs if a command fails:

```sh
docker compose --env-file infrastructure/docker/oracle.env \
  -f infrastructure/docker/docker-compose.oracle.yml logs --tail=100 api ollama postgres qdrant
```

## Step 8: Create the temporary HTTPS API URL

Install `cloudflared` for ARM64 using Cloudflare's
[official download](https://developers.cloudflare.com/tunnel/downloads/):

```sh
curl -fL https://github.com/cloudflare/cloudflared/releases/latest/download/cloudflared-linux-arm64 \
  -o /tmp/cloudflared
sudo install -m 755 /tmp/cloudflared /usr/local/bin/cloudflared
cloudflared --version
```

Start the tunnel:

```sh
cloudflared tunnel --url http://localhost:8000
```

Leave this command running. It prints a URL similar to
`https://random-words.trycloudflare.com`. Copy the complete URL; this is the
API's HTTPS address. Do not add `/health/live` to the URL when setting the
frontend variable. The tunnel URL stops working if the process stops. A new
tunnel gets a different hostname.

Cloudflare's [Quick Tunnel guide](https://developers.cloudflare.com/tunnel/get-started/quick-tunnels/)
documents the temporary URL and limitations. Anyone who knows the URL can
reach the API. The Vercel site is also reachable by anyone who knows its URL;
this setup does not add a separate private-access gate. Only share it with the
intended testers, and do not enter sensitive personal information.

## Step 9: Connect Vercel to the API

1. Open the Vercel dashboard and select the frontend project.
2. Open **Settings -> Environment Variables**.
3. Add a variable named `NEXT_PUBLIC_API_URL`.
4. Set its value to the full Quick Tunnel URL from Step 8, for example
   `https://random-words.trycloudflare.com` (no trailing slash).
5. Select the **Production** environment and save.
6. Open **Deployments**, choose the latest production deployment, open its
   three-dot menu, and choose **Redeploy**.
7. Wait for the deployment to finish, then open the Vercel production URL.

The API's `ALLOWED_ORIGINS` must exactly equal the Vercel origin (scheme and
hostname, no path or trailing slash). It was set in `oracle.env` in Step 6.
If you corrected it, restart the API from the VM in another SSH session:

```sh
cd life-teachings
docker compose --env-file infrastructure/docker/oracle.env \
  -f infrastructure/docker/docker-compose.oracle.yml restart api
```

## Step 10: Test the complete application

1. In a browser, visit `https://<YOUR-TUNNEL-HOST>/health/live`. Replace the
   placeholder with your tunnel hostname. It should show `{"status":"ok"}`.
2. Open the Vercel production URL.
3. Create a test account, sign in, and send a short English question.
4. Send a short Hindi question. The first answer may take a while because
   Ollama loads models on CPU.
5. If the API URL changes, update `NEXT_PUBLIC_API_URL` in Vercel and redeploy.

### Common problems

- **SSH times out:** confirm the VM is Running, use its current public IP, and
  make sure the Oracle SSH ingress rule allows your current IP with `/32`.
- **No A1 capacity:** try later or another availability domain in your home
  region. Do not select a paid shape.
- **Compose says a variable is missing:** check that you are in the repository
  root and that `infrastructure/docker/oracle.env` has non-empty values for
  `ALLOWED_ORIGINS`, `JWT_SECRET`, `POSTGRES_DB`, `POSTGRES_USER`, and
  `POSTGRES_PASSWORD`.
- **Browser reports CORS:** make `ALLOWED_ORIGINS` exactly the Vercel origin,
  restart the API, and redeploy the frontend if its API URL changed.
- **Chat says the index is missing:** rerun the Qdrant indexing command in
  Step 7 and check `docker compose ... logs api ollama qdrant`.
- **Tunnel URL no longer works:** restart `cloudflared`, update
  `NEXT_PUBLIC_API_URL` in Vercel, and redeploy.
- **VM seems slow or runs out of memory:** run `free -h` and `docker stats` on
  the VM. Keep to one tester at a time; this free VM is CPU-only.

This prototype does not verify email ownership. Do not use real sensitive
journal content. Free-tier availability, quotas, and provider terms can
change; this setup has no uptime guarantee.
