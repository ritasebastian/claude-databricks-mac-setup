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
