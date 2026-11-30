<!-- markdownlint-disable -->

# Hardening Report: clouatre-labs--setup-goose-action/v1.0.10

> This file was generated automatically by the hardening agent.

**Policy SHA:** `374911c4be584df24e6da57af2d990570ef0f859`

**Test Policy SHA:** `843adf9e4b8f85d0c08b27b9d0b09dd094b54702`

**Harden Agent Version:** `2`

Action **clouatre-labs--setup-goose-action/v1.0.10** was hardened automatically. 8 finding(s) were identified and resolved across 1 iteration(s).

## Findings Fixed

### script-injection (severity: high)

Rule (a): the 'Check platform' step puts a ${{ runner.os }} expression straight into the run script: `if [ "${{ runner.os }}" != "Linux" ]; then` and `echo "::error::... Current OS: ${{ runner.os }}"`. Use the $RUNNER_OS env var, in double quotes, instead.

Locations:

- `action.yml:39`
- `action.yml:40`

### script-injection (severity: high)

Rule (a): the 'Resolve version' step puts input expressions straight into the run script: `VERSION="${{ inputs.version }}"` and `if [ "${{ inputs.check-latest }}" = "true" ]`. A caller who controls these inputs can inject shell commands. Pass them through env: and reference them in double quotes.

Locations:

- `action.yml:50`
- `action.yml:52`

### script-injection (severity: high)

Rule (a): the 'Install Goose' step puts expressions straight into the run script: `VERSION="${{ steps.resolve-version.outputs.version }}"` and `ARCH="${{ runner.arch }}"`. The step output comes from inputs.version and is substituted before the shell runs. Pass both through env: and use "$RUNNER_ARCH".

Locations:

- `action.yml:101`
- `action.yml:111`

### github-env-injection (severity: high)

The 'Resolve version' step builds VERSION from the untrusted ${{ inputs.version }} and writes it with `echo "version=$VERSION" >> $GITHUB_OUTPUT`. There is no `printf '%s' ... | tr -d '\n\r'` step and no format check on this path (the semver check only runs when check-latest is true). A value containing a newline can therefore inject extra outputs.

Locations:

- `action.yml:82`

### github-env-injection (severity: high)

The 'Setup PATH' step writes the inherited process env var $HOME without sanitizing it: `echo "$HOME/.local/bin" >> $GITHUB_PATH` and `echo "path=$HOME/.local/bin" >> $GITHUB_OUTPUT`. A composite action inherits env from the calling workflow, so HOME is under the workflow's control. Strip newlines first with `printf '%s' "$HOME" | tr -d '\n\r'`.

Locations:

- `action.yml:138`
- `action.yml:139`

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
index 04472bd..1f0f387 100644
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

action.yml: moved runner.os, inputs.version, inputs.check-latest, steps.resolve-version.outputs.version and runner.arch into step env: blocks and referenced them as quoted shell variables; sanitized VERSION with printf|tr -d '\n\r' before writing to GITHUB_OUTPUT; sanitized HOME before writing to GITHUB_PATH/GITHUB_OUTPUT; quoted $GITHUB_OUTPUT/$GITHUB_PATH. This re-applies the previous harden's changes. actions/cache was already pinned to a SHA.

