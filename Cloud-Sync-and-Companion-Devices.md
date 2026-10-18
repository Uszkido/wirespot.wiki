# ☁️ Cloud Sync and Companion Devices

## What users enter

Users normally need only their WireSpot account and the backend URL supplied by
the operator. The app stores the authenticated session securely and uses the
organization attached to the account. Do not ask users to generate arbitrary
bearer tokens or paste tokens into chat, screenshots, or source files.

The deployed service exposes a health endpoint at the service root and
authenticated API routes below `/api/v1`. A typical configuration is:

```text
API base URL: https://<your-backend-host>
Organization: selected or assigned after sign-in
Access session: issued by signup, login, or mobile pairing
```

## Mobile setup

1. Open WireSpot and create a local PIN.
2. Open **Cloud Sync** and choose **Sign up** or **Sign in**.
3. Save the displayed API base URL if the operator has provided a self-hosted
   backend URL.
4. Test the connection, then run **Sync Now**.
5. Confirm the organization and cloud session status before sharing a device.

Cloud sync uploads supported routers, vouchers, settings, telemetry, and backup
payloads. It is authenticated and organization-scoped; a successful health
check alone does not prove that an authenticated sync will succeed.

## Web dashboard setup

Sign in to the web dashboard first. The dashboard must use the same backend and
organization as the mobile session. If the dashboard has no account or cannot
create one, verify that the backend's auth routes are deployed and that the web
origin is allowed by CORS. A Firebase-hosted static site does not replace the
backend API.

## Windows companion pairing

An activated mobile device can authorize a companion Windows installation. This
allows a phone and PC to share one device-bound subscription while still using
separate local storage.

1. Sign in to Cloud Sync on the activated phone.
2. Open the authenticated **Companion** section.
3. Select **Generate Windows companion code**.
4. Enter the displayed one-time code in the Windows app.
5. Complete the pairing and verify the organization shown on both devices.

The code expires after 10 minutes and is consumed after one successful pairing.
It is not a permanent activation key. Generate a new code if it expires or is
entered incorrectly.

## Common sync failures

- **404 on backup upload:** check that the app points to the current backend
  host and that `/api/v1` routes are deployed; do not append `/api/v1` twice.
- **401/403:** sign in again, confirm the organization, and revoke/rotate an
  exposed credential.
- **Health succeeds but sync fails:** health is unauthenticated; inspect auth,
  CORS, organization membership, and backend logs.
- **Dashboard is empty:** run a mobile sync, confirm the same organization,
  then refresh the dashboard.
