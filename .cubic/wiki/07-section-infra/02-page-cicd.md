---
title: "GitHub Actions CI/CD"
wiki_page_id: "page-cicd"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [.github/workflows/build.yml](.github/workflows/build.yml)
- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [scripts/write_build_info.py](scripts/write_build_info.py)
- [mailmaster/app.py](mailmaster/app.py)
- [tests/test_app_demo.py](tests/test_app_demo.py)
</details>

# GitHub Actions CI/CD

MailMaster uses GitHub Actions to automate software testing, cross-platform builds, and release publishing. The CI/CD pipeline ensures that code changes meet quality standards through automated testing before generating executable applications for Windows and macOS (both Intel and Apple Silicon architectures).

This system handles the integration of the Microsoft Application Client ID, performs environment-specific builds using PyInstaller, and automates the creation of GitHub Releases. The workflow is triggered by manual dispatches, specific tags, or pushes to the main branch.

Sources: [README.md:144-156](README.md#L144-L156), [.github/workflows/build.yml:1-15](.github/workflows/build.yml#L1-L15)

## Workflow Triggers and Configuration

The primary workflow, named "Test & build", manages the lifecycle of a code change from commit to release. It supports three distinct trigger mechanisms:

*  **Manual Dispatch:** Users can manually trigger the workflow via the GitHub Actions UI, optionally selecting a "Publish release" checkbox.
*  **Tag Push:** Pushing a version tag (e.g., `v*.*.*`) automatically initiates the build and release process.
*  **Pull Requests:** The workflow runs on pull requests targeting the `main` branch to validate changes.

Sources: [.github/workflows/build.yml:3-15](.github/workflows/build.yml#L3-L15), [README.md:148-154](README.md#L148-L154)

### Environment Variables and Secrets
The CI/CD pipeline utilizes specific variables to configure the build environment, particularly for Microsoft authentication.

| Variable | Source | Description |
| :--- | :--- | :--- |
| `MS_CLIENT_ID` | Repository Variable | The Microsoft Application (client) ID for Outlook sign-in. |
| `GITHUB_TOKEN` | System Secret | Used for authentication when creating and uploading releases. |

Sources: [README.md:139-142](README.md#L139-L142), [.github/workflows/build.yml:68, 73, 114](.github/workflows/build.yml#L68)

## Automated Testing

Before initiating builds, the workflow executes a comprehensive test suite. This phase runs on a Linux environment (`ubuntu-latest`) to minimize resource costs while ensuring core logic integrity.

The testing phase performs the following actions:
1.  **Environment Setup:** Installs Python 3.11 and required dependencies from `requirements.txt` and `requirements-dev.txt`.
2.  **Static Analysis:** Executes `ruff` for code linting and formatting checks.
3.  **Unit and Integration Testing:** Runs `pytest` to validate sorting rules, IMAP handling, and API endpoints using demo data.

Sources: [.github/workflows/build.yml:17-43](.github/workflows/build.yml#L17-L43), [tests/test_app_demo.py:1-60](tests/test_app_demo.py#L1-L60)

```mermaid
flowchart TD
    Start[Push/Manual Trigger] --> Env[Setup Python 3.11]
    Env --> Deps[Install Dependencies]
    Deps --> Lint[Ruff Linting]
    Lint --> Test[Pytest Execution]
    Test --> Result{Tests Pass?}
    Result -- No --> Fail[Workflow Failed]
    Result -- Yes --> Build[Proceed to Build Jobs]
```

The diagram illustrates the sequential validation steps performed in the `test` job of the workflow.
Sources: [.github/workflows/build.yml:17-43](.github/workflows/build.yml#L17-L43)

## Build Process and Artifact Generation

MailMaster uses a matrix strategy to build native applications for multiple platforms simultaneously. The build process incorporates the `MS_CLIENT_ID` into the source code before packaging.

### Build Information Injection
The script `scripts/write_build_info.py` updates `mailmaster/build_info.py` with the Microsoft Application Client ID. If the `MS_CLIENT_ID` variable is provided in the repository settings, the script overwrites the default ID to enable Outlook account integration in the generated build.

Sources: [scripts/write_build_info.py:1-22](scripts/write_build_info.py#L1-L22), [README.md:139-142](README.md#L139-L142)

### Cross-Platform Packaging
The workflow utilizes `PyInstaller` with the `mailmaster.spec` file to create standalone executables. 

*  **Windows:** Built on `windows-latest`, producing `MailMaster-windows.zip`.
*  **macOS:** Built on `macos-latest`. A single job produces two artifacts: one for Intel chips and one for Apple Silicon (M1/M2/M3).

Sources: [.github/workflows/build.yml:45-103](.github/workflows/build.yml#L45-L103), [README.md:168](README.md#L168)

```mermaid
flowchart TD
    subgraph Build_Phase [Build Jobs]
        direction TB
        W_Job[Windows Build]
        M_Job[macOS Build]
    end

    W_Job --> W_ZIP[MailMaster-windows.zip]
    M_Job --> M_INTEL[MailMaster-mac-intel.dmg]
    M_Job --> M_SILICON[MailMaster-mac-apple-silicon.dmg]

    W_ZIP --> Release[GitHub Release]
    M_INTEL --> Release
    M_SILICON --> Release
```

This flowchart shows the parallel build jobs for Windows and macOS and the resulting artifacts.
Sources: [.github/workflows/build.yml:45-103](.github/workflows/build.yml#L45-L103), [README.md:27-31](README.md#L27-L31)

## Release Management

The final stage of the CI/CD pipeline is the "Release" job. This job only executes if the preceding test and build jobs complete successfully.

1.  **Artifact Collection:** Downloads the zipped executables and disk images from the previous jobs.
2.  **Release Creation:** If a tag was pushed or the "Publish release" input was selected, it creates a new GitHub Release.
3.  **Asset Upload:** Attaches the platform-specific binaries to the release.
4.  **Changelog:** The release is associated with the version defined in `mailmaster/version.py` and the updates listed in `CHANGELOG.md`.

Sources: [.github/workflows/build.yml:105-135](.github/workflows/build.yml#L105-L135), [README.md:144-154](README.md#L144-L154), [CHANGELOG.md:1-60](CHANGELOG.md#L1-L60)

## Summary

The GitHub Actions CI/CD implementation in MailMaster provides a robust framework for maintaining software quality and automating distribution. By leveraging matrix builds and conditional release logic, the project ensures that validated, platform-native binaries are consistently available to users via GitHub Releases, while securely managing sensitive configuration like Microsoft Client IDs.

Sources: [README.md:144-156](README.md#L144-L156), [.github/workflows/build.yml:1-135](.github/workflows/build.yml#L1-L135)
