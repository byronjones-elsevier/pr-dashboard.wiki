# Installation and Setup

This page covers the steps to install and configure Team PR Dashboard for your GitHub Enterprise environment.

## Requirements

Before you begin, make sure you have:

- a supported macOS, Windows, or Linux desktop environment
- access to a GitHub Enterprise instance
- a GitHub personal access token with the appropriate permissions
- the repository checked out locally if you are building from source

## Install the App

- Download a release
- Download the latest packaged release from the project’s GitHub Releases page.

### Available builds are typically generated for:

- macOS
- Windows
- Linux

## Build from source

### If you want to build locally:
- make install
- make setup
- make dev
- make build

### First Run

 On first launch, the app will prompt you to configure the connection settings.

#### You will need to provide:

- GitHub base URL
- GitHub personal access token
- optional refresh settings

The token is stored securely in the OS keychain when available. For unsigned builds, a plaintext fallback may be used.

- Configure GitHub Connection
- Open the Settings dialog.
- Enter your GitHub Enterprise base URL.
- Paste your GitHub PAT.
- Save the settings.
- Verify the app can fetch team data.

Example base URL:
[https://github.com/](https://github.com)


### Add Users and Groups

The dashboard can track:

- individual GitHub logins
- tracked GitHub teams using org/team-name format

The app will import the current roster for that team and keep it in sync with the saved settings.

### Select the PR Scope

After adding members or groups:

### Open the sidebar filter

- Select the users/groups you want to view
- Click Fetch
- Only the selected users/groups are queried for PR data.

### Fetching PRs
The app does not fetch automatically by default. It only fetches when you click Fetch.

This helps reduce unnecessary GitHub API usage and keeps the app predictable.

## Recommended Setup Checklist
- Confirm your GitHub Enterprise URL is correct
- Verify the PAT has access to the repositories you need
- Add your team members or org teams
- Select the right group of users
- Run an initial fetch
- Review PR states and take action

## Troubleshooting

- No PRs appear
  - Check that the selected users/groups are correct
  - Verify the PAT has repository access
  -Confirm the base URL matches your GitHub Enterprise host
- Rate limiting
  - Reduce how many users/groups are selected
  - Fetch less frequently
  - Avoid launching many large refreshes in a short span
- Authentication errors
  - Re-enter the token
  - Confirm the token is valid and not expired
  - Check that the host is correct for your GitHub instance