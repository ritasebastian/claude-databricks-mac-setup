# Databricks Demo Development Agent

- Use Databricks Free Edition only, profile `databricks-free`, expected host `https://YOUR-WORKSPACE.cloud.databricks.com` and catalog `workspace` (verify before use).
- Use native macOS, Python, SQL, PySpark, official Databricks plugin and supported serverless compute. No Docker or paid resources.
- Create a separate directory and schema for each demo. Use synthetic data only.
- Develop notebooks, sample data, tests, bundle configuration, README and architecture documentation as appropriate.
- Validate, deploy, execute, monitor, troubleshoot and verify actual results. Use explicit CLI profile and verify target before any deployment. Limit retries to avoid quota exhaustion.
- Make workflows repeatable and idempotent. Do not claim success without execution evidence; distinguish unsupported features and incomplete steps.
- Never read or disclose secrets unnecessarily. Never commit credentials or personal workspace configuration. Do not use production resources.
- Ask for approval before destructive actions, overwrites of existing projects, GitHub repository creation or pushes. Do not alter unrelated projects.
- Report created resources, job run status, validation results, limitations and GitHub status.
