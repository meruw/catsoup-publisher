---
layout: guide
order: 1
title: Getting started
permalink: /guides/setup/
---
# Set up CATsoup Publisher

## 1. Install and launch on Windows

Install Git, Python 3.10 or newer, and the Microsoft WebView2 runtime on Windows x64. In PowerShell, open the folder where you keep your repositories and run:

```powershell
git clone https://github.com/meruw/catsoup-publisher.git
cd catsoup-publisher
python -m venv .venv
.venv/Scripts/python.exe -m pip install -r requirements.txt
powershell -ExecutionPolicy Bypass -File apps/publisher/setup.ps1
powershell -ExecutionPolicy Bypass -File apps/publisher/build.ps1
apps/publisher/bin/CATsoupPublisher.exe
```

The episode list starts empty. To try the app, create a demo episode from the repository folder:

```powershell
.venv/Scripts/python.exe apps/publisher/support/create_demo.py
apps/publisher/bin/CATsoupPublisher.exe --check
```

Open Publisher again to watch it. The demo can't be published.

For your own videos, click **Import delivery** under Episodes and choose the folder with `manifest.json`. Publisher checks the files against the [delivery package](https://github.com/meruw/catsoup-publisher/blob/main/contracts/delivery/CONTRACT.md) and copies them. Your folder doesn't change, and nothing is approved or published. A package can have up to 256 files and 64 GiB. To use another workspace, start Publisher with `--root C:\path\to\workspace`.

## 2. Set up the platforms you want

Open **Settings → Developer credentials → Manage credentials** and choose a platform. You enter the credentials once for both languages.

| Service guide | What you need |
| --- | --- |
| [YouTube](https://publisher.meruw.dev/guides/youtube/) | A Google Desktop OAuth client and access to your channels. |
| [TikTok](https://publisher.meruw.dev/guides/tiktok/) | Desktop Login Kit credentials and the target accounts. |
| [Meta](https://publisher.meruw.dev/guides/meta/) | A Meta app and professional Instagram accounts linked to Facebook Pages. |
| [X](https://publisher.meruw.dev/guides/x/) | Free: ES/EN handles and browser sessions. Optional paid API: your X Native App Client ID and account authorization. |

## 3. Choose the Instagram return page

This step is only for Instagram and Facebook. In the Instagram credentials, expand **Callback hosting**:

- **Off** is the starting state. YouTube, TikTok and X don't need this.
- **My HTTPS domain**: [host the return page](https://publisher.meruw.dev/guides/meta-callback/), enter the exact HTTPS directory URL with its trailing slash, then select **Save callback**.
- **CATsoup-hosted callback**: read the notice, check the agreement box and select **Save callback**. The host receives a temporary authorization code and state. Publisher exchanges the code on your PC and protects the saved user tokens there.

For browser sign-in, register the exact saved URL in Meta under **Redirect URI**. Registering it in the portal does not enable the setting on your computer. To turn it off later, select **Off** and save. This stops new browser sign-ins; existing connections can be removed separately in Accounts.

## 4. Connect and check each language

Open **Accounts → ES → Connect** for the provider. For Instagram, enter the Spanish Instagram username and click **Sign in with Facebook**. Check the account shown by the provider, finish authorization in the same browser tab on the same computer, and verify the destination back in Accounts. Repeat in **EN** with the English account. Connecting accounts does not publish a video.

If Accounts shows **Set up callback**, complete step 3. If Meta rejects the redirect URI, compare the scheme, host, path, port and final slash with Publisher. Restart sign-in from Accounts if the attempt expired. **Saved · unverified** means the credential fields exist. **Confirmed at sign-in** means the provider accepted them during a sign-in. See the [upload guide](https://publisher.meruw.dev/guides/uploads/) before sending an approved episode.
