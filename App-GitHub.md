# GitHub Integration

The **Repositories** tab connects Crodox to your GitHub Enterprise account and lists all repositories you have access to.

---

## Browsing Repositories

![Repositories Tab](https://raw.githubusercontent.com/wiki/crodox-app/Wiki/images/repositories.png)

Once your GitHub account is linked, the **Repositories** tab displays all repositories available in your GitHub Enterprise instance. For each repository, you can see:

- **Repository Name** - The name and owner of the repository
- **Repository Path** - The local storage path (e.g., `/var/crodox/repo`)
- **Origin** - Shows "GITHUB" for GitHub Enterprise repositories

> **Important:** Repositories must be marked as **Template Repositories** in GitHub Enterprise to be used with Crodox. See [GitHub Repository Setup](https://github.com/crodox-app/Wiki/wiki/GitHub-Repository-Setup) for instructions.

### Repository Views

- **All** - Shows all accessible repositories (local + GitHub)
- **Local** - Shows repositories that are stored locally on your machine
- **GitHub** - Shows repositories from your GitHub Enterprise account (default)

> **Note:** In the web application, only **GitHub** repositories are accessible. Local repositories are available when using the desktop application.

---

## Linking Your Account

1. Go to the **Repositories** tab
2. If not already linked, click **Re-link GitHub** (see [GitHub App Installation](https://github.com/crodox-app/Wiki/wiki/GitHub-App-Installation))
3. Authorize the **Crodox-DEV** app in GitHub Enterprise
4. The page confirms your connection with your GitHub username

Once linked, your accessible repositories will appear in the list.

---

## Using Repositories

To create a [Workbench](https://github.com/crodox-app/Wiki/wiki/App-Workbench) for analyzing a repository:

1. Find the repository in the **Repositories** tab
2. Select it to load its structure into Crodox
3. Proceed to create a Workbench with your template

---

## Managing Repository Access

To update which repositories Crodox can access:

1. Go to [Settings](https://github.com/crodox-app/Wiki/wiki/Settings)
2. Click **Manage Repository Access**
3. Update your GitHub app permissions
4. Return to the Repositories tab to see the changes

---

> **See also:** [GitHub App Installation](https://github.com/crodox-app/Wiki/wiki/GitHub-App-Installation) - Install and authorize the app · [Workbench](https://github.com/crodox-app/Wiki/wiki/App-Workbench) - Analyze repositories
