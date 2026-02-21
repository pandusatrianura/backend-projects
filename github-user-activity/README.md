# GitHub User Activity

Use the GitHub API to fetch user activity and display it in the terminal.

In this project, you will build a simple command-line interface (CLI) to fetch
the recent activity of a GitHub user and display it in the terminal. This
project helps you practice working with APIs, handling JSON data, and building
CLI applications.

## Requirements

The application should:

- Run from the command line and accept a GitHub username as an argument.
- Fetch the user's recent activity using the GitHub API.
- Display the activity in the terminal.
- Handle errors gracefully (invalid usernames, API failures, etc.).
- Avoid external libraries or frameworks for HTTP requests.

### Usage

Provide the GitHub username as an argument when running the CLI:

```bash
github-activity <username>
```

### API Endpoint

Use the following endpoint to fetch the user's activity:

```text
https://api.github.com/users/<username>/events
```

Example:

```text
https://api.github.com/users/pandusatrianura/events
```

### Example Output

```text
- PullRequestEvent in pandusatrianura/kasir_api_service
───────────────────────────────────────────────────────
- Pushed 0 commit(s) to pandusatrianura/kasir_api_service
─────────────────────────────────────────────────────────
- Pushed 0 commit(s) to pandusatrianura/kasir_web_app
─────────────────────────────────────────────────────
- Created branch in pandusatrianura/kasir_web_app
- ...
```

Learn more about the GitHub API:

```text
https://docs.github.com/en/rest/activity/events?apiVersion=2022-11-28
```
