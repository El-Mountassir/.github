# .github Organization Repository

In [GitHub](https://github.com/), the **`.github`** repository is **a "special" repository used to store configuration files that apply across an entire organization or to customize an organization's public profile**.

## Repository Structure (2026 Standard)

The standard structure for a `.github` repository is as follows:

```sh
.github/
├── profile/
│   └── README.md             <-- The README displayed on the Org "Overview" page
├── ISSUE_TEMPLATE/           <-- Global issue templates for all repos
│   ├── bug_report.md
│   ├── feature_request.md
│   └── config.yml            <-- Settings for the issue chooser
├── PULL_REQUEST_TEMPLATE/    <-- Global PR templates
│   └── pull_request_template.md
├── workflow-templates/       <-- Actions templates members can pick from "Actions" tab
│   ├── ci-pipeline.yml
│   └── ci-pipeline.properties.json
├── CODE_OF_CONDUCT.md        <-- Default behavioral standards
├── CONTRIBUTING.md           <-- Default contribution guidelines
├── SECURITY.md               <-- Default vulnerability reporting policy
├── SUPPORT.md                <-- Default support information
└── LICENSE                   <-- Default organization-wide license
```

## Content Details

### 1. Organization Profile README

You can create a public profile for your organization by creating a **public** repository named `.github` within that organization.

- **How to create it:** Create a repository named `.github` and add a `README.md` file inside a folder named `profile` (e.g., `.github/profile/README.md`).
- **Result:** This README will be displayed on your organization’s main landing page for all visitors.

### 2. Default Community Health Files

The `.github` repository serves as a central location for "community health files" that apply to all repositories in the organization that do not have their own versions of these files.

- **Supported files:** `CONTRIBUTING.md`, `CODE_OF_CONDUCT.md`, `SUPPORT.md`, and `SECURITY.md`.
- **Issue and Pull Request Templates:** You can also store global templates in a `.github/ISSUE_TEMPLATE` or `.github/PULL_REQUEST_TEMPLATE` folder.

### 3. Member-Only Profile (.github-private)

For organizations using GitHub Enterprise or paid plans, you can create a **private** repository named **`.github-private`**.

- **Purpose:** This allows you to display a different README (stored at `.github-private/profile/README.md`) that is only visible to organization members.

### Summary Table

| Repository Name       | Visibility | Primary Use                                                    |
| --------------------- | ---------- | -------------------------------------------------------------- |
| **`.github`**         | Public     | Public organization profile and global community health files. |
| **`.github-private`** | Private    | Internal organization profile visible only to members.         |

## External References

- [Creating a default community health file](https://docs.github.com/en/communities/setting-up-your-project-for-healthy-contributions/creating-a-default-community-health-file)
- [Customizing your organization's profile](https://docs.github.com/en/organizations/collaborating-with-groups-in-organizations/customizing-your-organizations-profile)
- [GitHub Repository Structure Best Practices](https://medium.com/code-factory-berlin/github-repository-structure-best-practices-248e6effc405)
