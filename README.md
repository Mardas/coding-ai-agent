# coding-ai-agent
Simple ai agent for learning how to build AI Agents

## Claude Code on GitHub (setup steps)

These are the steps used to connect Claude Code to this repository through GitHub Actions.

1. Install the GitHub CLI and log in:
   ```
   brew install gh
   gh auth login
   ```
2. Install Claude Code (native installer or npm):
   ```
   curl -fsSL https://claude.ai/install.sh | bash
   ```
3. Start Claude Code in the project folder:
   ```
   cd /path/to/coding-ai-agent
   claude
   ```
4. Inside Claude Code, run the setup command:
   ```
   /install-github-app
   ```
   This installs the Claude GitHub App on the repository, adds the `CLAUDE_CODE_OAUTH_TOKEN` secret, and creates the workflow files in `.github/workflows/`:
   - `claude.yml` runs Claude when someone mentions `@claude` in an issue, a PR comment, or a PR review.
   - `claude-code-review.yml` runs an automatic code review on every new or updated pull request.
5. Commit and push the workflow files to `main` (or merge them through a pull request, as was done here).
6. Check that the secret exists:
   ```
   gh secret list
   ```

### How to use it

- In any issue or pull request comment, write `@claude` followed by your request, for example `@claude explain what this function does`.
- Opening or updating a pull request starts the automatic review.
- Progress and logs are visible in the repository's **Actions** tab.

### Notes

- The API key (token) is stored only as a GitHub secret. Never put it in code or in this README.
- Each run uses tokens from your Claude account.
- The GitHub App needs to stay installed on the repository for the workflows to work.
