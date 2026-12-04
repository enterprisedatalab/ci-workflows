# Shared CI workflows

Reusable GitHub Actions workflows that build every mirror in the Enterprisedatalab organisation.
They live in one public repository because a public repository can only call reusable workflows
that are public. Each mirror calls them from `.github/workflows/ci.yml` and `release.yml`, pinned
by the commit SHA of this repository.

- `.github/workflows/maven.yml`: Maven projects.
- `.github/workflows/gradle.yml`: Gradle projects. Same jobs, Gradle specifics in two steps.
- `NATIVE.md`: what a project with JNI or other native code adds.

## What one run does
1. `layer-check`: the upstream tag still points at the pinned commit, the release branch changes
   nothing upstream outside `patches/` and our own files, every patch has its DEP-3 header. Every
   VEX statement in `vex/` carries its evidence: `not_affected` needs a standard justification and
   an `impact_statement`, `affected` needs an `action_statement`, else the run fails. Every line of
   `seed-keys-map.list` has a `# source:` comment above it: `google`, `unbuilt` with its bug issue
   link, or `bootstrap-once`, which only a tool's own mirror may use (`edlBuildTool=true` in
   `.buildspec`). Every pattern in `tests-skip.txt` has a `# reason: <why> issue: <link>` comment
   above it.
2. `build`: Maven asks the organisation's artefact repository first, for libraries and plugins
   (a generated `settings.xml` with its three areas, `/maven2/`, `/google/maven2/` and
   `/unbuilt/maven2/`). Maven Central stays reachable so a first run can name everything a build
   needs, and every file from it is refused by the checks below. Every dependency and plugin must be signed by the organisation key or be an exception
   listed in the mirror's `seed-keys-map.list` (pgpverify for Maven, Gradle dependency
   verification, with checksum only Gradle entries allowed only for listed exceptions). No Maven
   Central binary is ever a seed: a refused artefact is built first, or is Google's build, a
   `bootstrap-once` copy on a tool's own mirror, or an unbuilt file with its bug issue. For Maven
   every resolved artefact must also match the mirror's committed `trusted-checksums/` files, one
   per repository id (`checksums-edl.sha256`, `checksums-edl-google.sha256`,
   `checksums-edl-unbuilt.sha256`, `checksums-central.sha256`). A
   mirror's first run records them through the whole build and the tests, uploads them and fails,
   and prints the refused lines, both for review. Start that run by hand, because Actions are off
   while a mirror is pushed: `gh workflow run ci.yml --repo <organisation>/<mirror> --ref
   release/<version>`. When the dependencies change (a version of ours replaces an upstream one),
   delete `trusted-checksums/` by pull request and the next run records again. Vendored git
   submodules come from our own mirrors. Dynamic versions fail. Then two builds on two fresh
   runners from the same inputs. Copy a also runs the full upstream test suite (`mvn verify` or
   Gradle `check`, skips only from `tests-skip.txt`) and writes a CycloneDX 1.6 SBOM with a
   pedigree entry for each patch and every listed exception under `metadata.tools` with its
   source, then an SPDX 2.3 SBOM converted from it by the pinned cyclonedx-cli 0.33.1 (decision
   O11: both formats for every artefact). The exception record (`seed-keys-map.list`, the checksum
   file) goes into `sbom/seeds/`.
3. `compare`: SHA-256 of every output of copy a against copy b. A difference fails the run unless
   the file is listed in the mirror's `reproducible-exceptions.txt`. The result is an in-toto
   statement (`reproducibility.json`).
4. `scan`: Grype on the SBOM (pinned binary) fails on high or critical findings that no VEX statement in `vex/`
   covers. OSV-Scanner runs as a second opinion and reports only. On a release, OWASP
   Dependency-Check 13.0.0 scans the jars being released and reports only (decision V9): it reads
   the organisation's nightly NVD snapshot, the newest release of the public `nvd-snapshots`
   repository for its version, downloaded from GitHub by tag, after checking its signed
   `snapshot.json`, the cosign bundle and the SHA-256, and never updates it, so no mirror holds an NVD key or talks to NIST. A
   snapshot older than 48 hours still scans and is marked stale. Its suppression file is
   generated from `vex/` on every run. Its JSON report is published with the release as
   `sbom-dependency-check.json`. The NVD key and the snapshot job live in `nvd-snapshots`.
5. `attest` (release only): SLSA provenance through GitHub artifact attestations, over every jar,
   POM, both SBOMs and the exception record, and an SBOM attestation per format over every jar
   and POM. Each is an in-toto statement signed through Sigstore, and the three bundles are
   released as `attestations-*.sigstore.json` and signed with our keys like every other file.
   Building inside a reusable workflow is GitHub's documented route to SLSA Build Level 3, on
   GitHub hosted runners or on ephemeral, isolated self hosted ones ("Runners" below).
6. `release` (release only): waits for the owner to approve the `release` environment, checks
   the bytes are the compared ones, converts each OpenVEX file in `vex/` to CSAF VEX and
   CycloneDX VEX and validates both (csaf_validator 3.7.1, cyclonedx-cli 0.33.1, an invalid output
   fails the release, the converter is not chosen yet so a release with a VEX file fails until it
   is), then for every file writes an OpenPGP `.asc` and a cosign bundle `.sigstore.json`,
   logged in the public Rekor transparency log. `KEYS.txt` names the keys. No checksum file is
   an asset (decision B18, owner decision 104): the job computes SHA-256, SHA-512, SHA-1 and MD5
   of every file and sends them at publish, and the repository answers `.sha256`, `.sha512`,
   `.sha1` and `.md5` from D1 (Maven Resolver asks for `.sha1` and `.md5` by default).
   Then it makes the four checksum files (`.md5`, `.sha1`, `.sha256`, `.sha512`) of every file,
   signatures included, and publishes to the organisation's artefact repository at
   `https://maven.enterprisedatalabs.org`, which keeps every released file in a private store under
   its real path: the list of paths and sizes to `/api/v1/publish` with the job's GitHub OIDC
   token; one-off upload links into the staging store (`/api/v1/upload-links`, at most 100 a call,
   15 minutes each); a PUT of each file; then `/api/v1/upload-complete`, which starts the
   repository's verifier. Maven layout files go under `/maven2/`; the SBOMs, VEX, attestations,
   `KEYS.txt` and the reproducibility statement into the release's own folder,
   `/releases/<mirror>/<version>/`. The job never holds a storage key and never prints a link. The
   verifier checks every checksum file and signature; the owner then promotes the release into the
   served store. A rerun of the tag replaces its own unfinished upload; once complete, the version is
   taken. Last, the GitHub release of the tag, with no file: GitHub's own source download is its
   content (immutable releases are on for the organisation, and the job refuses a mutable one).
   `publish-to: github-release` makes the GitHub release only, for a test without the repository.

Check a file: `gpg --verify F.asc F`, `cosign verify-blob --key cosign.pub --bundle F.sigstore.json F`
(cosign 3.1.5, flags from its help), and `gh attestation verify F --owner Enterprisedatalab`. Once
the first proof shows the signer identity GitHub writes, pin it with
`--signer-repo Enterprisedatalab/ci-workflows` (decision D22, owner decision 109).

## Large projects: part tags (decision B18, owner decision 104)

To point a mirror at the dev repository on `enterprisedatalabs.dev`, set its repository variable
`EDL_REPOSITORY` to `dev`.
One publish takes at most 5,000 files (an artefact, its `.asc`, its `.sigstore.json` and the four
checksum files of each count), enough for nearly every project. A larger one (netty, lucene, jetty) is split. Its release branch carries `release-parts.txt`, one line per
rule, `<n> <glob>`, n from 2, the glob matched against the Maven layout path
(`group/path/artifactId/version/file`, a `*` also matches `/`). A file no rule names is in part 1.
Every version directory (one groupId, artifactId and version) sits whole in one part, or the
release fails. The owner tags `edl/<version>` (part 1, with the SBOMs, VEX, attestations,
`KEYS.txt` and the reproducibility statement) and `edl/<version>/part-<n>` for each further part,
all at the same commit. Each tag runs the whole workflow and publishes its own part. The
release job checks that the tag's version equals `edlVersion` in `.buildspec` and that a part tag
sits on the commit of `edl/<version>`. The repository maps the parts to one release set (the
publish route records the tag without `/part-<n>`). The tag ruleset `refs/tags/edl/**` covers part
tags, and `mirror-create.sh` adds the `edl/*/part-*` deployment policy to the `release`
environment.

## Maven Central and the Gradle Plugin Portal (decision B15, owner decision 101)
Every download from the artefact repository needs a token. The build job trades its GitHub OIDC
token for a read only download token (`/api/v1/token`, 2 hours by default, up to 6 by the input
`download-token-hours`), masked and kept only in
the job's environment as `EDL_DOWNLOAD_TOKEN`: Maven reads it in `settings.xml` as
`${env.EDL_DOWNLOAD_TOKEN}`, Gradle in the init script, both sending it with the first request.
That is why the build job has `id-token: write`.
Every build resolves from our three areas first: `maven.yml` writes a `settings.xml` with
`/maven2/`, `/google/maven2/` and `/unbuilt/maven2/` for libraries and plugins, and `gradle.yml`
writes an init script that adds them to the settings plugin repositories, the settings
repositories (Gradle 6.8 and later), every project's build script repositories and every
project's repositories. Until the build tool layer is released, Maven Central and the Gradle
Plugin Portal stay reachable, so the first run of a mirror can name what it needs, and the
signature and checksum gates refuse anything from them that is not a listed exception. Then the
owner sets the organisation variable `EDL_MAVEN_CENTRAL` to `closed`: Maven gets a blocked mirror
(Maven 3.8.1 and later) for every repository but ours, and the Gradle init script removes every
other repository a build declares, the enterprise repository pattern of the Gradle user guide.
Unset means `open`. Any other value fails the job. Both were tried on 2026-11-29 without our
repository: Maven 3.9.11 marked Central blocked, and Gradle 8.3 with the init script kept only our
three areas in every list (the CycloneDX classpath left out, since that run was offline). A build
that sets `repositoriesMode` to fail on project repositories would fail with the init script
(UNVERIFIED, none seen yet).

## Secrets and signing
Only the `release` environment of each mirror holds signing material: `EDL_SIGNING_PGP_KEY` and
`EDL_SIGNING_COSIGN_KEY`, throwaway development keys for development and testing, without a
passphrase (a passphrase in the same environment adds no protection). A mirror's `release.yml`
passes them with `secrets: inherit`, because a called workflow sees an environment secret only
when the caller passes it. `ci.yml` passes none. The release job signs, the
artefact repository only verifies and never signs. At the HSM phase, which comes after the self
hosted runners and the hermetic builds (owner decision 105, nothing is signed with the real key
until the builds are sealed), the same job signs at release through a key that never leaves its hardware: a
cloud key service (AWS KMS or Google Cloud HSM) reached with a short lived permission from GitHub's
OIDC token, granted only to the release workflow of the right repository in the approved
`release` environment, or a physical or network HSM reachable only from the dedicated signing
runners. The job then runs on the signing runner group, apart from the build runners, so no
build code runs where the signing permission or the HSM is reachable. The release is published
already signed, then made immutable. cosign signs through the key services directly
(`awskms://`, `gcpkms://`). OpenPGP needs a bridge (the provider's PKCS#11 library with a GnuPG
smartcard adapter such as gnupg-pkcs11-scd, or an OpenPGP tool that calls the key service), with
an algorithm both the key service and Maven's signature check accept. Which key service, the
bridge and the algorithm are decided at the HSM phase. The release job has `id-token: write` to
ask for the OIDC token the repository checks (and, at the HSM phase, the key service). Test
releases still write permanent public Rekor entries signed by the development key. Build jobs
never see a secret. The public organisation variables
`EDL_SIGNING_FINGERPRINT` and `EDL_COSIGN_PUBLIC_KEY` name the keys builds and buyers trust.

## Pinning (no floating versions)
Exact versions only. Every action is pinned by full commit SHA with the tag in a comment. The JDK
comes from the mirror's `.buildspec` (URL and SHA-256). Maven, Grype, OSV-Scanner, OWASP
Dependency-Check (with its own pinned Temurin 21), jq and cosign are
downloaded at exact versions and checked against their checksums (the `env` block), and so are
the VEX validators. These CI tools are outside the from source rule and are recorded by version
and checksum. Plugins are
called by exact coordinates. Maven builds fail on dynamic dependency versions (Enforcer
`banDynamicVersions`, tested) and on a plugin without a version. Gradle builds fail on dynamic or
changing versions and on a missing or stale `gradle.lockfile`, and need `distributionSha256Sum`. Lines marked
UNVERIFIED were written from documentation without a run and need checking on the first run.

## Runners (owner decision 97)

Every job runs on GitHub hosted runners today: `ubuntu-24.04`, the default of the `runner` and
`signing-runner` inputs. GitHub hosted minutes are free for public repositories, so self hosted
runners save no money here. What they bring is control (the image, the network), speed and
caches. SLSA Build Level 3 assurance for our provenance holds only while every build runs on an
ephemeral, isolated runner. A mirror switches by passing `runner: <label>`, so nothing waits on
the self hosted runners.

Requirements, each with its test, for the runner phase after the bootstrap:
- SR1. Ephemeral runners: one job per fresh VM or container, registered just in time (GitHub's
  JIT runner configuration) and destroyed after the job. Test: a second job never lands on the
  same machine, and a file written by one job is absent from the next.
- SR2. No code from a fork's pull request ever runs on them. GitHub warns that self hosted runners
  should almost never serve public repositories, because anyone can open a pull request and
  compromise the machine (GitHub Docs, Secure use reference, "Hardening for self-hosted runners",
  and "Managing access to self-hosted runners using groups"). So: pull request workflows from
  forks need approval for every outside contributor (Settings, Actions, General, "Require
  approval for all external contributors"), and run only on GitHub hosted runners. The mirrors'
  `ci.yml` passes the self hosted label only for `push` events on release branches and for the
  `release` tag. Test: a fork pull request runs on `ubuntu-24.04` and waits for approval.
- SR3. Runner groups (Settings, Actions, Runner groups): a build group with "Repository access"
  set to the selected mirror repositories, "Allow public repositories" on only for that group,
  and workflow access limited to the shared workflows of this repository at their pinned commits
  (`maven.yml`, `gradle.yml`). A separate signing group for the attest and release jobs (owner
  decision 98). GitHub's documentation ("Managing access to self-hosted runners using groups",
  read 2026-11-29) says every organisation has one default runner group and that owners on the
  GitHub Team plan can create more. So on GitHub Free the separate signing group needs either
  the Team plan or repository level just in time runners, the owner's choice at the runner
  phase. UNVERIFIED: whether limiting a group to selected workflows needs a paid plan. Test: a job of another repository or another workflow is refused by
  the group.
- SR4. Runner images built by Ansible from pinned inputs (base image by digest, packages by
  version, the runner release by version and SHA-256), rebuilt on a schedule and on every runner
  release, with no long lived secret on them: the JIT configuration is the only credential and
  lives for one job. Test: the image build is reproducible from its inputs, and a scan of the
  image finds no token or key.
- SR5. Egress controlled on the runner host, not inside the job: only the approved sources of the
  hermetic fetch phase (HB1) and GitHub's own endpoints are reachable. The same control serves
  the hermetic builds of owner decision 96. Test: a job that reaches any other host fails.
- SR6. Host level caches, read only to jobs: Maven artefacts already checked by hash and
  signature, and the nightly NVD snapshot, each filled by a job of its own and checked before use.
  Test: a changed cache file fails the next build's check.
- SR7. The signing runners (SG4 of the artefact repository) run only the attest and release jobs
  after the owner's approval, never build code, and are the only place the signing permission or
  an HSM is reachable. The artefact repository's publish rule then accepts the signing group's
  runner instead of `github-hosted` (its requirement PB2 changes with this). Test: a build job
  sent to the signing label is refused by the group.
- Where the runners run (the owner's own hosts or a cloud) and how they scale (for example
  actions-runner-controller on Kubernetes, or ephemeral VMs started per job), and the paid plan
  or the workaround for the signing group: decision B14, decided at the runner phase (owner
  decision 106). The bootstrap runs everything on GitHub hosted runners, and a mirror moves by
  the `runner` and `signing-runner` inputs.

## Hermetic builds (owner decision 96, after the runners and before the HSM)

A later stage the owner chose, built after the bootstrap: every dependency build runs with no
internet access. The order after the bootstrap is the runners, then the hermetic builds, then the
HSM (owner decision 105), so every file that ever carries the real signature comes from a sealed
build. Requirements, each with its test:
- HB1. A fetch phase with network that takes files only from approved sources (our artefact
  repository, Google's builds, pinned URLs) and checks every file by hash or signature. Its list is
  complete: one online build per version records every file Maven or Gradle downloaded, plugins
  resolved late included, and that recorded list is committed and reviewed like
  `trusted-checksums/`. Test: a file not on the list, or with another hash, fails the fetch.
- HB2. A build phase in a container with `--network none`, Maven offline (`-o`) or Gradle
  `--offline`, the fetched files mounted read only, and no secret. Test: the build passes with the
  network off, and a build that needs a missing file fails instead of downloading it.
- HB3. A separate publish job that signs and uploads and never runs build code (the `release` job
  today, on the signing runners at SR7). Test: the publish job's steps run no build tool.
- HB4. Tests that need the network go on the mirror's `tests-skip.txt` with their reason and
  issue. Test: the suite passes offline with that list.
- HB5. Native builds fetch and pin their sources and compilers up front (by SHA-256 or our
  mirror's commit, `NATIVE.md`). Test: the native build passes offline.
- HB6. An outbound firewall on the runner limits even the fetch phase to the approved hosts (for
  example step-security/harden-runner in block mode, pinned by commit SHA, on GitHub hosted
  runners, and the host egress control of SR5 on self hosted ones). Test: a request to any other
  host is blocked and logged.
- HB7. A CI check fails any build that was not sealed: the build job records that it ran with the
  network off and only listed inputs, and the attest job refuses a run without that record. Test:
  a build with the network on is refused at attest.
- Already met in part: local builds run in the pinned linux/amd64 container (B11), Maven
  resolution is checked against the committed trusted checksums (P5), Gradle's toolchain auto
  download and detection and its build cache (local and remote) are off, and the commons-cli calibration built a second time fully offline with a jar
  byte identical to Maven Central's (2026-11-28).

