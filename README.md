# Deploy Hermes and verify its first reply

<!-- adc-guide-date=2026-12-20 -->

A running container and a working chat session are two different checkpoints. This guide walks through deploying a dedicated Hermes instance on Ace Data Cloud, then using one harmless prompt to check that the model is connected. Start with a private dashboard session; add messaging channels only after that check works.

## What you need

- An Ace Data Cloud account that can create a Hermes Application and purchase a deployment duration.
- A model access choice: select a platform chat model in the deployment wizard, or bring a provider and model API key and configure them later inside Hermes.
- A secure place to store the dashboard password. It is not the same as the model API key. Do not put either in this repository, screenshots, or support logs.

Review two costs before proceeding: the **deployment plan** pays for instance time, while **model calls** are billed separately. The purchase page shows the current deployment price and duration; the wizard shows pricing for the selected platform model.

## 1. Create a single instance

1. Open the [Hermes deployment page](https://platform.acedata.cloud/services/hermes?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=hermes_managed_deploy_readme_product), create a Hermes Application, and select a duration on its purchase page. Only confirm payment if you intend to run the hosted instance.
2. In the configuration wizard, select a platform chat model if you want managed model access. This creates dedicated credentials for the instance. If you leave model access off, plan to set the provider and key manually in Hermes before testing chat.
3. Generate the dashboard credentials automatically or use a strong custom password of at least 16 characters. Leave optional gateway integrations off for this dashboard-only test, then confirm deployment.
4. On the Application's management page, wait until the instance is ready. Copy the Dashboard address, username (`admin`), and password from that page. Sign in at the Dashboard address. If you chose manual model access, set the provider and credentials in the native Hermes interface now.

**Expected result:** The Dashboard opens and you can sign in. This verifies the runtime and dashboard access, not the model connection.

## 2. Run a one-message smoke test

In a new chat in the Dashboard, send the following using no workspace files or real credentials:

```text
Return exactly this text and nothing else: HERMES_READY
Do not use any tools.
```

Expected reply:

```text
HERMES_READY
```

A successful reply shows that this session could reach its configured model. If the model replies but adds extra text, connectivity still worked; the exact-output check did not. This is a manual example, not a recorded test run. If you run it yourself, the prompt makes a model call and may incur charges. It does not check external messaging channels, skills, or persistence.

## Troubleshooting

| Symptom | First check |
| --- | --- |
| Deployment never reaches ready | Read the Application's deployment events and logs before changing model settings. Record the time and error message without including credentials. |
| Dashboard opens but chat does not reply | Confirm a model was selected. If platform access was turned off, check the provider and key in Hermes. For managed access, check that credentials are permitted to call the selected model and that its billing is in good standing. Restarting won't configure a missing provider. |
| Dashboard sign-in fails | Use the address and current access credentials from the correct Application's management page, not the model API key. Check the Application's deployment and expiry status. |
| Already deployed and considering an upgrade | Check the currently published image version and compatibility notes before redeploying; back up your data first. A catalog update does not automatically replace an existing instance. |

## Keep a backup before you rely on it

The documented defaults are 1 CPU, 2 GiB of memory, and 10 GiB of persistent storage. Restart retains that storage. Deleting the deployment or reclaiming it after the expiration grace period deletes it. Export anything you need to keep before a redeployment, deletion, or lapse, and check the management page for the actual expiration and renewal status.

## Sources

- [Ace Data Cloud: why and when to use managed Hermes](https://platform.acedata.cloud/blog/hermes-managed-deployment-your-own-instance-zh?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=hermes_managed_deploy_readme_source_blog) — original article.
- [Ace Data Cloud: Hermes Agent Managed Deployment Guide](https://platform.acedata.cloud/documents/hermes-managed-deployment-integration?utm_source=github&utm_medium=referral&utm_campaign=evergreen&utm_content=hermes_managed_deploy_readme_docs) — deployment, credentials, versioning, and retention reference.
