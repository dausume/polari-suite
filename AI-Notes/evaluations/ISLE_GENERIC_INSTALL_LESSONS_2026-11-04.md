# Isle generic installation: Electronics field findings

User ruling, 2026-11-04: installation is a generalized framework capability for
any defined app. Per-app shell installers and per-failure recovery scripts are
not the product. Isle already provides discovery, placement, deployment,
certificates, DNS, topology and engine declarations; this exercise exposes bugs,
missing reconciliation and UI feedback in those existing paths. Fix and extend
those paths instead of building a parallel Electronics installer.

## Observed state and evidence

Device: econ-core, existing remote member. Package upgrade succeeded:
CLI 0.1.193+electronics1, store 0.1.73+electronics1, shell 0.1.47+toggle1.
Board worker version 2026.11.04-1 was subsequently created through `isle app deploy`.
No optional econ backend, VM, USB flashing, core recreation or Ethernet rejoin.

Evidence is retained on econ in `~/collab/electronics-worker-20261104/`:
original SHA256SUMS, source-manifest.json, archive, deploy-board.sh,
route-diagnostics.txt, and the session's user-supplied lease recovery output.
The compatibility/recovery scripts in that folder are temporary diagnostic
workarounds. They must not become supported app installation requirements.
`publish-board-route.sh` has been prepared but no successful run was reported;
its hostname explanation is not yet a verified DNS repair.

Confirmed boundaries:

- Original archive checksums pass. Its OCI manifest digest is
  `sha256:01058067dae191e5471942ae6be03bfa0ee1afb9ac31e367d8997759d9acfcb4`.
  That manifest references config digest
  `sha256:52080dde5acfbfabec3a80e99c68928d986dd3f7d46027cca5b0b6d66dd39eef`.
  Both blobs were independently hashed. Docker 29.1.3 reported the first as
  `.Id`; the rollout script required only the second and falsely refused it.
- Worker container started, engine declaration was written, service certificate
  enrolled, registry/topology reported, and nginx configuration validation passed.
- Remote agent was reported healthy although its live route table lacked the
  Isle subnet. Docker network metadata still listed 10.10.0.252. Therefore
  Docker IPAM metadata and nginx-local health were insufficient readiness evidence.
- Worker localhost `/capability` succeeded, with AVR tools and twin available.
- DHCP recovery on the existing agent interface obtained 10.10.0.147/24.
  Live address/route and the packaged address detector then agreed. Trusted
  HTTPS via the agent bridge using explicit name-to-address resolution passed.
- Ordinary `board-engines.isle` DNS and public HTTPS remained unavailable.
  A successful capability probe is not successful compilation or UNO/twin
  acceptance. Those remain unverified through the published route.
- Host Wi-Fi default route and physical Ethernet membership were preserved.

## Shared defects and implementation ownership

### 1. Image identity compatibility

Immediate failing code: rollout `deploy-board.sh` hardcodes a config digest as
Docker's only possible image identity. Generic artifact admission must own this
logic. Represent config, platform manifest and index digests as distinct typed
fields; verify their content-addressed links and selected platform against the
release manifest. Accept only equivalent verified identities, not arbitrary
alternative hashes or mutable tags. Preserve the original release bytes.

Regression: run one fixture through config-ID and manifest-ID inspection
results; both pass only for the same verified archive. Wrong config linkage,
wrong platform/tag, modified blob, unrelated digest and stale release fail.
Exercise both supported Docker storage modes in integration testing.

### 2. Remote agent lease lifecycle and health

Owning paths: `isle-agent/isle-remote-agent/remote-entrypoint.sh`,
`isle-cli/scripts/agent-address.sh`, agent health checks and update lifecycle.
The inspected entrypoint requests DHCP once using `udhcpc -n -q`; it continues
with nginx after DHCP failure. The deployment detector correctly refused the
missing live address; the earlier health signal was misleading.

Reconcile the existing configured MAC/interface with its live lease and route.
Keep DHCP renewal/retry supervised and bounded, expose a degraded-network state,
and recover when the cable/router becomes available. Do not replace a worker,
assign a static fallback or rejoin the device as an implicit recovery action.
The actual DHCP failure cause still needs the agent's startup/client logs.

Regression: boot without router, restore router, expire a lease, change network
interface order, and vary Docker bridge pools. The same registered device and
worker survive; readiness becomes healthy only after a live verified Isle lease.
No Wi-Fi default-route change; no address collision; no competing DHCP clients.

### 3. Canonical device identity and DNS reconciliation

Owning paths: `names.py`, join/update migration, remote agent configuration,
`dns-reconcile.sh`, topology ingestion and service publication.
Saved identity and saved remote hostname are `econ-core`. Running agent metadata
retains `dausume-dnb20-series`; the entrypoint uses the container hostname for
DHCP. The inspected core relay requires exact DHCP-hostname/device equality.
This is evidence of a likely identity-migration gap, not proof of the router's
current lease hostname or of a completed fix. Inspect the core lease/relay logs.

Carry canonical identity through updates and renewals. Prefer a verified
registered device-to-agent identity mapping over incidental OS hostnames. Do not
relax exact matching to guess ownership from a single remote lease. An update
must migrate stale agent configuration through the normal lifecycle and preserve
applications, sessions, certificates and Ethernet membership.

Regression: old OS hostname plus canonical registered device name, hostname
rename, multiple remotes, lease changes and offline core. Only the owning app's
record is reconciled, and every required device can resolve its certified URL.

### 4. Resumable generic installation and truthful UI

Owning paths: `app-deploy.sh`, generic manifest/release installer, deployment
journal, Store install/status/retry views and engine-provider discovery.
Current install reached container/certificate/registry stages before routing
failed. The rollout wrapper then treats an existing worker only as a verification
branch. Recovery must be a shared state transition, not another app shell.

The install journal should distinguish artifact admitted, runtime started,
agent network ready, certificate verified, DNS published, trusted endpoint
healthy, engine binding ready and app acceptance checked. This extends existing
capabilities; it is not a new parallel installer or an invented module system.
A normal retry/resume reconciles missing stages on the same instance. It must not
replace sessions, reload unchanged images or report complete from `/capability`
alone. Show actionable failures in the native UI and retain diagnostics there.

App definitions supply declarative runtime/artifact/resource/engine requirements
and bounded health/acceptance probes through the existing supported schema. No
literal board-engines name, subnet, hostname, compiler or image digest belongs in
shared logic. Standard install authentication remains platform-owned; users must
not need to assemble sudo shell sequences to install each app.

Regression: kill or disconnect after every install stage and resume via the same
normal UI/CLI action. Test Electronics and a second unrelated defined app through
the identical orchestration. Assert instance/session preservation, idempotent
registry/DNS/certificate behavior, honest pending/error states and successful
cross-device access before completion.

## Completion and follow-up

The app packages are installed and the worker is running; published service
readiness and full Electronics acceptance are not complete. Do not tell the user
to keep using custom shells as the standard workflow. Carry these findings into
the active Isle implementation and release, then verify through the normal app
installation UI. Archive workarounds as incident evidence after generic fixes
land; do not silently delete their provenance or promote them into product APIs.

Local source checkout is at Isle-Mesh b029fc9, older than installed CLI193.
No installed system files or stale framework code were patched for this report.
A current-source patch/release and cross-device test remain required. This report
does not claim the generic fixes are implemented or that another agent received it.

## Follow-up evidence and shared-source fix — 2026-11-05

DHCP reannouncement with the saved device identity plus normal registry ingestion
was followed by shared DNS resolving board-engines.isle to 10.10.0.147 on econ.
The public request then failed with Errno113 No route to host. The core's normal
DNS probe remained unresolved and explicit-address HTTPS timed out; cross-device
acceptance is still unverified. Local trusted agent-bridge HTTPS continues to
work. The udhcpc resolv.conf replacement warning is a separate lifecycle issue.

The current shared source was fetched at origin/dev2cfef2c. Generic host-local
ingress fix03c3239 extends hosts-reconcile to remote members using their existing
local app registry and verified internal agent bridge address. It preserves core
loopback behavior and router DNS; no app-specific names or fixed bridge subnet.
It removes stale owned entries on unregister and preserves existing hosts on
missing/invalid bridge data, registry read failure, or copy failure. Core tests,
five member regressions and four agent-address tests pass. Code is committed,
not yet installed or released; end-to-end acceptance is not claimed.

## Human/AI parity requirement and existing implementation

User reaffirmed: one parameterized terminal operation per action, with critical
operations exposed visually through the App. UI buttons must invoke the same
operation, validation, execution and result model as an AI's CLI call. This is
an existing architectural requirement, not a new Electronics subsystem. HDMI
availability must not be necessary to operate the core through its normal CLI.

Current source verification: shell858ea0a `HostInstall.installCommand(name)`
returns fixed argv `pkexec isle store install <name> --yes`; `ShellFrame`'s
`store.install` handler delegates to it and returns the process result. CLI
2cfef2c `store.sh` reads the catalog install plan and delegates deployment through
shared commands. This confirms a shared path already exists. Preserve it and
put the missing artifact admission, update/reconcile and resume behavior there.
Internal shared shell implementation is not itself the defect; app-specific
installation/recovery sequences presented as product workflow are the defect.

Release acceptance must demonstrate the same operation/configuration from CLI
and native App for two unrelated defined apps, with the same journal and error
states. A normal retry must finish the existing instance without replacement or
new per-app commands. Package/update status must come from live state: current
core SSH dpkg-query printed empty versions for the three packages despite their
previous rollout record. That discrepancy is under investigation, not explained
away by stale handoff data.

## Follow-up audit: service names and install artifacts

Generic ingress follow-up 42f3180 covers registered service subdomains as well
as app domains. The existing nginx generator combines service.subdomain with
app.domain and adds .isle aliases for legacy .local names. Reconciliation now
includes those validated names, without overriding mDNS. Six member tests,
core hosts tests and four address tests pass; this remains source validation,
not evidence of an installed release or restored published HTTPS.

The live board-engines catalog response also exposes a generic installation
gap: its install plan passes a relative docker-compose.board-engines.yml path.
A member cannot resolve that developer checkout path from an arbitrary working
directory. Catalog-defined apps need immutable, verified artifact resolution
through the shared store operation. Supplying a bespoke installation packet
conceals this missing framework capability rather than completing it.

Native store.status currently treats an app configuration directory as deployed.
Failed deployments can retain that directory, so readiness must instead report
the shared operation's actual stage and runtime checks. The inspected frontend
1476d35 update dialog exposes a command to copy, not an executable shared update
action. These are source findings; the running frontend version is unverified.
