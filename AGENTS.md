# OpenRemote Custom Project

This is an OpenRemote custom project that extends the platform for a particular deployment.
It can add asset types, agents and protocols, services, setup tasks, UI apps, and deployment configuration through OpenRemote's extension points.
Start with the project's [README.md](README.md) to understand what the project does, its domain terminology, architecture, dependencies, local setup, and deployment environments.
Follow any more specific `AGENTS.md` files in the directories you change.

## Related repositories

- **Core** contains the OpenRemote platform, including the Manager, APIs, asset model, protocol framework, and shared UI.
  Custom projects typically build against versioned Core Java and UI dependencies and deploy with a compatible Manager image. [OpenRemote Core](https://github.com/openremote/core/)
- **Extensions** contains official optional modules, such as domain-specific asset types and protocol agents.
  Verify extension APIs, configuration, and lifecycle behavior against the source for the version in use. [OpenRemote Extensions](https://github.com/openremote/extensions/)
- **Documentation** contains the source for the versioned OpenRemote documentation site. [Documentation repository](https://github.com/openremote/documentation/) · [OpenRemote documentation](https://docs.openremote.io/)
- **Custom Project** is the upstream template and a reference for shared build, deployment, and CI conventions. [OpenRemote Custom Project template](https://github.com/openremote/custom-project/)

Keep deployment-specific behavior in this project and use the extension points available in its supported OpenRemote version.
If a change belongs in the platform, a reusable extension, the shared template, or public documentation, identify the appropriate upstream repository and coordinate it within the task's scope.
Keep private project details and credentials out of public issues, pull requests, and examples.

## Working in this repository

Read Core's `AGENTS.md` at the release tag or commit that matches the OpenRemote version relevant to your change.
Use the target version's instructions for code you are adapting during an upgrade.
Follow the applicable shared conventions for testing, model serialization, REST resources, and UI code.
Check API and runtime behavior against the Core source and documentation for that version.
If that Core revision has no `AGENTS.md`, follow this project's instructions.

- Use the project's README, build configuration, and CI workflows to find the affected modules, configured toolchain versions, and relevant build and test commands.
- Reuse existing project code and supported Core APIs and services. Keep new code focused on behavior the deployment needs.
  When a library is needed, prefer one already used by the project or the matching Core release. Align versions for dependencies shared with Core.
- Preserve the relevant `META-INF/services/` registrations when adding, moving, or renaming service providers such as `AssetModelProvider`, `ContainerService`, and `SetupTasks`.
- When changing setup or provisioning, check when it runs in the project's OpenRemote version. If the change must reach existing installations, verify the update path on a populated test installation.
- When adding or upgrading Flyway migrations, check for version collisions across the project, Core, and the extensions packaged with the deployment. Use a new migration for follow-up changes if the earlier migration may already have run.
- For generated TypeScript models or REST clients, update the source and run the project's generator.
- Check the project's packaging configuration and deployment workflows to see what ships. Read the relevant deployment documentation before editing packaged configuration.
- Run the relevant build and test checks. Start any required services using the project's documented test setup and use a disposable database for integration tests that need one. Report checks you could not run.

## Syncing the template and upgrading OpenRemote

1. Check the project's dependency declarations and deployment configuration for the OpenRemote versions it builds against and runs. Identify the target version if upgrading.
   Resolve the runtime image tags using the deployment profiles, environment overrides, and CI settings for the environment being upgraded.
2. For an upgrade, read the Core release notes and migration guidance for the releases between the current and target versions.
   Extensions has its own releases. If the project uses extensions, check which extension releases are compatible with the target Core version and review their release notes.
   [Core releases](https://github.com/openremote/core/releases) · [Extensions releases](https://github.com/openremote/extensions/releases) · [Release Management guide](https://docs.openremote.io/docs/user-guide/deploying/release-management/)
3. Review upstream Custom Project commits since the last template revision adopted by this project, or since the last sync. If the baseline is unknown, inspect the history of the relevant template files and compare them with this checkout. For an OpenRemote upgrade, look for template changes for the target release as well as compatible follow-up fixes. [Template commit history](https://github.com/openremote/custom-project/commits/main/)
4. Apply the relevant changes selectively and preserve project-specific code, configuration, and deployment behavior.
   When upgrading, keep the structure, ordering, and formatting of shared files you change close to the selected template revision so future diffs make project-specific changes easy to see.
   When syncing this file, carry forward project-specific instructions.
   When bringing in template changes, record the upstream template commit SHA in the sync or upgrade pull request.
   This gives the next sync an exact starting point for comparing upstream changes, even when the repositories have separate Git histories.
5. For upgrades, check the Java and UI dependency pins, lockfiles, Manager image references, and reusable CI workflow revisions that the project uses. Update the project's toolchain if the target release requires it. Use the project's tooling to update lockfiles.
   If the project deploys with a root `docker-compose.yml`, review it and any Compose files it references and update them as required by the target release.
   If the project uses `.ci_cd/env` for deployment, review the files for each affected environment and update variables as required by the target release.
   If the project has a `balena/` directory, check `balena/Dockerfile` for the Manager base image and align its tag with the target OpenRemote version.
   Review `balena/docker-compose.yml` and the project's Balena deployment documentation for other image references and fleet or device variables that need updating.
   After upgrading JavaScript dependencies in a project that uses Yarn and supports `yarn dedupe`, run it and review the resulting `yarn.lock` changes.
6. For runtime upgrades, build the deployment artifacts and verify startup and any applicable migrations with representative existing data in a test environment.
