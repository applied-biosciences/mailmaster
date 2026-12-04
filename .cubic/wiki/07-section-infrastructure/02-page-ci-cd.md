---
title: "Cross-Platform CI/CD Pipeline"
wiki_page_id: "page-ci-cd"
---

<details>
<summary>Relevant source files</summary>

The following files were used as context for generating this wiki page:

- [README.md](README.md)
- [CHANGELOG.md](CHANGELOG.md)
- [scripts/write_build_info.py](scripts/write_build_info.py)
- [mailmaster/version.py](mailmaster/version.py)
- [mailmaster.spec](mailmaster.spec)
- [.github/workflows/build.yml](.github/workflows/build.yml)
</details>

# Cross-Platform CI/CD Pipeline

The Cross-Platform CI/CD Pipeline automates the testing, building, and distribution of the MailMaster desktop application for macOS and Windows. It utilizes GitHub Actions to ensure code quality through automated tests and packages the application into platform-specific installers, including DMGs for both Apple Silicon and Intel Macs, and ZIP archives for Windows.

The pipeline triggers on manual workflow dispatches, pushes to the main branch, or specifically tagged releases. It manages complex build requirements such as Microsoft App ID injection for Outlook authentication and performs startup checks on generated binaries to verify build integrity before publishing.

Sources: [README.md:144-156](README.md#L144-L156), [CHANGELOG.md:46-52](CHANGELOG.md#L46-L52)

## Workflow Architecture and Triggers

The CI/CD process is defined in `.github/workflows/build.yml`. It supports three primary interaction modes:
*  **Manual Runs:** Users trigger builds via **Actions → Test & build → Run workflow**.
*  **Automatic Testing:** Pushing code to the `main` branch triggers automated tests.
*  **Releases:** Pushing a version tag (e.g., `v1.2.0`) or ticking the **Publish release** checkbox during a manual run initiates the full build and distribution cycle.

Sources: [README.md:144-156](README.md#L144-L156), [CHANGELOG.md:46-52](CHANGELOG.md#L46-L52)

### Build and Release Flow

The following diagram illustrates the progression from code commit to final release.

```mermaid
flowchart TD
    Start[Commit to main / Tag] --> Tests[Run Pytest Suite]
    Tests --> BuildMatrix{Build Matrix}
    BuildMatrix --> MacARM[macOS Apple Silicon]
    BuildMatrix --> MacIntel[macOS Intel]
    BuildMatrix --> Win[Windows 10/11]
    
    MacARM --> CheckARM[Startup Check]
    MacIntel --> CheckIntel[Startup Check]
    Win --> CheckWin[Startup Check]
    
    CheckARM & CheckIntel & CheckWin --> ReleaseCond{Publish?}
    ReleaseCond -- Yes --> GithubRelease[GitHub Releases]
    ReleaseCond -- No --> Artifacts[Workflow Artifacts]
```

The pipeline uses a build matrix to handle different operating systems and architectures simultaneously. Each build must pass a startup check to ensure the packaged application opens correctly.
Sources: [README.md:144-156](README.md#L144-L156), [CHANGELOG.md:50](CHANGELOG.md#L50)

## Release Preparation and Metadata

Before triggering the pipeline, maintainers must update project metadata to ensure version consistency. This involves two primary files:
1.  `mailmaster/version.py`: Update the `VERSION` string.
2.  `CHANGELOG.md`: Add a new section detailing the changes following Semantic Versioning.

Sources: [README.md:144-146](README.md#L144-L146), [CHANGELOG.md:5-7](CHANGELOG.md#L5-L7)

### Microsoft App Registration Management

A critical step in the build process is injecting the Microsoft Application (Client) ID required for Outlook sign-ins. The pipeline uses `scripts/write_build_info.py` to populate `mailmaster/build_info.py`.

| Component | Description | Source |
| :--- | :--- | :--- |
| `MS_CLIENT_ID` | A GitHub Repository Variable used to set the ID without changing code. | [README.md:142](README.md#L142) |
| `write_build_info.py` | Script that writes the ID into the build source. | [scripts/write_build_info.py:1-20](scripts/write_build_info.py#L1-L20) |
| `build_info.py` | Generated file containing the `CLIENT_ID` constant. | [scripts/write_build_info.py:17-18](scripts/write_build_info.py#L17-L18) |

Sources: [README.md:135-142](README.md#L135-L142), [scripts/write_build_info.py:1-20](scripts/write_build_info.py#L1-L20)

## Packaging and Distribution

MailMaster uses **PyInstaller** with the `mailmaster.spec` recipe to package the Python source into standalone executables. This removes the need for users to have Python installed on their systems.

### Platform Specific Artifacts

The pipeline generates the following release assets:

| Target Platform | Asset Name Pattern | Description |
| :--- | :--- | :--- |
| Mac (Apple Silicon) | `MailMaster-…-mac-apple-silicon.dmg` | Native DMG for M1, M2, M3, M4 chips. |
| Mac (Intel) | `MailMaster-…-mac-intel.dmg` | Native DMG for older Intel-based Macs. |
| Windows | `MailMaster-…-windows.zip` | ZIP archive containing `MailMaster.exe`. |

Sources: [README.md:20-25](README.md#L20-L25), [CHANGELOG.md:46-47](CHANGELOG.md#L46-L47)

### Sequence of Build Injection

The following sequence diagram shows how the Microsoft Client ID is injected during the automated build.

```mermaid
sequenceDiagram
    participant GA as GitHub Actions
    participant SCR as scripts/write_build_info.py
    participant BI as mailmaster/build_info.py
    participant PI as PyInstaller (mailmaster.spec)
    
    GA->>SCR: Run with MS_CLIENT_ID variable
    SCR->>BI: Overwrite CLIENT_ID value
    Note over BI: ID is now hardcoded for this build
    GA->>PI: Execute build recipe
    PI->>GA: Standalone Binary
```

The Microsoft Client ID is not considered a secret and is embedded directly into the binary during the build process to enable public client authentication flows.
Sources: [scripts/write_build_info.py:7-20](scripts/write_build_info.py#L7-L20), [README.md:142](README.md#L142)

## Testing and Validation

The CI pipeline enforces quality through two stages of validation:
1.  **Unit/Integration Tests:** Runs `pytest -q` using `requirements.txt` and `requirements-dev.txt`. These tests cover sorting rules, unsubscribe logic, and IMAP handling.
2.  **Binary Startup Check:** After packaging, the workflow attempts to execute the binary to confirm it reaches a functional state. If any build fails this check, the pipeline halts and nothing is published to the Releases page.

Sources: [README.md:151-152](README.md#L151-L152), [README.md:162-165](README.md#L162-L165), [CHANGELOG.md:50-51](CHANGELOG.md#L50-L51)

## Conclusion

The MailMaster CI/CD pipeline provides a robust mechanism for delivering a desktop experience from a Python-based web application. By automating cross-platform builds and enforcing strict startup validations, the project ensures that users receive functional, pre-configured binaries for their specific hardware architectures.
