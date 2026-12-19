# Evaluate Niral

Niral has no public address: you reach it over a private network (VPN), as you would in your own company.

![How access works: your device connects through NetBird to the Niral console and your apps](./access.png)

## Getting in, step by step

About ten minutes, once. Use the **same GitHub account** in every step, on a computer where you can install a VPN app.

1. **Accept the invitation.** Use the link in GitHub's email, or [open the invitation](https://github.com/orgs/niralapp-poc/invitation). Until you accept, the private network won't let you in.
2. **Install NetBird**, the VPN app, for macOS, Windows or Linux: [NetBird's install page](https://docs.netbird.io/get-started/install). You don't need a NetBird account.
3. **Connect.** When the app asks, choose **Self-hosted**, enter `https://netbird.niral.app` and select Connect. Or in a terminal:

   ```bash
   netbird up --management-url https://netbird.niral.app
   ```

4. **Sign in with GitHub** in the browser window that opens. If GitHub asks, allow access to `niralapp-poc`. Your device is approved in about a minute.
5. **Open Niral** at [console.niral.app](https://console.niral.app) and sign in with GitHub.

## If something doesn't work

- **The console page can't be found:** NetBird isn't connected. It asks you to sign in again once a day.
- **You can't install NetBird:** company-managed laptops often block VPN apps. Use a personal computer for the evaluation.
- **Still stuck, or no invitation yet:** write to [hello@niral.app](mailto:hello@niral.app) with your GitHub username.

## Before you start

This is a test environment: please don't bring confidential or personal data.

More about the evaluation: [niral.app/evaluate](https://niral.app/evaluate)
