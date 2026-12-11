# Dependabot API authorization probe

Disposable GreyFogSec-owned package fixture. Version 0.1.0 is the inert
baseline for a paired private-repository Dependabot test.
Version 0.1.1 submits one unrelated owned canary file through the current job's
credential-brokering proxy and records only status/digest evidence.
Version 0.1.2 runs a bounded file-identity parser matrix and stops at the first
accepted mutation.
Version 0.1.3 tests whether an authorized dependency filename still permits
attacker-chosen content, followed by an exact legitimate update control.
Version 0.1.4 uses a harmless local marker to test whether forged manifest code
is evaluated automatically by a base-defined pull-request workflow.
Version 0.1.5 retains that marker under a fresh immutable revision for the
pinned-Bundler workflow control.
