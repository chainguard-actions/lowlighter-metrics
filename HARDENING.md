<!-- markdownlint-disable -->

# Hardening Report: lowlighter--metrics/v3.33

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lowlighter--metrics/v3.33** was hardened automatically. 2 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the composite step's run: block in action.yml (starts at line 1483). Several env vars that come from the workflow are expanded without double quotes. INPUTS (${{ toJson(inputs) }}) is used as `for INPUT in $(echo $INPUTS | jq -r ...)` and then `echo $INPUT >> .env`. METRICS_ACTION_PATH (${{ github.action_path }}) is used as `cd $METRICS_ACTION_PATH`. METRICS_ACTION (${{ github.action }}) is used as `METRICS_SOURCE=$(echo $METRICS_ACTION | sed ...)`. METRICS_USE_PREBUILT_IMAGE (${{ inputs.use_prebuilt_image }}) is used as `[[ ! $METRICS_USE_PREBUILT_IMAGE =~ ... ]]`. Derived values are also unquoted: $METRICS_IMAGE, $METRICS_VERSION and $GITHUB_EVENT_PATH in the docker run/build/inspect commands. Every one of these expansions should be double-quoted.

Locations:

- `action.yml:1483`
- `action.yml:1508`
- `action.yml:1492`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index d35035d..6366f84 100644
--- a/action.yml
+++ b/action.yml
@@ -2,1469 +2,1089 @@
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

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, prior-fix

**Notes:**

I double-quoted every variable expansion the finding named in the composite run step of action.yml. That covers METRICS_ACTION_PATH, METRICS_ACTION, METRICS_USE_PREBUILT_IMAGE, METRICS_SOURCE, METRICS_VERSION (including inside the nested expr), METRICS_RENDERS, METRICS_IMAGE and GITHUB_EVENT_PATH, in the cd, sed, [[ ]], docker pull/inspect/build/run and mkdir commands. This puts back the security changes from the previous harden. The input-to-.env loop used to split an unquoted jq output; it now reads INPUTS through printf '%s' and a `while IFS= read -r` loop, and skips empty lines. jq URI-encodes each value, so no entry contains whitespace or glob characters, and the lines written to .env are the same as before. I didn't run the action after these changes. I made no other behavioural changes.

