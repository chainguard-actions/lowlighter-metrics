<!-- markdownlint-disable -->

# Hardening Report: lowlighter--metrics/v3.34

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **lowlighter--metrics/v3.34** was hardened automatically. 1 finding(s) were identified and resolved across 2 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (b) violation in the composite step in action.yml (run: block at line 1487). Several env vars that hold workflow-controlled data are expanded without quotes. METRICS_ACTION_PATH comes from github.action_path and is used as `cd $METRICS_ACTION_PATH`. INPUTS comes from toJson(inputs) and is used as `for INPUT in $(echo $INPUTS | jq -r ...)` and `echo $INPUT >> .env`. METRICS_ACTION comes from github.action and is used as `METRICS_SOURCE=$(echo $METRICS_ACTION | sed ...)`. The inherited GITHUB_EVENT_PATH is used in `docker run --init --rm --volume $GITHUB_EVENT_PATH:$GITHUB_EVENT_PATH ...`. Each of these must be double-quoted (e.g. "$METRICS_ACTION_PATH", "$INPUTS", "$INPUT", "$METRICS_ACTION", "$GITHUB_EVENT_PATH").

Locations:

- `action.yml:1491`
- `action.yml:1507`
- `action.yml:1508`
- `action.yml:1519`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection

**Notes:**

I added double quotes around the variables in the composite run step in action.yml: "$METRICS_ACTION_PATH" in cd, "$METRICS_ACTION" via printf before the sed, and "$GITHUB_EVENT_PATH", "$METRICS_RENDERS" and "$METRICS_IMAGE" in docker run, docker pull, docker inspect, docker build and mkdir. The inputs loop now feeds "$INPUTS" to jq through printf and reads the result line by line with while-read, writing each line to .env with printf '%s\n' "$INPUT". It writes the same lines as before, because jq @uri-encodes every value so no spaces or wildcards can appear in them. Nothing has been run or tested. One thing outside this finding: the step chooses the image by the owner name in github.action. Under the mirror that name isn't 'lowlighter', so the action takes its 'forked' path and builds the image from the Dockerfile instead of pulling the pre-built ghcr.io/lowlighter/metrics image. That makes runs slower but should still work. I left it as upstream wrote it.

### Iteration 2

**Fixes applied:** script-injection

**Notes:**

I added double quotes around $METRICS_SOURCE (line 1533) and $METRICS_USE_PREBUILT_IMAGE (line 1535) inside the bash [[ ]] tests in action.yml. Behaviour doesn't change: in [[ ]], quotes on the left side of == or =~ don't affect the match, and the pattern on the right side is untouched. I didn't test it. The step stays bash-only, since [[ ]] is a bash construct and the step already used it. I didn't change source/app/action/run.sh, which has the same two unquoted tests (and an unquoted echo $METRICS_ACTION), because the finding only covered action.yml.

