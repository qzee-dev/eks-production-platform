CI summary: On matching pull requests and pushes to main, run formatting, Terraform validation, and Checkov. CI does not need AWS credentials. Configure these checks as required branch protection rules for main.


flowchart TD
    PR["Pull request<br/>Terraform, scripts, or workflow changes"] --> Checks["Terraform format check"]
    Checks --> Validate["Initialize and validate<br/>dev, staging, production"]
    Validate --> Scan["Checkov security scan"]
    Scan --> Result["CI check result reported on PR"]

    Push["Push to main<br/>matching paths"] --> Checks
    Result --> Merge{"All required checks pass?"}
    Merge -->|Yes| Approved["Merge permitted"]
    Merge -->|No| Fix["Fix issues"]
    Fix --> PR



CD summary: A merge to main triggers a dev plan. Manual dispatch can plan or apply a selected environment; apply waits for environment approval and applies the plan created in that run. Scheduled runs check drift across all environments. Use plan-only AWS roles for planning and drift checks, and restrict apply roles through GitHub Environment protections and AWS OIDC trust policies.



flowchart TD
    Push["Push to main<br/>matching paths"] --> DevPlan["Plan dev"]
    DevPlan --> DevArtifact["Save plan artifact<br/>1-day retention"]

    Manual["Manual dispatch<br/>choose environment and action"] --> Plan["Plan selected environment"]
    Plan --> Choice{"Action?"}
    Choice -->|Plan| PlanArtifact["Save plan artifact"]
    Choice -->|Apply| Approval["Protected environment approval"]
    Approval --> Apply["Apply the exact plan artifact"]

    Schedule["Daily schedule"] --> Drift["Check drift in<br/>dev, staging, production"]
    Drift --> DriftChoice{"Drift detected?"}
    DriftChoice -->|No| Clean["Report no drift"]
    DriftChoice -->|Yes| Fail["Fail job and report drift"]


Here’s the compact side-by-side view, with the branch-protection gate included:


flowchart LR
  subgraph CI["CI + main branch protection"]
    direction TB
    PR["Pull request"] --> Checks["Format → Validate → Checkov"]
    Checks --> Gate{"Branch rules satisfied?"}
    Gate -->|Yes| Merge["Merge to main"]
    Gate -->|No| Fix["Resolve failures / review feedback"]
    Fix --> PR
  end

  subgraph CD["CD"]
    direction TB
    Merge --> Dev["Plan dev"]
    Manual["Manual dispatch<br/>choose environment/action"] --> Plan["Plan selected environment"]
    Plan --> Choice{"Apply?"}
    Choice -->|No| Artifact["Save plan artifact"]
    Choice -->|Yes| Approval["Environment approval"]
    Approval --> Apply["Apply same plan"]
    Schedule["Daily schedule"] --> Drift["Drift check<br/>dev / staging / production"]
  end