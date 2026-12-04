<!-- markdownlint-disable -->

# Hardening Report: clouatre-labs--setup-goose-action/v1.0.8

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clouatre-labs--setup-goose-action/v1.0.8** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): 'Check platform' step interpolates ${{ runner.os }} directly in the run script: `if [ "${{ runner.os }}" != "Linux" ]; then` and in the error echo. Pass it through env and read "$RUNNER_OS" instead.

Locations:

- `action.yml:39`
- `action.yml:40`

### script-injection (severity: high)

Rule (a): 'Resolve version' step interpolates inputs straight into the run script: `VERSION="${{ inputs.version }}"` and `if [ "${{ inputs.check-latest }}" = "true" ]`. An attacker-controlled input can break out of the quotes and run commands. Pass them through env vars and quote them when used.

Locations:

- `action.yml:50`
- `action.yml:52`

### script-injection (severity: high)

Rule (a): 'Install Goose' step interpolates expressions directly in the run script: `VERSION="${{ steps.resolve-version.outputs.version }}"` (this output comes from inputs.version) and `ARCH="${{ runner.arch }}"`. Use env vars instead.

Locations:

- `action.yml:101`
- `action.yml:111`

### github-env-injection (severity: high)

'Resolve version' step writes VERSION to $GITHUB_OUTPUT without the printf '%s' | tr -d '\n\r' step: `echo "version=$VERSION" >> $GITHUB_OUTPUT`. VERSION comes from inputs.version, and that value is not validated when check-latest is false. A newline in it can add extra output entries.

Locations:

- `action.yml:82`

### github-env-injection (severity: high)

'Setup PATH' step writes the inherited process env var $HOME to $GITHUB_PATH and $GITHUB_OUTPUT without the tr -d '\n\r' step: `echo "$HOME/.local/bin" >> $GITHUB_PATH` and `echo "path=$HOME/.local/bin" >> $GITHUB_OUTPUT`. A composite action inherits HOME from the calling workflow, so the check treats it as workflow-controlled.

Locations:

- `action.yml:135`
- `action.yml:136`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.version }}" appears directly in run: block of step "Resolve version"; move to env: map

Locations:

- `action.yml:50`

### static-inline-injection (severity: high)

shell injection: expression "${{ inputs.check-latest }}" appears directly in run: block of step "Resolve version"; move to env: map

Locations:

- `action.yml:52`

### prior-fix (severity: high)

Carried forward from this version's previous harden, which fixed it; fix it again unless the code no longer has the problem. The previous harden changed action.yml without recording a finding for it, and this analysis reported nothing there. Re-apply its security changes unless the code no longer needs them. The previous patch:
```diff
diff --git a/action.yml b/action.yml
index 44206f6..ad8db8e 100644
--- a/action.yml
+++ b/action.yml
@@ -1,14 +1,12 @@
 name: 'Setup Goose CLI'
 description: 'Install and cache Goose AI agent for GitHub Actions workflows'
 author: 'Hugues Clouâtre'
-
 keywords:
   - ai
   - ai-agent
   - goose
   - automation
   - cli
-
 inputs:
   version:
     description: 'Version of Goose to install. Examples: 1.19.1, 1.15.0. Defaults to latest stable if unset. Ignored when check-latest is true.'
@@ -18,7 +16,6 @@ inputs:
     description: 'Fetch and install the absolute latest Goose release from GitHub. When true, the version input is ignored.'
     required: false
     default: 'false'
-
 outputs:
   goose-version:
     description: 'Installed Goose version'
@@ -29,76 +26,62 @@ outputs:
   cache-hit:
     description: 'Whether the Goose binary was restored from cache'
     value: ${{ steps.cache-goose.outputs.cache-hit == 'true' && 'true' || 'false' }}
-
 runs:
   using: 'composite'
   steps:
     - name: Check platform
       shell: bash
+      env:
+        RUNNER_OS: ${{ runner.os }}
       run: |
-        if [ "${{ runner.os }}" != "Linux" ]; then
-          echo "::error::This action only supports Linux runners. Current OS: ${{ runner.os }}"
+        if [ "$RUNNER_OS" != "Linux" ]; then
+          echo "::error::This action only supports Linux runners. Current OS: $RUNNER_OS"
           exit 1
         fi
-
     - name: Resolve version
       id: resolve-version
       shell: bash
       env:
         GH_TOKEN: ${{ github.token }}
-      run: | # zizmor: ignore[template-injection]
-        VERSION="${{ inputs.version }}"
-        
-        if [ "${{ inputs.check-latest }}" = "true" ]; then
-          echo "::group::Checking for latest Goose version"
-          
-          # Query GitHub API for latest release using gh CLI
-          LATEST_TAG=$(gh api repos/aaif-goose/goose/releases/latest --jq .tag_name)
-          
-          if [ $? -ne 0 ]; then
-            echo "::error::Failed to query GitHub API for latest release"
-            exit 1
-          fi
-          
-          # Remove 'v' prefix if present
-          LATEST_VERSION="${LATEST_TAG#v}"
-          
-          if [ -z "$LATEST_VERSION" ] || [ "$LATEST_VERSION" = "null" ]; then
-            echo "::error::Failed to extract latest version from GitHub API response"
-            exit 1
-          fi
-          
-          # Validate version format (supports pre-release tags like 1.20.0-beta)
-          if ! [[ "$LATEST_VERSION" =~ ^[0-9]+\.[0-9]+\.[0-9]+(-.+)?$ ]]; then
-            echo "::error::Invalid version format from API: '$LATEST_VERSION'"
-            exit 1
-          fi
-          
-          echo "Latest version: $LATEST_VERSION"
-          VERSION="$LATEST_VERSION"
-          echo "::endgroup::"
-        fi
-        
-        echo "version=$VERSION" >> $GITHUB_OUTPUT
-
+        INPUT_VERSION: ${{ inputs.version }}
+        INPUT_CHECK_LATEST: ${{ inputs.check-latest }}
+      run: "VERSION=\"$INPUT_VERSION\"\n\nif [ \"$INPUT_CHECK_LATEST\" = \"true\" ]; then\n  echo \"::group::Checking for latest Goose version\"\n  \n  # Query GitHub API for latest release using gh CLI\n  LATEST_TAG=$(gh api repos/aaif-goose/goose/releases/latest --jq .tag_name)\n  \n  if [ $? -ne 0 ]; then\n    echo \"::error::Failed to query GitHub API for latest release\"\n    exit 1\n  fi\n  \n  # Remove 'v' prefix if present\n  LATEST_VERSION=\"${LATEST_TAG#v}\"\n  \n  if [ -z \"$LATEST_VERSION\" ] || [ \"$LATEST_VERSION\" = \"null\" ]; then\n    echo \"::error::Failed to extract latest version from GitHub API response\"\n    exit 1\n  fi\n  \n  # Validate version format (supports pre-release tags like 1.20.0-beta)\n  if ! [[ \"$LATEST_VERSION\" =~ ^[0-9]+\\.[0-9]+\\.[0-9]+(-.+)?$ ]]; then\n    echo \"::error::Invalid version format from API: '$LATEST_VERSION'\"\n    exit 1\n  fi\n  \n  echo \"Latest version: $LATEST_VERSION\"\n  VERSION=\"$LATEST_VERSION\"\n  echo \"::endgroup::\"\nfi\n\nsafe_version=$(printf '%s' \"$VERSION\" | tr -d '\\n\\r')\necho \"version=$safe_version\" >
... (truncated)
```

Locations:

- `action.yml`

## Iteration Notes

### Iteration 1

**Fixes applied:** script-injection, github-env-injection, static-inline-injection, prior-fix

**Notes:**

All findings were in action.yml.
- Script injection: the `${{ }}` expressions in the run: blocks for runner.os, inputs.version, inputs.check-latest, the resolve-version output and runner.arch now go through the step's env: block. The scripts read them as quoted shell variables ($RUNNER_OS, $INPUT_VERSION, $INPUT_CHECK_LATEST, $RESOLVED_VERSION, $RUNNER_ARCH).
- Output/PATH injection: before anything is written to GITHUB_OUTPUT or GITHUB_PATH, newlines are stripped from the version value and from the $HOME/.local/bin path using printf '%s' | tr -d '\n\r'. The GITHUB_OUTPUT and GITHUB_PATH file variables are now quoted too.
- Removed the zizmor ignore comments, since the problems they were hiding are now fixed.
- This re-applies the same security changes as the previous harden (the prior-fix finding).
- No other behaviour changed. I did not run the action to test the edits.

