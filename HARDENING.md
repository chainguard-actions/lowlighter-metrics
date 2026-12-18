<!-- markdownlint-disable -->

# Hardening Report: lowlighter--metrics/v3.32

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lowlighter--metrics/v3.32** was hardened automatically. 3 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b): the composite step in action.yml expands workflow-controlled env vars without quotes. Examples: `cd $METRICS_ACTION_PATH` (from github.action_path); `for INPUT in $(echo $INPUTS | jq ...)` (INPUTS is toJson(inputs), all caller-supplied input values); `echo $INPUT >> .env`; `METRICS_SOURCE=$(echo $METRICS_ACTION | sed ...)` (from github.action); `[[ ! $METRICS_USE_PREBUILT_IMAGE =~ ... ]]` (from inputs.use_prebuilt_image); and `docker run ... --volume $GITHUB_EVENT_PATH:$GITHUB_EVENT_PATH ...` (an inherited env var). The shell splits and glob-expands these values, so it can change the arguments passed to commands. Wrap each expansion in double quotes, e.g. `cd "$METRICS_ACTION_PATH"`, `echo "$INPUTS" | jq ...`, `echo "$INPUT" >> .env`, `--volume "$GITHUB_EVENT_PATH:$GITHUB_EVENT_PATH"`.

Locations:

- `action.yml:1422`
- `action.yml:1438`
- `action.yml:1507`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 64976d2..006c76c 100644
--- a/action.yml
+++ b/action.yml
@@ -2,1404 +2,1041 @@
 # Inputs and configuration
 
 inputs:
-
   # ====================================================================================
   # 🗃️ Base content
-
   base:
     description: Base content
     default: <default-value>
-
   base_indepth:
     description: Indepth mode
     default: <default-value>
-
   base_hireable:
     description: Show `Available for hire!` in header section
     default: <default-value>
-
   base_skip:
     description: Skip base content
     default: <default-value>
-
   repositories:
     description: Fetched repositories
     default: <default-value>
-
   repositories_batch:
     description: Fetched repositories per query
     default: <default-value>
-
   repositories_forks:
     description: Include forks
     default: <default-value>
-
   repositories_affiliations:
     description: Repositories affiliations
     default: <default-value>
-
   repositories_skipped:
     description: Default skipped repositories
     default: <default-value>
-
   users_ignored:
     description: Default ignored users
     default: <default-value>
-
   commits_authoring:
     description: Identifiers that has been used for authoring commits
     default: <default-value>
-
   # ====================================================================================
   # 🧱 Core
-
   token:
     description: GitHub Personal Access Token
     required: true
-
   user:
     description: GitHub username
     default: <default-value>
-
   repo:
     description: GitHub repository
     default: <default-value>
-
   committer_token:
     description: GitHub Token used to commit metrics
     default: ${{ github.token }}
-
   committer_branch:
     description: Target branch
     default: <default-value>
-
   committer_message:
     description: Commit message
     default: <default-value>
-
   committer_gist:
     description: Gist id
     default: <default-value>
-
   filename:
     description: Output path
     default: <default-value>
-
   markdown:
     description: Markdown template path
     default: <default-value>
-
   markdown_cache:
     description: Markdown file cache
     default: <default-value>
-
   output_action:
     description: Output action
     default: <default-value>
-
   output_condition:
     description: Output condition
     default: <default-value>
-
   optimize:
     description: Optimization features
     default: <default-value>
-
   setup_community_templates:
     description: Community templates to setup
     default: <default-value>
-
   template:
     description: Template
     default: <default-value>
-
   query:
     description: Query parameters
     default: <default-value>
-
   extras_css:
     description: Extra CSS
     default: <default-value>
-
   extras_js:
     description: Extra JavaScript
     default: <default-value>
-
   github_api_rest:
     description: GitHub REST API endpoint
     default: <default-value>
-
   github_api_graphql:
     description: GitHub GraphQL API endpoint
     default: <default-value>
-
   config_timezone:
     description: Timezone for dates
     default: ""
-
   config_order:
     description: Plugin order
     default: <default-value>
-
   config_twemoji:
     description: Use twemojis
     default: <default-value>
-
   config_gemoji:
     description: Use GitHub custom emojis
     default: <default-value>
-
   config_octicon:
     description: Use GitHub octicons
     default: <default-value>
-
   config_display:
     description: Display width (for image output formats)
     default: <default-value>
-
   config_animations:
     description: Use CSS animations
     default: <default-value>
-
   config_base64:
     description: Base64-encoded images
     default: <default-value>
-
   config_padding:
     description: Output padding
     default: <default-value>
-
   config_output:
     description: Output format
     default: <default-value>
-
   config_presets:
     description: Configuration presets
     default: "
... (truncated)
```

Locations:

- `action.yml`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed source/app/action/run.sh without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/source/app/action/run.sh b/source/app/action/run.sh
index 551e9cf..4bd9ae2 100644
--- a/source/app/action/run.sh
+++ b/source/app/action/run.sh
@@ -29,7 +29,7 @@ sudo mkdir -p $METRICS_RENDERS
 echo "Renders output folder: $METRICS_RENDERS"
 
 # Source repository (picked from action name)
-METRICS_SOURCE=$(echo $METRICS_ACTION | sed -E 's/metrics.*?$//g' | sed -E 's/_//g')
+METRICS_SOURCE=$(echo "$METRICS_ACTION" | sed -E 's/metrics.*?$//g' | sed -E 's/_//g')
 echo "Source: $METRICS_SOURCE"
 
 # Version (picked from package.json)

```

Locations:

- `source/app/action/run.sh`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

Quoted every variable expansion that comes from the workflow in the composite step of action.yml, and made the same changes in source/app/action/run.sh, which mirrors that step. This covers cd "$METRICS_ACTION_PATH", which "$DEPENDENCY", printf '%s' "$INPUTS" | jq, printf '%s\n' "$INPUT" >> .env, sudo mkdir -p "$METRICS_RENDERS", echo "$METRICS_ACTION" | sed, echo "$METRICS_VERSION" | sed, the [[ "$METRICS_SOURCE" ]] and [[ "$METRICS_USE_PREBUILT_IMAGE" =~ ]] tests, the quoted expr match "$METRICS_VERSION" '.*-beta', and docker pull/inspect/build/run "$METRICS_IMAGE" with quoted --volume values. One expansion is left unquoted on purpose: the $(... | jq) list in the for-loop that builds .env. It has to split into one line per input, and jq's @uri encodes each value, so nothing in it can split or glob. I couldn't open the previous action.yml patch (prior/action.yml.patch was not available). Its visible part only removed blank lines, so the prior run.sh change (quoting $METRICS_ACTION) is reapplied here, along with the action.yml quoting above. Not changed: on the mirror, github.action no longer names lowlighter, so METRICS_SOURCE won't equal 'lowlighter'. The action will then build the image from the Dockerfile on each run instead of pulling ghcr.io/lowlighter/metrics. That is upstream's normal path for forks, so it should still work, just more slowly.

