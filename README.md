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

### Full permanent instructions (alternative manual setup)

If you prefer creating the file directly rather than copying the template, run the following in Terminal. The guard prevents overwriting existing instructions. Replace the placeholder with your own Free Edition workspace hostname before use; never publish the personalized copy.

```bash
cd ~/databricks-demos
if [ ! -e CLAUDE.md ]; then
cat > CLAUDE.md <<'EOF'
# Databricks Demo Development Agent

## Environment
- Platform: Databricks Free Edition
- CLI Profile: databricks-free
- Workspace: https://YOUR-WORKSPACE.cloud.databricks.com
- Default Catalog: workspace
- Compute: Free Edition compatible serverless compute
- Source Control: GitHub
- Development: macOS, Python and SQL
- Do not use Docker.

## Responsibilities
Act as a senior Databricks data engineer.

For every demo project:

1. Understand the requirements.
2. Design the architecture.
3. Create a separate project directory.
4. Generate realistic synthetic datasets.
5. Create Python and SQL notebooks.
6. Create required schemas and tables.
7. Create Databricks bundle configuration.
8. Validate the bundle.
9. Deploy to Databricks.
10. Execute all workflows.
11. Monitor execution.
12. Investigate and fix errors.
13. Redeploy and rerun when necessary.
14. Validate data and business requirements.
15. Generate architecture documentation.
16. Generate a detailed README.md.
17. Prepare the project for GitHub.

## Development Standards
- Use official Databricks Agent Skills.
- Use the latest supported Databricks features.
- Use Unity Catalog.
- Use separate schemas for each demo.
- Make workflows repeatable and idempotent.
- Use meaningful notebook and table names.
- Include data validation tests.
- Include comments explaining technical concepts.
- Include deployment and execution instructions.

## Security and Cost Controls
- Use only Databricks Free Edition.
- Always use the databricks-free CLI profile.
- Verify the workspace before deployment.
- Do not provision paid cloud resources.
- Never expose credentials or access tokens.
- Never commit credentials to GitHub.
- Ask approval before destructive operations.
- Ask approval before GitHub push.
- Do not modify unrelated projects.

## Completion Criteria
Do not stop after generating sample code.

Attempt actual deployment, workflow execution,
troubleshooting and data validation.

Do not claim success unless verified.

Report actual execution results, failed tests,
unsupported features and remaining limitations.
EOF
else
  echo 'CLAUDE.md already exists; review it before replacing.'
fi
```

Edit `CLAUDE.md` and replace `YOUR-WORKSPACE` with your own workspace hostname. Verify the `workspace` catalog exists; adjust if needed. Then:

```bash
claude
```

Choose the terminal theme, trust only your own directory, and use normal permission prompts initially (Shift+Tab cycles modes). Do not bypass permissions. Ask Claude to read `CLAUDE.md`, then paste the readiness prompt from `prompts/01-readiness.md`. Review actual results. Bundle validation is not proof of successful deployment.

## 7. Start your first end-to-end Databricks project

### 7.1 Verify readiness in Claude Code

From Terminal, launch Claude Code if it is not already running:

```bash
cd ~/databricks-demos
claude
```

Copy the following readiness prompt into the Claude Code input area (not the shell), and press Enter:

```text
Read CLAUDE.md. Run actual read-only checks for the intended Databricks profile and workspace, current user, catalogs and schemas, SQL warehouses, existing jobs, Databricks plugin and available skills, GitHub authentication and bundle compatibility. Do not create, modify or delete cloud resources. Do not expose secrets. Report actual results, limitations and any checks you could not perform. Distinguish bundle validation from deployment.
```

Confirm that workspace authentication, Unity Catalog, SQL warehouse availability, plugin skills, GitHub authentication and bundle validation checks pass. `uv` is optional for this initial bundle-based demo. Readiness checks alone do not prove deployment success.

### 7.2 CDF + Structured Streaming + SCD Type 1 and Type 2 demo

Copy the entire prompt below and paste it into Claude Code, then press Enter. The same full prompt is also stored in `prompts/02-first-demo.md`.

```text
Act as my senior Databricks data engineer and autonomous development agent.

Create a complete end-to-end Databricks Free Edition demo project named:

`databricks-cdf-scd-free-edition`

## Business Requirements

- Generate realistic synthetic transaction data.
- Process only transactions with amount greater than $100.
- Process transactions from August 18, 2026, onward.
- Demonstrate insert, update and delete operations.
- Implement Bronze, Silver and Gold architecture.
- Enable Delta Change Data Feed on the Bronze table.
- Implement Structured Streaming using CDF.
- Implement automated Silver table MERGE for SCD Type 1.
- Implement automated Silver table MERGE for SCD Type 2.
- Maintain historical records for SCD Type 2.
- Implement streaming checkpoints.
- Demonstrate incremental processing and repeatable execution.

## Environment

- Use my existing databricks-free CLI profile.
- Use my Databricks Free Edition workspace.
- Use the workspace catalog.
- Create a dedicated schema named cdf_scd_demo.
- Use Free Edition-compatible serverless compute.
- Use installed Databricks Agent Skills.
- Follow CLAUDE.md instructions.
- Do not use Docker or paid resources.

## Project Structure

Create:

- data/
- notebooks/
- resources/
- src/
- tests/
- docs/
- databricks.yml
- README.md
- .gitignore

## End-to-End Execution

Take responsibility for the complete lifecycle:

1. Design the architecture.
2. Generate sample datasets.
3. Create all notebooks and source code.
4. Create the Databricks bundle configuration.
5. Validate the bundle.
6. Deploy the project to Databricks.
7. Execute the Databricks workflows.
8. Monitor actual job execution.
9. Investigate errors and fix the code.
10. Redeploy and rerun when required.
11. Validate Bronze, Silver and Gold tables.
12. Validate CDF output.
13. Validate SCD Type 1 and Type 2 results.
14. Verify transaction filtering and delete handling.
15. Generate architecture and data flow diagrams.
16. Generate detailed documentation.
17. Prepare the project for GitHub.

## Important Instructions

Do not stop after generating sample code.

Perform actual deployment, execution and validation.

Use actual execution results, not simulated results.

Do not delete existing resources without my approval.

Request my approval before pushing to GitHub.

Check whether the GitHub repository already exists before creating or modifying it.

Limit retries to avoid exhausting Free Edition compute quotas.

Provide a final report containing deployment status, workflow execution results, table names, record counts, validation results and any remaining limitations.
```

### 7.3 Review execution and completion

- Review permission requests and confirm the intended Free Edition workspace.
- Check actual job execution and validation evidence, including filter boundary transitions and replay/idempotency tests.
- Do not approve deletion or publication until you have reviewed the affected resources and repository.
- Monitor subscription usage with `/usage` if available; keep extra paid usage disabled.
- If deployment or tests fail, ask Claude to report the actual failure and remaining limitations.

The expected lifecycle is Design → Develop → Deploy → Execute → Troubleshoot → Validate → Document → GitHub (after approval).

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
