# Code-quality analysis on a PR

Reference for `exura`. Analyzers report on a PR in up to four places: a **status check**, a **bot summary comment**, a **bot review** with a body and inline threads, and the **analyzer's own API**. Read all that exist for the PR's head SHA. Placeholders: `OWNER/REPO`, `NUMBER`, `HEAD_SHA`, `CHECK_RUN_ID`, `KEY` (the analyzer's project key) and `FILE_KEY`.

Credentials come from the environment or the tool's own login; never print a token. A refused token (401/403) is a gap in reading, not an absence of findings: fall back to the check run and the bot comments, and say what could not be read.

## Find what runs

- Checks: `gh pr checks NUMBER --repo OWNER/REPO` and `statusCheckRollup`. Typical names: "Codacy Static Code Analysis", "SonarCloud Code Analysis", "SonarQube Code Analysis".
- Bot authors on comments, reviews and inline comments: `codacy-production[bot]`, `sonarqubecloud[bot]`, `sonarcloud[bot]` and similar.
- Configuration: `.codacy.yml`, `.codacy/`, `sonar-project.properties`, and the analyzer steps in CI.
- An analyzer that is configured but whose check failed, is still pending or never ran on the head is itself an open item.

## Check runs, for any analyzer

```sh
gh api "repos/OWNER/REPO/commits/HEAD_SHA/check-runs?per_page=100" --jq '.check_runs[] | {id, name, status, conclusion, title: .output.title, summary: .output.summary}'
gh api --paginate "repos/OWNER/REPO/check-runs/CHECK_RUN_ID/annotations?per_page=100"
```

The title says whether the analysis passed; the summary often lists the issues and metrics; the annotations give the file, line and message of each new issue.

## Codacy

What the bot posts:

- **Summary comment** ("Up to standards" or "Not up to standards"): new issues, duplication (clones), complexity and coverage. Codacy rewrites it on every push.
- **AI Reviewer review**: an overview, a "Test suggestions" checklist, a "Prompt proposal for missing tests", "Low confidence findings", and inline threads labelled with a risk level.
- **Inline comments** for issues on changed lines.

Query Codacy itself, preferring the first tool that works. The Codacy Cloud CLI (`@codacy/codacy-cloud-cli`) installs the `codacy` command:

```sh
codacy pull-request gh OWNER REPO NUMBER --output json   # summary, new issues, duplication, complexity
codacy pull-request gh OWNER REPO NUMBER --diff          # diff annotated with the new issues
codacy pull-request gh OWNER REPO NUMBER --issue ISSUE_ID
codacy pull-request gh OWNER REPO NUMBER --reanalyze-and-wait
```

The Codacy MCP tools and the API work too (`GET https://app.codacy.com/api/v3/analysis/organizations/gh/OWNER/repositories/REPO/pull-requests/NUMBER/issues?status=new` with the `api-token` header). Do not use the CLI's ignore options (`--ignore-issue`, `--ignore-all-false-positives`) unless the user asked for that specific action.

To check before pushing, the Codacy Analysis CLI runs the same tools locally (`codacy-analysis analyze`). A local run does not replace the analysis of the PR.

## SonarQube Cloud and SonarQube Server

What the bot posts: a **Quality Gate comment** (passed or failed) with new issues, accepted issues, security hotspots, coverage on new code and duplication on new code, or a notice that the last analysis failed.

The project key comes from `sonar.projectKey`, the CI step, or the `id=` in the bot's dashboard link. The host is `https://sonarcloud.io` for SonarQube Cloud, or the server's URL. Public projects can be read without a token; otherwise send `Authorization: Bearer $SONAR_TOKEN`. A private project read without a token answers 404 "Project doesn't exist": that is missing access, not a missing project.

```sh
curl -s "https://sonarcloud.io/api/qualitygates/project_status?projectKey=KEY&pullRequest=NUMBER"
curl -s "https://sonarcloud.io/api/measures/component?component=KEY&pullRequest=NUMBER&metricKeys=new_violations,new_duplicated_lines_density,new_duplicated_blocks,new_security_hotspots,new_coverage"
curl -s "https://sonarcloud.io/api/issues/search?componentKeys=KEY&pullRequest=NUMBER&resolved=false&ps=500&p=1"
curl -s "https://sonarcloud.io/api/hotspots/search?projectKey=KEY&pullRequest=NUMBER&status=TO_REVIEW"
curl -s "https://sonarcloud.io/api/duplications/show?key=FILE_KEY&pullRequest=NUMBER"
```

Walk every page of `issues/search` (`p` up to `paging.total`). Use `duplications/show` on each file the measures or the issues point at to locate the repeated blocks.

## What counts as done

- Issues: the analyzer's new-issue count for the PR is zero on the final head, or each remaining issue has a published disagreement the user accepted.
- Duplication: the PR adds no duplicated block. The fix is one shared implementation; tests and fixtures count too.
- Hotspots: each one reviewed, with a fix or an evidence-based explanation.
- Gate: passing on the final head. A failed, pending or stale analysis is not a pass.
- Test suggestions and checklist items: ticked with proof, or left unchecked with a comment saying why; each one has its own comment on the PR.
