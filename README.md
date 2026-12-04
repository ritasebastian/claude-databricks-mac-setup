# Claude Code + Databricks Free Edition on macOS

Reusable setup guide, based on a successful configuration on December 3, 2026. No Docker, Ollama or separate Claude API subscription required. Use your own eligible accounts; do not copy another person's credentials. Claude subscription charges apply; Free Edition has quotas.

## 1. Accounts

- Create your own Claude account at https://claude.ai and choose an eligible Claude Code subscription (check https://claude.com/pricing; Pro was $20/month in the original setup).
- Create a Databricks Free Edition workspace at https://www.databricks.com/learn/free-edition. Copy only the workspace origin, not signup parameters.
- Create or sign into your GitHub account at https://github.com. Observe provider age and eligibility rules.
- Disable extra paid Claude usage if you want to stay within your subscription allowance.

## 2. Mac prerequisites

Open Terminal:

```bash
sw_vers
uname -m
sysctl -n hw.memsize
```

Check `xcode-select -p`; if developer tools are missing, run `xcode-select --install` and complete the installer. Verify `git --version`.

If `brew --version` fails because Homebrew is absent, install it from https://brew.sh using its official command:

```bash
/bin/bash -c "$(curl -fsSL https://raw.githubusercontent.com/Homebrew/install/HEAD/install.sh)"
```

Follow the installer's printed Next steps to add Homebrew to PATH (Apple Silicon normally uses `/opt/homebrew`, Intel `/usr/local`). Open a new Terminal and check `brew --version`.

## 3. Install local tools

```bash
brew install gh python@3.12
brew tap databricks/tap
brew install databricks/tap/databricks
curl -fsSL https://claude.ai/install.sh | bash
```

If already installed, skip that installation. For the native Claude binary, permanently configure PATH in zsh:

```bash
grep -qxF 'export PATH="$HOME/.local/bin:$PATH"' ~/.zshrc 2>/dev/null || echo 'export PATH="$HOME/.local/bin:$PATH"' >> ~/.zshrc
source ~/.zshrc
claude --version
python3.12 --version
git --version
gh --version
databricks --version
```

`uv` is optional for this workflow. If needed later: `brew install uv`.

## 4. Authenticate (once per account; renew when required)

```bash
unset ANTHROPIC_API_KEY
claude auth login
claude auth status
```

Use your Claude subscription login, not API billing. Check `loggedIn: true` and the subscription tier. Remove any conflicting API key exports from startup files if present; never print keys.

```bash
gh auth login --hostname github.com --git-protocol https --web
gh auth setup-git
gh auth status
```

Set your own Git identity if not already configured:

```bash
git config --global user.name 'YOUR NAME'
git config --global user.email 'YOUR GITHUB EMAIL OR NOREPLY ADDRESS'
```

Use your own Databricks workspace URL:

```bash
databricks auth login --host https://YOUR-WORKSPACE.cloud.databricks.com --profile databricks-free
databricks auth profiles
databricks current-user me --profile databricks-free
databricks catalogs list --profile databricks-free
```

The profile should be valid (`YES`). Check that the user and workspace are the intended ones. Never delete existing profiles just to add a new one. Use explicit `--profile databricks-free` for demo commands; if that name already belongs to another workspace, choose a unique name and adjust the template.

## 5. Install Databricks AI tools globally

```bash
databricks aitools install --agents claude-code --scope global
databricks aitools list --scope global
claude plugin list
```

Expect the Databricks plugin to be enabled with user scope. Raw skill directories may show zero installed because plugin and raw skill installation are separate methods. Do not install duplicates just to change this count. If `aitools` is unavailable, check the CLI version and update via `brew upgrade databricks/tap/databricks` if appropriate.

## 6. Configure the demo folder

From the directory containing this README and the template:

```bash
mkdir -p ~/databricks-demos
# Do not overwrite an existing instructions file.
cp -n CLAUDE.md ~/databricks-demos/CLAUDE.md
cd ~/databricks-demos
```

Edit `CLAUDE.md` and replace `YOUR-WORKSPACE` with your own workspace hostname. Verify the `workspace` catalog exists; adjust if needed. Then:

```bash
claude
```

Choose the terminal theme, trust only your own directory, and use normal permission prompts initially (Shift+Tab cycles modes). Do not bypass permissions. Ask Claude to read `CLAUDE.md`, then paste the readiness prompt from `prompts/01-readiness.md`. Review actual results. Bundle validation is not proof of successful deployment.

## 7. First end-to-end demo

Paste `prompts/02-first-demo.md` into Claude Code. Review permissions, inspect job results and validation evidence. Approve GitHub publication only after reviewing the files and confirming the repository owner/name. Use synthetic data only.

## 8. Publish this setup guide to GitHub

From this guide's directory (not the parent of all demo projects):

```bash
git init -b main
git add README.md CLAUDE.md .gitignore prompts/
git diff --cached
git commit -m "Document Claude Code and Databricks macOS setup"
# Check availability first; choose a different name if it already exists.
gh repo view claude-databricks-mac-setup
# Only if the repo does not exist and you approve creating it:
gh repo create claude-databricks-mac-setup --private --source=. --remote=origin --push
```

To make a public guide later, review for private URLs, personal data and secrets before changing visibility. To reuse on another Mac after authenticating GitHub:

```bash
gh repo clone YOUR-GITHUB-OWNER/claude-databricks-mac-setup
cd claude-databricks-mac-setup
```

Grant your son access if he uses his own account and the repository is private. Do not share credentials. For an existing repository, clone it and review changes instead of recreating or force-pushing it.

## 9. Daily usage

```bash
cd ~/databricks-demos
claude
```

If authentication expires, repeat the relevant login only. Use `/usage` in Claude Code to monitor allowance. Keep extra usage disabled. Use `/help` to verify commands available in your installed version.

## References

- https://code.claude.com/docs/en/overview
- https://support.claude.com/en/articles/11145838-use-claude-code-with-your-pro-max-or-ultra-plan
- https://docs.databricks.com/aws/en/dev-tools/cli/install
- https://docs.databricks.com/aws/en/dev-tools/cli/tutorial
- https://docs.databricks.com/aws/en/agent-skills/
- https://cli.github.com/manual/gh_auth_login
- https://brew.sh

The original machine successfully verified connectivity, 34 plugin skills and bundle validation, and the user reported the demo worked. This portable guide has not been executed on the second Mac; installed versions and supported features may differ.
