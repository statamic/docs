---
id: 94c521e3-bacb-45e3-b385-00bad3cac401
blueprint: page
title: Deploying Statamic with fortrabbit
intro: fortrabbit has hosted PHP apps since 2012, Statamic among them. A Statamic template does most of the setup.
parent: c4f17d05-78bd-41bf-8e06-8dd52f6ec154
---

:::tip
Use the promo code `STATAMIC-DEV` for one month of free hosting. Enter it on the payment method in the fortrabbit dashboard. Limited to the first 80 redemptions.
:::

[fortrabbit](https://www.fortrabbit.com) runs PHP, MySQL, backups and deployments, no server to set up. Each new app starts as a seven-day free trial, no credit card.

## Fast Track with a Coding Agent

Install the frbit CLI and connect Claude Code or Codex to fortrabbit, with the MCP server and the [agent skills](https://docs.fortrabbit.com/platform/automation/agent-skills):

```shell
curl -fsSL https://www.fortrabbit.com/install.sh | sh -s -- --setup-agent
```

Then ask the agent in the project folder: "Deploy this Statamic site to fortrabbit."

## Manual Setup with frbit CLI

Push the code to GitHub, create the app with the frbit CLI, then sync the content.

### Preparing the Repo

Build the site [locally](/getting-started/installing/local) and push it to GitHub. Keep the content out of Git in `.gitignore`, so a deployment never overwrites entries made in the control panel:

```.gitignore
/content
/users
/resources/blueprints
/resources/fieldsets
/resources/forms
/resources/users
/storage/forms
/public/assets
```

### Creating the App

Install the [frbit CLI](https://docs.fortrabbit.com/platform/automation/cli/install), sign up or sign in, install the fortrabbit GitHub App, and create the app from the repository:

```shell
# Install the frbit CLI
curl -fsSL https://www.fortrabbit.com/install.sh | sh

# Sign up or sign in, in the browser
frbit auth login

# Install the fortrabbit GitHub App on the repository's account
frbit git install

# Add this machine's SSH key
frbit ssh-keys add

# Create a trial app and deploy main
# Region: eu-w1a (EU) or us-e1a (US)
frbit apps create --name my-site --region eu-w1a --software statamic --repository {owner}/{repo} --branch main --deploy
```

The template sets the root path, the build and post-deploy commands, the ENV vars and an `APP_KEY`. The output lists the environment ID, such as `en-a1b2c3`. Every push to `main` deploys.

### Uploading the Content

Statamic watches files for changes only locally. Push the content folders from the project root, then refresh the Stache:

```shell
# Upload the content, confirm with the environment ID
frbit files push content users resources/blueprints resources/fieldsets resources/forms resources/users storage/forms public/assets

# Rebuild the content cache
frbit ssh -- php please stache:refresh
```

The push skips folders that don't exist locally. `frbit files pull content` copies edits made in the control panel back down.

## Going Further

[Tuning](https://docs.fortrabbit.com/guides/statamic/tuning) covers domains, passkeys, image presets, mail and updates.

## Other Ways to Deploy

The frbit CLI is optional. These work as well:

- **Dashboard:** create the app from the Statamic template in the [fortrabbit dashboard](https://dash.fortrabbit.com), connect the GitHub repository there, and sync the content with rsync. The [Git and rsync guide](https://docs.fortrabbit.com/guides/statamic/deploy-git-rsync) walks through it.
- **rsync only:** no Git, sync the whole project, code and content, over SSH. See [rsync](https://docs.fortrabbit.com/dev/how-to/rsync).
- **SFTP:** upload the project, `vendor` folder included, with a client such as Cyberduck or FileZilla. Fine for a first try, slow for every change after. See [SFTP access](https://docs.fortrabbit.com/platform/code-access/sftp).

[Deployment options](https://docs.fortrabbit.com/guides/statamic/deployment-options) compares them.
