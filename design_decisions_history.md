# Design decisions history

## Keep the retention TODO brief — 2026-12-13 CET

The user requested high-level TODO summaries only. Condense the transferred
retention decision while preserving encryption, existing captures, no-replace
behavior and the need for a policy before deletion. No policy is selected.
Documentation `2cacfe28c81a6d5f451a07b76e2f3db98ec1e756` was independently
verified on remote main by 2026-12-13 14:42:47 CET.


## Publish the deferred retention documentation — 2026-12-13 14:30:48 CET

Documentation implementation `614042f6e57acf968827df8387dcb941f1de1dd6`
adds TODO.md and updates only README.md and this history for `bead-wd-778i`.
Scoped file/diff review, whitespace checks and checks for the TODO link,
historical task identity and necessity estimate passed. This preserves a future
decision; it does not select or implement retention, alter protected inputs,
change release version0.1.0 or perform host/capture/cleanup operations.

A normal fast-forward SSH push to the existing origin/main succeeded. A fresh,
independent remote branch lookup returned
`614042f6e57acf968827df8387dcb941f1de1dd6` for `refs/heads/main`, collected
by 2026-12-13 14:30:48 CET. This verifies publication of the implementation;
it supersedes that step's earlier prepared-only status below. Existing schema,
comparison and Job Template holds remain unchanged; no operational acceptance
is claimed.


## Preserve the deferred capture-retention decision — 2026-12-13 14:27 CET

The user requested moving deferred TODO work from the tracker into each owning
repository before closing its backlog record. Add the separate optional
capture-history decision (`bead-wd-778i`) to TODO.md and link it from README.
Agent-estimated necessity: 5/10; the explicit backlog-transfer request applies
even though this optional item is below the standing repository-information
threshold. The estimate does not select a retention policy.

Keep the existing atomic new-capture/no-replacement behavior. The owner has not
selected capture count, naming, history limits, automatic deletion or cleanup.
Comparison reporting remains a separate feature. No encryption/credential,
schema, scanner, host, default configuration or Job Template hold changes here;
no implementation or operational action is started. Version remains 0.1.0.

Prepared from published main `053fe986ae029553c7d7777c89b4a3e4760a26c4` in an
isolated SSH clone with the original checkout untouched. Documentation checks,
commit and verified publication are recorded by the coordinating delivery after
they occur; this entry does not claim those outcomes in advance.


## 2026-11-09 — Start RHEL-ConfigAsCode

The owner selected this repository name and public visibility. Reusable RHEL
OS configuration logic and generic templates belong here. Actual configuration
belongs as whole-file Ansible Vault ciphertext in the separate private
RHEL-ConfigAsCode-secrets repository; credentials remain outside Git.
Only the public repository is to be an AAP Advanced Features submodule.

The starting point is a RHEL host after first login with Ansible access. The
owner requires an extensible template, a scanner and applying reviewed saved
configuration, using RHEL System Roles where applicable. Application stacks
are excluded. The initial section schema and added areas are proposals, not
selected architecture or implemented scanning/applying. Later owner replies
selected RHEL 9/x86_64 first and new-host configuration with modular external
overrides. The Vault credential source was unresolved at initialization and
was subsequently selected as an existing protected external password file.

Initialization commit: `e780302`. It contains documentation and the explicitly
proposed generic template only. YAML parsing and unmanaged/unscanned defaults
passed static validation; independent scope review found no concrete issue.
Executable scan/apply behavior, certified artifact contents and live tests
remain unverified.

## 2026-11-09 — Define the initial platform and modular input requirement

The owner selected RHEL 9 on x86_64 for initial support, RHEL 10 later and RHEL 8
only as optional funding-dependent future work. Every module must accept external
variables overriding saved CaC. A new host means an already-running RHEL host;
it may be configured from complete external inputs or CaC populated beforehand,
without a prior scan. Reusing a saved configuration for a similar host is required.

The mandatory module list and field/merge semantics are proposals awaiting
agreement. No alternate platform support or executable deployment is implied.
The owner subsequently accepted logging, authentication including AD integration,
services and certificates. The DNF discussion distinguishes repository/update
policy from each package's exact/present/latest setting; no new defaults are selected.
Scope documentation commit: `ca6371c`. Later discussion accepts fuller DNF
settings as CaC data and asks for the existing CoP presence-based style.
The template proposal therefore supersedes its initial managed flags with
defined/apply and undefined/skip semantics and separate scan metadata. This does
not establish universal field omission behavior for every System Role.
Mandatory new-host inputs must be validated rather than silently skipped.
Corresponding follow-up commit: `37ac7a9`. Static validation confirms a sparse
desired-section map, separate scan metadata and 21 commented catalogue areas;
no apply module is selected by the generic template. These remain design/data
checks, not verification of executable capture or apply behavior.

## 2026-11-09 — Record the selected external encryption password file

Documentation commit: `a9d50c9`. The owner selected an existing protected
Ansible Vault password file, resolving the encryption-input question. Its actual
name, path and contents stay outside both repositories. Metadata-only checks
confirmed that the file exists, is readable and has mode600; no contents were read.

This corrects the earlier unresolved-source wording. It does not implement or
verify encryption, scanning or applying configuration. Module policy remains
an independent unanswered decision; optional-only behavior is a recommendation.
No real host configuration, credential or new runtime mechanism was added.

## 2026-11-09 — Start defining the template one module at a time

The owner requested building the template in the original brainstorming order,
clarifying a bounded scope for each module before expanding it. The comments
now begin with root password and preserve the original sequence through
subscription, repositories and Insights. Discussion order does not prescribe
execution order. Later catalogue areas remain unexpanded.

The first proposal contains one root-password hash field, with capture/replay
versus supplied-only behavior awaiting the owner's choice. Real hashes remain
inside encrypted host data. No plaintext recovery, account-policy expansion,
scanner, apply operation or live host change is introduced. The independent
optional-module policy remains unanswered. Version stays 0.0.1 because these
are documentation and inactive template comments only.

Template/documentation commit: `09770eb`. YAML parsing, empty desired-section
maps, original comment ordering, generic placeholders and whitespace checks
passed. These are static checks only; no executable functionality is claimed.

## 2026-11-10 — Implement the first deployment slice before its scanner

The owner approved root hash capture from shadow, declared local accounts with
fresh SSH keypairs saved in encrypted CaC, wheel passwordless sudo and disabled
SSH password authentication with service restart. All modules are optional.
The owner explicitly requires config_source to select default_config or
stored_config, deployment code commits to be patch releases, and scanner code
to follow completed deployment playbooks as minor releases. This deployment
slice advances to 0.0.2; no scanner is included.

The implementation uses ordinary Ansible task files, native account operations,
certified POSIX authorized-key content and certified sudo/SSH System Roles.
Dependencies are pinned to the existing verified artifacts: System Roles1.120.5
and POSIX2.2.2, with combined core minimum2.16. No tool was installed or content
vendored. Selected fields are validated before configuration tasks; external
dictionary overrides recurse and lists replace. Default and stored maps stay
separate. Private client keys never deploy to targets.

Focused review corrected unrelated SSH host-key management, added effective
per-user SSH connection checks and timestamp-independent sudo execution tests.
SSH preserves unrelated configuration, requires existing UseDNS no for its
IP-based management context, validates before restart and reconnects afterward.
Other client contexts and arbitrary policy conversion remain outside this slice.

Ten real Ansible encrypted-input tests passed, including source selection,
overrides, optional sections, invalid inputs and absence of fixture secrets in
output. Deployment and verifier syntax checks and offline production strict lint
passed. These are development checks, not deployed functionality or formal review
acceptance. Protected default preparation verified two distinct matching keypairs;
source shadow access still needs existing sudo authentication. Test guests are
being prepared separately. The owner permits local Ansible for development but
requires AAP from the first functional test. AAP setup and actual deployment,
verification, repeated apply and key-login tests remain pending.

Implementation commit: `9e64c7c` (deployment patch0.0.2). The scanner has not
been authored or included in that commit. This record does not turn the pending
AAP functional checks into passed results.

## 2026-11-10 — Make the command-line deployment test repeatable

Implementation commit: `b6ca6c4`, deployment patch **0.0.3**. The owner selected
command-line execution for the first functional tests, superseding the earlier
AAP-first choice while keeping Job Template creation on hold. The existing
deployment playbooks first passed on both authorized disposable guests at
`b206bd3` / **0.0.2**: six changed tasks per guest, all 46 state checks per
guest, zero changes on repeat and four fresh key-only logins with passwordless
sudo. Cold rollback baselines had been verified before those tests.

The small controller-side runner reuses the existing Ansible/SSH commands for
protected credential materialization, ordered apply/verify/repeat, encrypted
evidence, numeric results and cleanup. It tries the generated management key
first and prompts only for initial authentication refusal; strict enrolled
host-key checking and fresh key-only connections avoid false login proofs.
The host-key input was explicitly enrolled on first use, without replacing
existing pins; no independent hypervisor key attestation is claimed.

An initial runner attempt failed before host access because the C locale did not
meet ansible-core's UTF-8 requirement. A bounded read-only reproduction confirmed
that cause. The installed UTF-8 C locale corrected it, and inventory diagnostics
now remain encrypted with the other evidence. Four mocked controller-path
checks, Python syntax and whitespace checks passed; these supplement live proof.

The corrected version-controlled runner then passed on both hardened guests:
both applies made zero changes, both 46-check verifier passes succeeded per
guest, and all four fresh key/sudo logins succeeded. Temporary private keys
were removed. Persistent fact caching is explicitly disabled for these test
runs. Private client keys remain in the encrypted companion, and source host
configuration was never changed. AAP end-to-end acceptance, scanner captures
and restoration tests remain separate unfinished work; no formal review
acceptance or new AAP object is claimed. Scanner code follows this completed
deployment patch as a minor release.

## 2026-11-10 — Capture and replay the first four modules

Implementation commit: `19ead369c53b675815de5b6b78f8f835499cfde3`, scanner
minor release **0.1.0**, following completed deployment patch **0.0.3**.
The scanner captures the usable root hash, explicitly selected local accounts
and public keys, selected wheel membership and the active owned sudo rule,
and effective SSH authentication settings. It rejects unsupported policy
rather than claiming a complete replayable capture. Private client keys cannot
be recovered from targets and are never included. Captures use separate
stored_config sections; default_config remains unchanged.

Existing certified content and native utilities were checked before choosing
bounded read-only commands. The publisher requires controller-local pipelined
module transport with remote-file retention disabled, encrypts through Vault
stdin, verifies the encrypted readback in memory and publishes exclusively.
The native file hard-link operation can replace an existing symlink even with
force disabled; exclusive ln --no-target-directory avoids that overwrite.
Existing outputs are refused. Capture history and comparison remain deferred.

The recovered scanner file approval was resolved before the subsequent guard
and validation work. No pending decision was bypassed or old request retried.
Eight real Ansible fixture tests passed, including precise negative assertions
for unsupported inputs, existing output and retained module files. All five
entrypoint syntax checks and offline strict production lint passed with zero
findings. No dependencies were installed.

The repeatable command-line functional test passed on both authorized guests.
Its thirteen encrypted evidence records cover default apply, verification,
repeat apply, scanning, stored replay, verification against captured and original
desired state, and four fresh key-only logins with uncached passwordless sudo.
Both complete captures contain four sections and no private keys. The original
default ciphertext remained byte-identical. All eight changed results during
the scan round trip were controller-local encrypted workspace/publication work;
no guest configuration task changed. Temporary private keys were removed.

These results establish the scoped command-line functionality. AAP end-to-end
acceptance, formal review and snapshot restoration remain unperformed. The
owner's hold on creating Job Templates remains in force.

## Select the project label — 2026-12-13 10:38:52 CET

The user explicitly selected **`rhel_cac`** while standardizing the AAP project
inventory, then requested that each project keep its own documentation. The
approved label-bearing object scope is job templates, workflow job templates,
inventories and schedules; SCM Project objects themselves do not expose Controller
label associations. The name follows the selected lowercase/underscore convention
and replaces the earlier unselected project-label proposal wherever applicable. No
existing project-owned Controller label definition was found in the inspected
source.

This naming change preserves the owner's No-JT boundary, encrypted-input ownership
and separate formal AAP acceptance requirement.

The current implementation and its command-line verification remain as documented
below. AAP Job Template creation remains on hold; this label decision does not
resume it.

Outcome: README and this history record the selected name and actual scope. This
is documentation only, with no executable/configuration implementation commit,
version change, live AAP write, deployment or new test claim. The exact
user-message time is unavailable; the heading records documentation time. Existing
holds and pending decisions remain.
