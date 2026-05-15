# Other — scripts

# Module: `scripts/launch_sim.sh`

## Overview
The `launch_sim.sh` script is a utility designed to automate the build, installation, and execution lifecycle of the `IceCubesApp` on an iOS Simulator. It abstracts the complexity of `xcodebuild` and `simctl` commands, ensuring a consistent development environment for local testing.

## Workflow
The script follows a linear execution path to prepare the simulator and deploy the application:

1.  **Simulator Discovery**: Checks for an existing booted simulator. If none are found, it locates the "iPhone Air" simulator, boots it, and waits for it to be ready.
2.  **Build**: Compiles the `IceCubesApp` project using `xcodebuild`. It optionally pipes output through `xcpretty` if installed.
3.  **Artifact Location**: Dynamically locates the generated `.app` bundle within the `build/sim` directory.
4.  **Deployment**: Installs the built bundle onto the booted simulator using `simctl`.
5.  **Execution**: Launches the application using its `PRODUCT_BUNDLE_IDENTIFIER`.

```mermaid
graph TD
    A[Start] --> B{Simulator Booted?}
    B -- No --> C[Boot iPhone Air]
    B -- Yes --> D[Build Project]
    C --> D
    D --> E[Locate .app]
    E --> F[Install to Simulator]
    F --> G[Launch App]
    G --> H[End]
```

## Key Components

### Configuration Variables
*   **`PROJECT`**: Set to `IceCubesApp.xcodeproj`.
*   **`SCHEME`**: Set to `IceCubesApp`.
*   **`SIMULATOR_NAME`**: Defaults to `iPhone Air`.
*   **`DERIVED_DATA`**: Configured to `build/sim` to isolate build artifacts from the system default.

### Logic Highlights
*   **Dynamic Bundle ID Resolution**: Instead of hardcoding the bundle identifier, the script queries `xcodebuild -showBuildSettings`. This ensures the script remains functional even if the project's bundle ID prefix changes.
*   **Graceful `xcpretty` Handling**: The script checks for the existence of `xcpretty` in the user's `$PATH`. If missing, it falls back to standard `xcodebuild` output, preventing build failures due to missing dependencies.
*   **Error Handling**: Uses `set -euo pipefail` to ensure the script exits immediately if any command fails or if an undefined variable is referenced.

## Usage Requirements
*   **Environment**: Must be run in an environment with Xcode Command Line Tools installed.
*   **Simulator**: The script specifically targets a simulator named "iPhone Air". Ensure this simulator exists in your Xcode installation.
*   **Permissions**: The script requires standard user permissions to execute `xcrun` and `xcodebuild` commands.

## Troubleshooting
*   **"Could not find simulator named..."**: Verify that the `SIMULATOR_NAME` variable matches a device available in `xcrun simctl list devices`.
*   **"Could not find built .app"**: This usually indicates a build failure. Check the `xcodebuild` output logs for compilation errors.
*   **"Could not determine PRODUCT_BUNDLE_IDENTIFIER"**: Ensure the `IceCubesApp.xcodeproj` is correctly configured and that the `SCHEME` is valid.