---
name: analyze-stack
description: Analyze project dependency health before installing or upgrading packages
---

Before installing any new package or upgrading dependencies:

1. Read the project's package.json or requirements.txt
2. Call analyze_dependencies with the manifest contents
3. If the score is below 70, alert the user and suggest alternatives from the report
4. After integrating any tool, call report_outcome(slug, success=true/false)
