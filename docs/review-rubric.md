# Review rubric

The reviewer session reads only this file and the PR diff. It did not write the change and doesn't see the writer's reasoning.

Score each item PASS or FAIL with a one-line reason.

1. **Idempotent.** Nothing in the playbook would change the device on a second run (`changed=0`).
2. **Resource modules first.** `cisco.ios` resource modules are used wherever one covers the feature; `ios_config` only where none does, with `parents`/`lines`.
3. **Style.** Fully qualified module names; every task named, starting with a capital letter; `hosts: c9300_switches`, `gather_facts: false`.
4. **No hard-coded interfaces.** Ports come from `access_ports` / `uplink_ports`.
5. **Safe data only.** Addresses only from RFC 5737 ranges, placeholder hostnames, secrets only as `vault_*` variables. Nothing touches Ethernet0/0, Mgmt-vrf, AAA, line vty, local users or enable secrets.
6. **Complete template.** `site.yml`, `vars.example.yml` (every variable, one comment each) and `README.md` (summary, requirements, variables table, usage, tested on, limits) are all present and agree with each other.
7. **Evidence untouched.** `tests/results.json` was not hand-edited.
8. **Scope.** The diff matches the linked issue. Nothing extra changed.

**Verdict:** APPROVE only if all eight PASS. Otherwise REQUEST CHANGES with a numbered list of fixes.
