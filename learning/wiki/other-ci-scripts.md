# Other — ci_scripts

# CI Scripts Module

The `ci_scripts` module contains shell scripts designed to automate environment configuration and binary distribution within the Xcode Cloud CI/CD pipeline.

## Overview

This module consists of two primary lifecycle hooks:
*   **`ci_pre_xcodebuild.sh`**: Prepares the build environment by injecting sensitive API keys into the project's configuration files.
*   **`ci_post_xcodebuild.sh`**: Handles the packaging and automated upload of build artifacts to Emerge Tools for performance analysis.

---

## Pre-Build Configuration (`ci_pre_xcodebuild.sh`)

This script runs before the Xcode build process begins. Its primary responsibility is to populate the `Secret.plist` file with environment-specific secrets that are not stored in version control.

### Workflow
1.  Navigates to the `IceCubesApp/` directory.
2.  Uses `plutil` to replace placeholder values in `Secret.plist` with values provided by the CI environment variables:
    *   `OPENAI_SECRET`
    *   `DEEPL_SECRET`
3.  Prints the updated `Secret.plist` to the build logs for verification.

---

## Post-Build Distribution (`ci_post_xcodebuild.sh`)

This script executes after a successful build. It is conditionally triggered only when the `CI_WORKFLOW` is set to `EmergeTools Upload`.

### Workflow
1.  **Validation**: Ensures required environment variables (`CI_ARCHIVE_PATH`, `CI_BRANCH`, `CI_COMMIT`, `EMERGE_API_KEY`) are present.
2.  **Packaging**: Compresses the build archive located at `CI_ARCHIVE_PATH` into a `.zip` file using `zip -r --symlinks`.
3.  **Metadata Preparation**: Constructs a JSON payload containing repository metadata. If the build is triggered by a Pull Request, it appends `prNumber` and `baseSha` to the payload.
4.  **Upload**:
    *   Sends a POST request to the Emerge Tools API to initiate the upload.
    *   Parses the returned `uploadURL` using `jq`.
    *   Performs a `PUT` request to stream the `.zip` file to the provided URL.

### Execution Flow

```mermaid
graph TD
    A[Start ci_post_xcodebuild] --> B{Is Emerge Workflow?}
    B -- No --> C[Exit]
    B -- Yes --> D[Zip Archive]
    D --> E[Construct JSON Metadata]
    E --> F[Request Upload URL]
    F --> G[Upload .zip to URL]
```

---

## Developer Notes

### Adding New Secrets
If new API keys are required for the application, update `ci_pre_xcodebuild.sh` to include the new key using the `plutil -replace` pattern:
```bash
plutil -replace NEW_KEY_NAME -string $NEW_ENV_VAR Secret.plist
```

### Troubleshooting Emerge Uploads
*   **Missing `jq`**: The script installs `jq` via `brew` at runtime. If the CI runner environment changes, ensure `jq` remains available.
*   **Environment Variables**: Ensure all variables listed in the `required_env_vars` array are configured in the Xcode Cloud workflow settings.
*   **Payload Errors**: If the upload fails, check the `json_fields` construction in `ci_post_xcodebuild.sh`. The script uses a heredoc format; ensure no trailing spaces or invalid characters are introduced into the JSON string.