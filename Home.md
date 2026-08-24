# Team PR Dashboard

A desktop app for tracking outstanding GitHub pull requests for a team across a GitHub Enterprise instance.

## Overview

Team PR Dashboard helps you quickly see which pull requests are still open for the people you care about, without needing to manually search each repository. It is especially useful for team leads and contributors who want a single view of work in progress.

## The app supports:

- tracking individual team members
- tracking GitHub teams via org/team-slug
- filtering by selected users and groups
- showing open PRs and review state
- approval / closure actions directly from the dashboard
- persistence of GitHub connection settings and local preferences

##Features

- Search and list open PRs authored by tracked users
- Support for GitHub Enterprise URLs
- Team and group-based tracking
- Review status indicators:
  - awaiting review
  - approved
  - changes requested
- Lightweight desktop UI built with Tauri
- Local settings stored in the OS app config directory
- PAT stored in the OS keychain when available

## Tech Stack

- Tauri v2
- Rust backend
- Plain HTML/CSS/JavaScript frontend
- GitHub REST API integration
- GitHub Enterprise compatible

## Quick Start

- Open the app.
- Enter your GitHub Enterprise base URL.
- Add your GitHub personal access token.
- Add team members and/or groups to track.
- Select the people/groups you want to include.
- Click Fetch to load PR data.

## Typical Workflow

- Add users or groups in Settings
- Select the desired team scope
- Fetch open PRs
- Review the list of outstanding work
- Approve or close PRs as needed
- Refresh the view when required

## Repo Structure

- ui — frontend files
- src-tauri — Rust backend and Tauri configuration
- README.md — project overview and setup guide
- ENGINEERING.md — architecture and project notes
- build.yml — release build workflow

## Security Notes
- The GitHub token is never returned to the frontend
- Tokens are stored in the OS keychain when available
- GitHub API calls are handled in Rust rather than from the browser layer

## Project Status

 - This project is a desktop dashboard for monitoring team pull request activity and helping teams keep PRs visible and actionable.
