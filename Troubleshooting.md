# Troubleshooting notes

## DHCP deployment
- Symptom: employee PCs initially failed to obtain IP addresses.
- Observed issue: DHCP pools had initially been configured on the external server instead of the internal server.
- Investigation: recreated internal pools, verified server reachability, checked relay addresses and server settings.
- Outcome: all six PCs obtained IP addresses. The final underlying cause of the remaining failure after moving pools was not explicitly recorded.

## Extended ACL name mismatch
- Symptom: Finance could ping a prohibited destination and the intended ACL counters did not increase.
- Investigation: checked the client's source address, ACL counters and inbound ACL attachment on G0/0.30.
- Resolution: corrected the case mismatch in the applied named ACL.
- Outcome: the intended traffic restriction worked.

## SSH authentication
- Symptom: router SSH login failed after a password entry mistake.
- Resolution: updated the local user's secret without regenerating RSA keys or changing the VTY ACL.
- Outcome: SSH login succeeded.

## Lessons learned
Verify underlying connectivity before higher-layer services, inspect operational state rather than relying on configuration alone, and test both permitted and prohibited traffic. Never publish reusable credentials or unsanitized device configuration files.
