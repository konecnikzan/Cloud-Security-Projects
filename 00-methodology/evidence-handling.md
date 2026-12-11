# Evidence handling

1. Collect only what a finding needs. Prefer configuration over user data.
2. Store evidence in an encrypted location outside any Git repository.
3. Name files `<finding-id>_<short-description>_<YYYY-MM-DD>`, and log each one in the
   report's evidence index (what, where from, when, how verified).
4. Redact personal data (names, UPNs, emails, IPs, tenant IDs, domains) in anything
   that leaves the private store, including the report's screenshots where possible.
5. Delete all evidence on the agreed date and confirm deletion to the client in writing.
6. Before every `git push`, search staged files for tenant IDs, domains, emails, names,
   IPs and tokens. `.gitignore` and gitleaks help, but they are not a security boundary.
7. If a secret or personal data is exposed, revoke or rotate it immediately and notify
   the client.
