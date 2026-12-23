# Security

## What the tool does with your credentials

- It asks for a Jamf Pro **API client** (client ID and secret) or a **username and password** when you run it. The secret
  and the password are read with `getpass`, so they are not echoed. They are kept in memory for the run and are never
  written to a file or sent anywhere except your own Jamf Pro server.
- It talks only to the Jamf Pro server you name, over https with Python's default certificate checking
  (`ssl.create_default_context()`). It exchanges the credential for a short-lived token, renews it once if it expires
  mid-run, and invalidates it when the run ends.
- It needs only the privileges described in the README: Create, Read, Update and Delete on Smart Computer Groups,
  Policies and macOS Configuration Profiles. An API client carries just its role's privileges and can be revoked on its
  own, so prefer one to a user account.

## Files it writes

| File | Holds |
|---|---|
| `jamf-rename-backup-<timestamp>.json` | A full backup of the group and everything that referenced it: names, IDs, criteria and scopes of your own Jamf objects |
| `jamf-rename-errors.log` | Only when an update fails: the failing request and Jamf's answer |

Neither holds a password or a token, but both describe your environment. Both are in `.gitignore`; look before you share
one, and never attach them to a public issue.

## What it does not do

No telemetry, no update check and no network access other than your Jamf Pro server. It is one standard-library Python
file with no dependencies to audit.

## Reporting a vulnerability

Please report privately, through a [GitHub security advisory](https://github.com/neil-bh/jamf-smart-group-renamer/security/advisories/new) on this repository (Security
tab, "Report a vulnerability"). Do not open a public issue for it. Say which version and how to reproduce it.

This is a small project looked after in spare time: expect a first answer within about a week. Anything that could leak
a credential, or change objects in Jamf Pro that the run did not announce, is treated as the most serious kind. For
everything else, see [SUPPORT.md](SUPPORT.md).
