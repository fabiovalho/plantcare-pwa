# Rootless Docker Development Environment Experiment

## 1. Context

The experiment began with an investigation into running Codex CLI inside a rootless Docker container. The motivation was to add a separate execution boundary for agent-run commands and to make the development toolchain reproducible across machines.

The goal was to keep the repository bind-mounted into a container while persisting Codex and GitHub CLI configuration in named volumes. The investigation also tested whether Codex's Linux workspace sandbox could run inside that container.

## 2. Initial Environment

The environment inspected for the experiment was:

- Ubuntu 26.04.1 LTS on the host.
- Docker Engine 29.10.2.
- Docker Engine running in rootless mode. `docker info` reported `name=rootless`.
- Rootless UID/GID prerequisites present: `newuidmap` and `newgidmap` were installed, and `/etc/subuid` and `/etc/subgid` each assigned `fabio` the range `100000:65536`.
- The rootless daemon ran as the active systemd user service at `/home/fabio/.config/systemd/user/docker.service`.

Docker documents these subordinate UID/GID ranges and mapping tools as rootless-mode prerequisites. See [Docker rootless mode](https://docs.docker.com/engine/security/rootless/) and its [rootless tips](https://docs.docker.com/engine/security/rootless/tips/).

## 3. Implemented Environment

The experimental setup was added under `.devcontainer/`:

- `Dockerfile` pinned the Node.js base image by digest, installed Node.js 24, npm, Git, and GitHub CLI 2.103.3, then installed Codex CLI 0.179.0. The GitHub CLI archive was checked against its published SHA-256 file.
- `compose.yaml` defined the `plantcare` service, repository bind mount, persistent Codex and GitHub CLI configuration volumes, and an interactive shell.
- `entrypoint.sh` checked for the expected rootless UID/GID namespace mappings and tested repository write access by creating and removing a temporary file.
- `start.sh` checked that the selected Docker daemon reported rootless mode before starting the Compose service.

The repository was mounted read/write from the checkout into `/workspace/plantcare-pwa`. Container UID/GID 0 mapped to host UID/GID 1000; subordinate IDs began at 100000. Separate named volumes stored `/root/.codex` and `/root/.config/gh`. No Docker socket or host credential directory was mounted into the container.

## 4. Validation Results

The following environment checks succeeded:

- The Docker image built successfully and the Compose container started.
- The container reported Node.js 24.12.0, npm 11.6.2, Git 2.39.5, GitHub CLI 2.103.3, and Codex CLI 0.179.0. Codex version and help commands ran successfully.
- A file created in the mounted repository from the container was owned by host UID/GID 1000, and the host could remove it.
- A temporary marker written into the Codex configuration volume remained after the container was restarted. The marker was removed after that check.
- The rootless daemon built and ran the container. `docker info` reported rootless mode, and the container's UID/GID maps showed container ID 0 mapping to host ID 1000.

These were environment-level checks. No PlantCare application test suite was run as part of this experiment.

## 5. Codex Sandbox Investigation

### Confirmed findings

- Inside the rootless container, Codex's Bubblewrap-backed sandbox failed with `No permissions to create a new namespace`. A direct namespace probe inside the container also failed with `Operation not permitted`.
- The host kernel had unprivileged user namespaces enabled and a nonzero namespace limit. The host also had `kernel.apparmor_restrict_unprivileged_userns=1`.
- A host-side `unshare` probe created a user namespace but failed when writing its UID map. The kernel audit log recorded a transition to AppArmor's `unprivileged_userns` profile and a denial of `CAP_SYS_ADMIN`.
- Host `/usr/bin/bwrap` 0.11.1 successfully created user, mount, and PID namespaces. A host AppArmor profile file for `/usr/bin/bwrap` was present, but loaded-profile status was not verified.
- Subsequent host-side validation confirmed Codex CLI 0.179.0 could run with `workspace-write` using system Bubblewrap 0.11.1.
- The container used Docker's built-in seccomp profile. The container's seccomp status was active, and its effective capability set did not include `CAP_SYS_ADMIN`.

### Hypotheses and limits

The host AppArmor restriction is a confirmed constraint on generic unprivileged user-namespace operations: the host-side audit record showed the `unprivileged_userns` profile denying `CAP_SYS_ADMIN`. The host also had an AppArmor profile file for `/usr/bin/bwrap`, and system Bubblewrap succeeded. However, the loaded-profile status could not be verified, so it is not established that this specific profile was active during the successful run.

The container had no system `bwrap` executable on `PATH`; Codex's documented Linux fallback is its bundled Bubblewrap helper, rather than the host's `/usr/bin/bwrap` path-specific policy. That difference is a plausible contributor to the host/container results, not a confirmed cause. The experiment did not trace the exact failing Codex syscall or confirm which AppArmor profile applied to the bundled helper inside the container.

Docker's built-in seccomp profile is a possible additional restriction: it limits namespace-related syscalls, and the container lacks `CAP_SYS_ADMIN`. The observed evidence did not establish whether seccomp or AppArmor caused the first denial in Codex's in-container sandbox setup. No host or Docker security settings were changed to test a workaround. Codex documents Bubblewrap as its Linux filesystem sandbox; see the [Codex Linux sandbox design](https://github.com/openai/codex/blob/main/codex-rs/linux-sandbox/README.md). Docker describes its [default seccomp profile](https://docs.docker.com/engine/security/seccomp/).

## 6. Architectural Assessment

Containerization provided a pinned tool image, a repeatable toolchain, and persistent per-tool configuration. Rootless Docker constrained the daemon and container relative to host-root privileges, and the UID mapping gave expected host ownership for files created in the repository. This was not a working Codex `workspace-write` sandbox inside the container: Codex could not initialize its nested sandbox. The container's root process mapped to the host user, and the repository bind mount and configuration volumes remained accessible and writable from inside the container. These controls should not be read as isolating those mounted files from container processes.

The setup also introduced another image, Compose service, startup wrapper, entrypoint checks, and persistent volumes. The experimental image was approximately 1.49 GB. Running Docker operations from host Codex would require careful handling of access to the rootless Docker daemon; no Docker socket was exposed to the container.

PlantCare's checked-out frontend is a small static application made from HTML, CSS, and vanilla JavaScript. The repository has no framework, package manifest, automated test infrastructure, or service worker. In the inspected source, the browser frontend sends requests to a Google Apps Script web app, and the separately inspected Apps Script source uses Google Sheets. The correspondence of those inspected sources to the deployed revisions was not verified. These current characteristics and evidence limits are summarized in the [PlantCare current-state architecture assessment](../architecture/current-state-assessment.md).

At this stage, no demonstrated dependency conflict, multi-service local runtime, or application test workflow requires a separate execution environment. The container attempt also failed to run Codex with its native sandbox because nested namespace creation was restricted. Host-side validation showed Codex CLI 0.179.0 working with `workspace-write` and system Bubblewrap 0.11.1. Since the host approach meets the current sandbox need and PlantCare has no demonstrated requirement for the container toolchain, the host-based workflow was selected as the simpler option.

## 7. Decision

The decision follows from three findings: nested sandbox creation failed inside the container; Codex's native `workspace-write` sandbox succeeded on the host; and the current PlantCare source shows no dependency or test workflow that requires a container. The host-based approach therefore meets the present need without adding an execution environment whose intended Codex sandbox does not work here.

For the current PlantCare development workflow:

1. Codex CLI runs directly on the Ubuntu host.
2. Codex uses its native `workspace-write` sandbox with system Bubblewrap.
3. Rootless Docker remains installed and available, but using the development container is not mandatory.
4. Containerization may be reconsidered when a concrete development or CI requirement justifies the added infrastructure.

The approved boundaries for agent operations across the repository, GitHub, CI/CD, and production are defined in the [agent permission model](agent-permission-model.md). This experiment describes technical environment findings; it does not grant or change those permissions.

This is an adoption decision, not a cleanup action. It does not uninstall Docker, remove the experimental `.devcontainer/` files, or delete images, containers, networks, or volumes.

## 8. Lessons Learned

- Evaluate whether a separate execution environment is needed before implementing one.
- Prefer the simplest setup that meets demonstrated requirements.
- Distinguish technical feasibility from architectural value: a container can build and run successfully while still adding more complexity than the project currently needs.
- Introduce infrastructure progressively, guided by concrete dependency, testing, CI, or isolation needs.

## 9. Future Reconsideration Criteria

Reconsider containerization if one or more of these needs arise:

- Development dependencies become complex or conflict with host tools.
- CI requires a reproducible environment aligned with local development.
- Integration tests need multiple local services.
- Browser-based end-to-end testing needs isolated dependencies or service versions.
- Stronger execution isolation requirements emerge that the host workflow does not satisfy.
