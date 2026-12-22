# Cloud in a Pocket

A personal cloud file-storage server built on **AWS EC2** using the **FileCloud** Marketplace AMI (Windows Server 2022), with files stored in **Amazon S3**, reachable from a browser and the FileCloud mobile app.

> **Status:** Phase 1 (server, license, local storage) and Phase 2 (**Amazon S3 as the storage backend**) are both complete.
> S3 was deliberately left until the end, after the server itself was stable.

**Author:** Sanjay

---

## Contents

1. [Architecture](#architecture)
2. [Tech stack](#tech-stack)
3. [Project phases](#project-phases)
4. [Phase 1: what I did, step by step](#phase-1-what-i-did-step-by-step)
5. [Phase 2: moving storage to Amazon S3](#phase-2-moving-storage-to-amazon-s3)
6. [Errors and fixes](#errors-and-fixes)
7. [Commands used](#commands-used)
8. [Cost and stop/start notes](#cost-and-stopstart-notes)
9. [Security notes](#security-notes)
10. [Lessons learned](#lessons-learned)
11. [Repository structure](#repository-structure)

---

## Architecture

```
 Phone / Browser
       |
       |  HTTP 80 / HTTPS 443
       v
 +---------------------------------------+
 |  AWS EC2  (Windows Server 2022)       |
 |  FileCloud EFSS (Apache + MongoDB)    |
 +--------------------+------------------+
                      |  S3 key + secret (IAM user, one-bucket policy)
                      v
          Amazon S3 bucket (ap-south-2)

 Admin (me) --- RDP 3389 (My IP only) ---> EC2 server
```

Phase 1 stored files on the instance's local EBS disk (`C:\FileCloud\data`). Phase 2 moved storage to S3.

## Tech stack

| Layer | Choice |
|---|---|
| Cloud | AWS (region `ap-south-2`, Hyderabad) |
| Compute | EC2, instance type `m7i-flex.large` (after `t3.micro` failed) |
| Application | FileCloud EFSS, Windows Server 2022 Marketplace AMI |
| Storage | Phase 1: local EBS disk. Phase 2: Amazon S3 (current) |
| Access control | IAM user with a policy limited to one bucket |
| Access | Web portal, FileCloud mobile app, RDP for administration |

## Project phases

| Phase | Goal | Status |
|---|---|---|
| 1 | Launch EC2 + FileCloud, fix access, install license, set local storage, create user, upload files | Done |
| 2 | Move storage to Amazon S3 (bucket, IAM policy and user, enable S3 in FileCloud, test upload and delete) | Done |

---

## Phase 1: what I did, step by step

### 1. Initial configuration
- Opened the EC2 console and searched the AWS Marketplace for `FileCloud`.
- Picked **FileCloud EFSS (Windows Server 2022)**. I avoided the 20-user and 50-user listings because they bill an hourly software fee. The "Free Tier" badge only covers AWS infrastructure, not the FileCloud software fee.
- First attempt: instance type **t3.micro**, named `cloud_pocket_prototype`.

![Instance initial configuration](screenshots/01-instance-initial-configuration.png)

### 2. First instance failed
- The instance showed *Running*, but the FileCloud page never loaded.
- The status check later showed **"Instance status check failed"**.
- The instance screenshot (EC2 → Monitor and troubleshoot → Get instance screenshot) showed the Windows setup error: *"The computer restarted unexpectedly or encountered an unexpected error. Windows installation cannot proceed."*

![Failed instance on t3.micro](screenshots/02-failed-instance-t3micro.png)

![Instance diagnostics failure](screenshots/03-instance-diagnostics-failure.png)

### 3. Fix: bigger instance
- Windows first-boot setup kept crashing on the 1 GB RAM of `t3.micro` (most likely cause). Clicking OK only restarted the same loop.
- Terminated the failed instance and relaunched the same AMI on **`m7i-flex.large`** (2 vCPU, 8 GiB RAM).
- Windows finished setup and the FileCloud page loaded.

![Instance type changed to m7i-flex.large](screenshots/04-instance-type-change-m7i-flex-large.png)

![New instance details](screenshots/05-new-instance-details.png)

### 4. Security group
- Added inbound rules: HTTP 80, HTTPS 443, and RDP 3389 (see the table in [Security notes](#security-notes)).
- Used `http://<public-ip>/ui/admin/index.html` for the admin portal (plain `http`, because there is no certificate yet).

![Security group inbound rules](screenshots/07-security-group-rules.png)

### 5. FileCloud first-run problems
- User page showed **`CLFC-01801 Storage system not ready`** because no storage location was configured yet.
- Admin login failed with **`CLFC-00161 Invalid Username or Password`**, then **"Login is temporarily locked"** after repeated attempts.

![FileCloud admin login error](screenshots/06-filecloud-password-error.png)

### 6. Remote Desktop and admin password reset
- First RDP attempts failed with **error `0x204`** (port 3389 not reachable). Fixed by correcting the RDP inbound rule.
- RDP then asked for credentials and pre-filled my own PC's Microsoft account. Used **More choices → Use a different account → `Administrator`** with the password decrypted in the AWS console from the key pair (`.pem`).
- Inside the server, reset the FileCloud admin password with `resetadminpw.php`, which also clears the admin login lock (commands below).

![Remote desktop and reset commands](screenshots/08-remote-desktop-commands.png)

### 7. License
- Opening the trial-license URL directly returned XML with `<message>Not authenticated</message>`. That was only because I was not logged in to the admin portal in that browser session.
- Logged in as `admin` first, then installed the trial license key received by email under the license section.

### 8. Storage (local, Phase 1)
- On the server, created `C:\FileCloud\data`.
- Admin portal → **Settings → Storage** → **Local** → `C:\FileCloud\data`. The storage error was resolved.

### 9. Users and upload
- Admin portal → **Users → Add User** with *Default Authentication* and *Full (Licensed Account with storage)*.
- Logged in as that user at `http://<public-ip>/` and uploaded files; also connected through the FileCloud mobile app.

### 10. Other fixes and tweaks
- Emails from FileCloud contained the wrong IP. FileCloud builds email links from its **Service URL** setting, so I updated it under Customization → URL.
- Branding (product name, login background, email templates) is under **Customization**. Some label fields could not be edited, which may depend on the license edition.
- Stopped the instance (not terminated) when idle to save credits.

---

## Phase 2: moving storage to Amazon S3

**Goal:** store user files in an S3 bucket instead of the instance's local disk, using a least-privilege IAM user.

**Rules from FileCloud's documentation that shaped the plan:**
- Switch the storage type to S3 only on a new installation. Files already saved locally are not moved automatically.
- Do not add, edit or delete files in the bucket with S3 tools. Manage them only through FileCloud.
- The server clock must be accurate (AWS rejects requests with a wrong time).

### 1. Start the server and check the license
- Started the stopped instance, copied the new public IP (it changes after every start), and logged in to the admin portal.
- Checked the license status before changing anything.

![License info](screenshots/phase-2/Licence_info.png)

### 2. Create the S3 bucket
- S3 → **Create bucket**, region **`ap-south-2`** (same as the instance), **Block all public access** left on.
- My first bucket name contained a dot (`cloud.pocket`). FileCloud rejected it (see the errors table), so I created a new bucket with a hyphens-only name and used that one.

![Bucket details](screenshots/phase-2/Bucket_details.png)

### 3. Create a least-privilege IAM policy
- IAM → **Policies → Create policy → JSON**, using [`s3-iam-policy.json`](s3-iam-policy.json) with `YOUR-BUCKET` replaced by the real bucket name in both lines.
- The policy only allows list, read, write and delete on that one bucket. It cannot create buckets.

![IAM policy details](screenshots/phase-2/Policy_Details.png)

### 4. Create the IAM user and access key
- IAM → **Users → Create user** (`filecloud-user`) with the policy attached directly.
- Created an access key for **Application running outside AWS**, and stored it privately (never in this repo).

![IAM user details](screenshots/phase-2/IAM_User_Details.png)

### 5. Enable S3 in FileCloud (server files)
The S3 option does not appear in the admin portal until it is enabled on the server. Connected by RDP and:
1. Edited `C:\xampp\htdocs\config\cloudconfig.php` and changed the storage implementation from `"local"` to `"amazons3"`.
2. Renamed `amazons3storageconfig-sample.php` to `amazons3storageconfig.php` (nothing to edit inside it).
3. Restarted the Apache service.

![Changing local storage to S3](screenshots/phase-2/Change_local_to_S3.png)

### 6. Configure S3 in the admin portal
- Admin portal → **Settings → Storage → Managed Storage**.
- Entered the **S3 key**, **S3 secret**, **S3 bucket name** and **S3 region** (`ap-south-2`), and left **Use IAM role** off because the server uses access keys, not an instance role.
- Saved. FileCloud hides saved key values as asterisks.

![FileCloud storage settings](screenshots/phase-2/FileCloud_Storage_Details.png)

### 7. Test: upload through FileCloud
- Logged in as a normal user at `http://<public-ip>/` and uploaded a test file under **My Files**.

![Upload in FileCloud](screenshots/phase-2/Upload_in_Filecloud.png)

- Opened the bucket in the S3 console and confirmed the data appeared there. FileCloud stores objects under generated names, not the original file names.

![Test file in the bucket](screenshots/phase-2/TestFile_in_Bucket.png)

### 8. Test: delete behavior
- Deleting a file in FileCloud first moves it to the **Recycle Bin**. The object is removed from the bucket when the file is deleted from the Recycle Bin.

![Delete from recycle bin](screenshots/phase-2/Deletes_when_recyclebin.png)

### Result
Files uploaded in FileCloud (web or mobile app) are stored in the S3 bucket, and the access key can only touch that one bucket.

---

## Errors and fixes

| # | Error / symptom | Cause | Fix |
|---|---|---|---|
| 1 | FileCloud page not loading although instance was *Running* | Windows first-boot setup crashed (no web server running) | Relaunched on a larger instance type |
| 2 | "Instance status check failed" | Windows not responding | Screenshot showed setup failure; terminated and relaunched |
| 3 | "Windows installation cannot proceed" boot loop | `t3.micro` (1 GB RAM) too small for Windows Server 2022 | Used `m7i-flex.large` (8 GiB) |
| 4 | `CLFC-01801` Storage system not ready | No storage path configured | Created `C:\FileCloud\data`, set it under Settings → Storage |
| 5 | `CLFC-00161` Invalid username or password; login temporarily locked | Wrong credentials, then lockout after repeated attempts | Reset the password with `resetadminpw.php` (also clears the lock) |
| 6 | RDP error `0x204` | Port 3389 not reachable | Fixed the RDP rule in the security group; tested from another network |
| 7 | RDP login box pre-filled with my own Microsoft account | Default credentials on the client PC | Used "Use a different account" and the `Administrator` login |
| 8 | License URL returned `Not authenticated` XML | Not logged in to the admin portal in that session | Logged in first, then installed the license from the dashboard |
| 9 | Wrong IP in FileCloud emails | Service URL / IP not updated | Set the correct URL under Customization → URL |
| 10 | Admin page unreachable after a stop/start | Public IP and public DNS change on restart | Copy the new IP/DNS from the EC2 console (or use an Elastic IP) |
| 11 | S3 option missing in the admin portal | S3 must be enabled in the server's config files first | Edited `cloudconfig.php` to `amazons3`, renamed the sample S3 config file, restarted Apache |
| 12 | RDP "Your credentials did not work" | Username was prefixed with my PC's name, and the pasted password was not clean | Used `.\Administrator` and copied the decrypted password with the copy icon |
| 13 | `xampp-control.exe` not found | Apache runs as a Windows service here | Restarted it from Services (`services.msc`) or with `net stop` / `net start` |
| 14 | Uploads failed with the S3 bucket name left empty | FileCloud tried to auto-generate a bucket, which the one-bucket IAM policy does not allow (most likely cause) | Entered the existing bucket name in the S3 settings |
| 15 | `Invalid name: Bucket name cannot contain . (dot)` | Bucket `cloud.pocket` had a dot, and S3 buckets cannot be renamed | Created a new hyphens-only bucket, updated both lines of the IAM policy and the FileCloud setting |

---

## Commands used

Run inside the server (RDP → **Command Prompt as Administrator**).

Reset the FileCloud admin password and clear the login lock:

```bat
cd c:\xampp\htdocs\resources\backup
set PATH=%PATH%;C:\xampp\php
php resetadminpw.php -p "<NEW_PASSWORD>"
```

Create the local storage folder (Phase 1):

```bat
mkdir C:\FileCloud\data
```

Enable S3 storage (Phase 2):

```bat
cd C:\xampp\htdocs\config
notepad cloudconfig.php
:: change:  define("TONIDOCLOUD_STORAGE_IMPLEMENTATION", "local");
:: to:      define("TONIDOCLOUD_STORAGE_IMPLEMENTATION", "amazons3");
ren amazons3storageconfig-sample.php amazons3storageconfig.php
```

Restart Apache when there is no XAMPP control panel:

```bat
sc query state= all | findstr /i apache
net stop <ServiceName>
net start <ServiceName>
```

Test whether a port is reachable from a Windows PC (PowerShell):

```powershell
Test-NetConnection <public-ip> -Port 80
Test-NetConnection <public-ip> -Port 3389
```

URLs:

```
Admin portal : http://<public-ip>/ui/admin/index.html
User portal  : http://<public-ip>/
```

---

## Cost and stop/start notes

- **Stop** the instance when idle (never **Terminate**, which deletes everything). Compute and the hourly software fee stop; the EBS disk is still billed.
- S3 charges for the data stored and the requests made. For a small test it is very low, but it keeps billing while data stays in the bucket.
- After every start, the **public IP and public DNS change**. An Elastic IP keeps them fixed but public IPv4 addresses are charged, so check pricing first.
- The trial license keeps counting down while the instance is stopped.
- Set a **billing alarm** before leaving anything running.

## Security notes

Security group rules:

| Type | Port | Source | Purpose |
|---|---|---|---|
| HTTP | 80 | Anywhere | FileCloud web access |
| HTTPS | 443 | Anywhere | FileCloud web access (certificate not yet installed) |
| RDP | 3389 | **My IP only** | Admin access |

- RDP gives full control of the server, so it is restricted to my IP and removed when not needed.
- The S3 bucket is private (Block all public access on). The IAM user can only list, read, write and delete in that one bucket, so a leaked key could not touch anything else in the account.
- Never commit the `.pem` key, the Windows Administrator password, the FileCloud admin password, access key files or any AWS keys. See [`.gitignore`](.gitignore). Local notes where I saved keys and passwords stay out of the repo.
- Before uploading screenshots, hide email addresses, license keys, access keys, account IDs and passwords. On this AMI the instance ID is the *default* admin password, so it is only safe to share because the admin password was changed and the instance is stopped. The public IP changes on every restart.
- If an access key is ever exposed, delete it in IAM and create a new one.
- Next hardening step: add a domain name and an HTTPS certificate (for example Let's Encrypt), and consider an IAM role on the instance instead of access keys.

## Lessons learned

- "Free Tier eligible" on a Marketplace AMI covers the AWS infrastructure, not the vendor's software fee. Check the Pricing tab first.
- A *Running* instance with passing status checks does not mean the application is up. The instance screenshot shows what the OS is actually doing.
- Windows Server needs more than 1 GB RAM to finish first-boot setup.
- Stopping and starting changes the public IP and DNS.
- Repeated failed admin logins lock the account; resetting with the script clears it.
- Enabling S3 in FileCloud takes a server-side config change before the admin portal shows the S3 settings.
- Name S3 buckets with lowercase letters, numbers and hyphens only. A dot caused a validation error, and a bucket cannot be renamed.
- The bucket name in the IAM policy, the S3 console and FileCloud must match exactly, and the FileCloud bucket name field should be filled in, because a least-privilege policy cannot create buckets.
- Manage the files in the bucket only through FileCloud, never with S3 tools.

## Repository structure

```
cloud-in-a-pocket/
├── README.md
├── .gitignore
├── s3-iam-policy.json
└── screenshots/
    ├── 01-instance-initial-configuration.png
    ├── 02-failed-instance-t3micro.png
    ├── 03-instance-diagnostics-failure.png
    ├── 04-instance-type-change-m7i-flex-large.png
    ├── 05-new-instance-details.png
    ├── 06-filecloud-password-error.png
    ├── 07-security-group-rules.png
    ├── 08-remote-desktop-commands.png
    └── phase-2/
        ├── Licence_info.png
        ├── Bucket_details.png
        ├── Policy_Details.png
        ├── IAM_User_Details.png
        ├── Change_local_to_S3.png
        ├── FileCloud_Storage_Details.png
        ├── Upload_in_Filecloud.png
        ├── TestFile_in_Bucket.png
        └── Deletes_when_recyclebin.png
```

Built by Sanjay
