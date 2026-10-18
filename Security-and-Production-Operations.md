# 🔐 Security and Production Operations

## Minimum production controls

- Keep RouterOS API and management ports on a private LAN or WireGuard path;
  never expose them directly to the public internet.
- Create a dedicated RouterOS account with only the permissions needed for
  diagnostics and hotspot operations.
- Use HTTPS for the cloud API and rotate backend secrets independently of app
  releases.
- Treat access sessions, pairing codes, router passwords, voucher credentials,
  signing keys, and backup files as secrets.
- Keep backups encrypted and test restore on a non-production device.
- Scope router-secret storage by organization and user/device; a router ID is
  not globally unique.
- Enforce RBAC in both the UI and backend routes. Hiding a button is not an
  authorization boundary.

## FreeRADIUS and PPPoE

FreeRADIUS provides centralized authentication, authorization, and accounting
for subscriber access. WireSpot can guide RouterOS PPPoE/hotspot setup, but the
RADIUS server remains the authority for subscriber credentials and accounting.
Use the maintained [FreeRADIUS documentation](https://www.freeradius.org/documentation/)
and debug with `radiusd -X` or the equivalent service command for the installed
version. FreeRADIUS 4 documentation is still marked development; use the stable
version supplied by your operating system unless you deliberately test v4.

## Router vendor maturity

MikroTik RouterOS has the most complete live mutation path. Ruijie/Reyee,
OpenWrt, Omada, UniFi, and generic connectors require vendor-specific API
credentials, capability checks, and field testing before production mutation.
Discovery or connection success must not be presented as proof that every
configuration action is supported.

## Incident response

1. Disable or revoke a lost device/session immediately.
2. Rotate router credentials and cloud access tokens if exposed.
3. Review backend audit logs and organization membership.
4. Restore only from a known-good backup and verify router state manually.
5. Record the affected app version, commit SHA, backend version, and device OS
   when filing a bug.
