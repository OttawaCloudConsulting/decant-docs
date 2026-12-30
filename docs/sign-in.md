---
icon: decant/shield
---

# Configure OpenID Connect sign-in

Decant is a self-hosted package gateway—a proxy between package clients and upstream registries that enforces policy. A shared Decant server exposes two separate network listeners: the **gateway listener** (`listen.gateway`), where package clients such as `npm`, `pip`, and Docker pull packages, and the **management listener** (`listen.api`), which serves the web console and management API.

You can connect one or more OpenID Connect (OIDC) identity providers side by side so people sign in to the web console and management API with their organization accounts. OIDC providers are configured in `config.json` (at `/etc/decant/config.json` by default in the Linux container), and changes take effect after a server restart.

Package clients do not use OIDC directly. After signing in to Decant, a person with the `developer` role or higher creates a personal **pull token** for package clients to use at the gateway, or a personal **API token** for calling the management API.

## Follow the safe setup order

Set up local emergency access before connecting an identity provider, so an administrator can still reach Decant if the provider is unavailable or misconfigured:

1. **Bootstrap the first local Admin and confirm a break-glass Admin.** Complete **bootstrap** (creating the first local Admin with a one-time bootstrap token) using [initial local setup](container.md#set-up-local-access). Immediately mark a local Admin as a **break-glass Admin**—a local emergency administrator account that can still sign in with a password even when local password sign-in is restricted—and confirm that account can sign in, following [mark a break-glass Admin right after bootstrap](hardening.md#mark-a-break-glass-admin-right-after-bootstrap).
2. **Register Decant at your identity provider** using [the requirements below](#register-decant-at-your-identity-provider).
3. **Set the client secret environment variable, update `config.json`, and restart Decant.** Decant refuses to start if the environment variable holding the secret is empty.
4. **Verify discovery and sign in as a test user** to confirm account naming, group import, and role permissions.
5. **Optionally restrict local password sign-in** to break-glass Admins only, after confirming that both provider Admin sign-in and break-glass Admin sign-in work.

## Supported identity providers

Decant supports any OpenID Connect provider that meets the [registration requirements](#register-decant-at-your-identity-provider); it has no provider-specific code. The providers below meet them when set up as shown, according to their published documentation. If yours is not listed, check it against the same requirements.

| Provider | `issuer` | `scopes` | `username_claim` | `roles_claim` | Set at the provider |
| --- | --- | --- | --- | --- | --- |
| [Amazon Cognito](https://docs.aws.amazon.com/cognito/latest/developerguide/user-pool-settings-client-apps.html) | `https://cognito-idp.<region>.amazonaws.com/<user-pool-id>`, or `https://issuer-cognito-idp.…` if your pool uses the updated issuer | None | `cognito:username` | `cognito:groups` | Add a domain to the user pool. Create the app client with a client secret (you cannot add one later), the authorization code grant, and the `openid` scope. Turn off **Store secret in AWS Secrets Manager**: it rotates the secret, and Decant reads the secret only at startup. |
| [Auth0](https://auth0.com/docs/get-started/applications/credentials) | `https://<your-domain>/` | None | `sub` | A namespaced claim, such as `https://decant.example.com/roles` | Set client authentication to **Client Secret (Basic)** and the signature algorithm to `RS256`. Add roles to the ID token with a [post-login Action](https://auth0.com/docs/manage-users/access-control/sample-use-cases-actions-with-authorization); Auth0 restricts the plain names `groups` and `roles`. |
| [Authelia](https://www.authelia.com/integration/openid-connect/openid-connect-1.0-claims/) | `https://<authelia-host>` | `profile`, `groups` | `preferred_username` | `groups` | Give the client a `claims_policy` whose `id_token` list includes `preferred_username` and `groups`. By default they are only in userinfo. |
| [authentik](https://docs.goauthentik.io/add-secure-apps/providers/oauth2/) | `https://<authentik-host>/application/o/<application-slug>/` | `profile` | `preferred_username` | `groups` | Select an RSA signing key; without one, authentik signs with `HS256`. Keep **Include claims in id_token** on. |
| [Dex](https://dexidp.io/docs/configuration/custom-scopes-claims-clients/) | The `issuer` value in Dex's configuration | `profile`, `groups` | `preferred_username` | `groups` | Check that your connector supplies a preferred username and groups; not all do. |
| [GitLab](https://docs.gitlab.com/integration/openid_connect_provider/) | `https://gitlab.com` or your instance's URL | None | `sub` | `groups_direct` | Enable the `openid` scope on the application. `groups_direct` holds full paths of direct memberships only; `groups` is only in userinfo. `sub` is the numeric user ID, used because people can change their GitLab username. |
| [Google](https://developers.google.com/identity/openid-connect/openid-connect) | `https://accounts.google.com` | `email` | `email` | None available | Set the [audience](https://support.google.com/cloud/answer/15549945) to **Internal** to admit only your organization; otherwise use `sub` as `username_claim`. Google sends no groups, so leave out `groups_claim`, `roles_claim`, and `role_map`, then [grant roles in Decant](#manage-provider-accounts-groups-and-roles). With an **Internal** audience you can set `default_role` instead. |
| [Keycloak](https://www.keycloak.org/docs/latest/server_admin/) | `https://<keycloak-host>/realms/<realm>` | `profile` | `preferred_username` | `groups` | Turn on **Client authentication**. Add a **Group Membership** mapper with claim name `groups` and **Add to ID token** on. With **Full group path** on (the default), use `/<group>` in `role_map` and `<id>:/<group>` as the **Scope ID** in policy rules. |
| [Microsoft Entra ID](https://learn.microsoft.com/en-us/entra/identity-platform/v2-protocols-oidc) | `https://login.microsoftonline.com/<tenant-id>/v2.0` | `profile` | `preferred_username`, or `oid` for a value that never changes | `roles` | Use your tenant ID, not `common` or `organizations`. Define [app roles](https://learn.microsoft.com/en-us/entra/identity-platform/howto-add-app-roles-in-apps) and assign people or groups to them. The optional `groups` claim holds object IDs by default and is left out for people in more than 200 groups. |
| [Okta](https://developer.okta.com/docs/guides/customize-tokens-groups-claim/main/) | `https://<your-okta-domain>` | `profile`, `groups` | `preferred_username` | `groups` | Add a `groups` claim filter to the application's ID token, and keep it narrow: Okta refuses the request if more than 100 groups match. These values are for the org authorization server; a custom authorization server has its own issuer and claim settings. |

Where the table shows a group claim in `roles_claim`, you can use the same claim for `groups_claim`.

**Limit who can sign in.** Decant creates an account for everyone the provider lets sign in. If the provider accepts people outside your organization, as GitLab.com, an external Google audience, or any provider with open sign-up can, restrict the application at the provider where possible, and do not set `default_role`: it would give a role to all of them. Decant does not check whether an email address is verified, so use `email` as `username_claim` only where your organization controls the addresses.

**Map roles only from groups you control.** Anyone in a group that `role_map` maps to `admin` becomes a Decant Admin. Use only groups or role values whose names and membership your organization controls.

## Register Decant at your identity provider

Create an OIDC application for Decant in your identity provider's admin console and verify each requirement below.

- **Authorization code flow with Proof Key for Code Exchange (PKCE):** Decant uses the OIDC authorization code flow with PKCE and the `S256` challenge method.
- **Confidential client with a client secret:** Register Decant as a confidential client with a non-empty client secret. Decant authenticates to the provider's token endpoint with HTTP Basic authentication (`client_secret_basic`).
- **Redirect URI:** Register the callback address where the provider sends the browser after sign-in:

    ```text
    <public_url>/api/v1/auth/<id>/callback
    ```

    `<public_url>` is the HTTPS URL where browsers reach the management listener, and `<id>` is the provider identifier you choose in `config.json`. For the example configuration below, the redirect URI is `https://decant.example.com/api/v1/auth/company/callback`. Enable exact or strict redirect URI matching if your provider offers it.

- **Discovery document and exact issuer:** The provider must publish an OIDC discovery document at `<issuer without trailing slash>/.well-known/openid-configuration`. Copy the `"issuer"` field from that document verbatim into Decant's `issuer` setting, including whether or not it ends with a trailing slash.
- **ID token signing with `RS256`:** Decant verifies ID tokens—the signed assertions carrying user attributes—only when signed with `RS256`. The RSA keys must be 2048 to 8192 bits and published at the provider's JSON Web Key Set (JWKS) URL. Decant refuses every other signing algorithm, including `HS256` (shared-secret signing). Some providers default to `HS256` until an administrator selects an RSA signing key, so verify this setting before testing.
- **Claims in the ID token:** Decant reads user attributes (**claims**) only from the ID token; it never calls the provider's userinfo endpoint. Configure your provider so the username claim and any group or role claims you need appear directly in the ID token. Claim names in `config.json` match top-level ID token claims exactly, so Decant cannot read a nested claim such as Keycloak's `realm_access.roles`. Group and role claims must be a string or a list of strings. Scope and claim names differ between providers; see [supported identity providers](#supported-identity-providers).
- **HTTPS endpoints and outbound access:** The `issuer`, authorization, token, and JWKS URLs must all use HTTPS (plain HTTP is allowed only to a loopback IP address for local testing). The Decant server itself—not only users' browsers—must have outbound HTTPS access to the discovery, token, and JWKS URLs. Decant does not follow HTTP redirects on those requests.

## Configure Decant

1. Provide the client secret to the Decant container in an environment variable, such as `DECANT_COMPANY_CLIENT_SECRET`. Do not put the secret value itself in `config.json`.
2. Add the top-level `public_url` and `oidc_providers` keys to your existing `config.json` (this example shows only the keys to add, not a complete configuration file). Take `issuer`, `scopes`, and the claim names from [supported identity providers](#supported-identity-providers) or your provider's documentation:

    ```json
    {
      "public_url": "https://decant.example.com",
      "oidc_providers": [
        {
          "id": "company",
          "issuer": "https://id.example.com/",
          "client_id": "decant",
          "client_secret_env": "DECANT_COMPANY_CLIENT_SECRET",
          "scopes": ["profile"],
          "groups_claim": "groups",
          "roles_claim": "groups",
          "role_map": {
            "decant-developers": "developer",
            "decant-admins": "admin"
          }
        }
      ]
    }
    ```

    For this configuration, register `https://decant.example.com/api/v1/auth/company/callback` as the redirect URI at your provider. To offer multiple providers side by side, add more objects to `oidc_providers`, each with its own unique `id` and `issuer`.

3. Restart Decant so it loads the new configuration. If a field is invalid or the environment variable named by `client_secret_env` is empty, Decant refuses to start and prints an error.

    A provider outage does not stop Decant from starting. Decant runs discovery in the background and retries failures after 1 second, doubling the wait up to 1 minute.

### Provider settings

Set `public_url` at the top level of `config.json` whenever `oidc_providers` is configured. It must be the absolute `http` or `https` URL where browsers reach the management API and web console (such as `https://decant.example.com`), with no user info, query string, or fragment. Always use HTTPS in production because Decant marks its sign-in and session cookies `Secure`, so browsers only send them over HTTPS.

Each entry in `oidc_providers` accepts these fields:

| Field | Required | Default | Meaning |
| --- | --- | --- | --- |
| `id` | Yes | — | 1 to 63 lowercase letters, digits, or hyphens; starts and ends with a letter or digit; unique across providers. Prefixes account and group names, appears in the callback URI, and appears on the sign-in button. |
| `issuer` | Yes | — | Exact `"issuer"` string from the provider's discovery document, trailing slash included. Each provider must use a distinct issuer. |
| `client_id` | Yes | — | Client identifier issued for Decant at the provider. |
| `client_secret_env` | Yes | — | Name of the environment variable holding the client secret, not the secret itself. |
| `scopes` | No | None | Additional OIDC scopes to request alongside `openid`, which Decant always requests. |
| `username_claim` | No | `preferred_username` | ID token claim used to form a person's permanent account name on first sign-in. Choose a claim users cannot edit; see [choose an immutable OpenID Connect username claim](hardening.md#choose-an-immutable-openid-connect-username-claim). |
| `groups_claim` | No | None | ID token claim holding group names (a string or list of strings). Omit if you do not import groups. |
| `roles_claim` | If `role_map` is set | None | ID token claim whose values `role_map` maps to Decant roles (a string or list of strings). May name the same claim as `groups_claim`. |
| `role_map` | No | None | Map from claim value to Decant role, using exact, case-sensitive matches. |
| `default_role` | No | None | Decant role assigned when no value in `roles_claim` matches `role_map`. |
| `max_sign_in_age` | No | `720h` (30 days) | Maximum time since the last provider sign-in that a user's sessions and personal tokens stay usable, written as a Go duration string such as `"720h"` (use `h`, `m`, or `s`, not `d`). |

### Decant roles

Use these role names as values in `role_map` and `default_role`:

| Role | What it allows |
| --- | --- |
| `viewer` | View dashboards. |
| `developer` | Everything in `viewer`, plus create and manage own personal tokens (pull and API tokens), explain own requests, and request policy exceptions. |
| `security_analyst` | Everything in `developer`, plus explain any account's requests, read rules and settings, view local users, and approve, deny, or revoke exceptions. |
| `policy_admin` | Same as `security_analyst` without viewing local users, plus change rules (except `block_hard` rules) and change thresholds. |
| `admin` | Everything, including `block_hard` rules, account management, provider inspection, and local sign-in settings. |

## Verify sign-in and permissions

1. **Check provider discovery.** Request `GET /api/v1/sign-in-options` (no sign-in required) and confirm the response includes `"providers": [{"id": "company", "available": true}]`.

    If `available` is `false`, Decant has not yet read the provider's discovery document and signing keys; a provider can be briefly unavailable right after startup while discovery completes. Check the Decant server logs for `identity: provider discovered`, or `identity: provider unavailable` with the failure detail.

    As an Admin, you can also call `GET /api/v1/providers` to inspect the active provider configuration as Decant loaded it (without client secrets).

2. **Check the sign-in page.** Open the web console over HTTPS. When the provider is available, the sign-in page shows **Continue with company** (using your configured `id`). While discovery is still pending or failing, it shows a disabled **company is unavailable** button.

3. **Sign in as a test user and inspect `/api/v1/me`.** Sign in through the provider, then open `GET /api/v1/me` (for example, `https://decant.example.com/api/v1/me`) in the same browser. Verify that `name`, `roles`, `groups`, and `permissions` match what you expect.

4. **Test permitted and refused actions.** Sign in with a non-admin account to confirm permissions match your mapping. With only the `developer` role, `GET /api/v1/repositories` returns HTTP `200` and `GET /api/v1/rules` returns HTTP `403`.

5. **Review audit events.** The `developer` test account cannot see sign-in events, so sign in with an account that has the `security_analyst`, `policy_admin`, or `admin` role—the roles that grant the `explain_any` permission to view events for all accounts. Open **Audit trail** in the web console or call `GET /api/v1/audit`, and do not filter by account (leave the **Account** filter empty): `user_created` and sign-in events, whether successful or failed, do not store the account in the field that filter checks.

    Confirm that Decant recorded `user_created` on the test user's first sign-in and `sign_in` on each successful sign-in. For failed sign-ins, see [troubleshoot sign-in failures](#troubleshoot-sign-in-failures).

### Optionally restrict local password sign-in

Only after confirming that both a provider Admin sign-in and your local break-glass Admin sign-in work, you can disable passwords for non-break-glass local accounts by calling `PUT /api/v1/local-sign-in` as an Admin, [with an API token](#manage-provider-accounts-groups-and-roles):

```json
{"mode": "break_glass_only"}
```

To allow all local accounts to sign in with passwords again, send `{"mode": "all"}` to `PUT /api/v1/local-sign-in`. If every administrator ever loses access, see [recover administrator access from the host](hardening.md#recover-administrator-access-from-the-host).

## Manage provider accounts, groups, and roles

- **Permanent account names:** On a person's first sign-in through a provider, Decant creates an account named `<id>:<username claim value>` (for example, `company:alex`) and links it to the provider's `(issuer, sub)` pair (`sub` is the provider's subject identifier). The username claim value must be 1 to 255 bytes with no spaces, slashes (`/`), or control characters. Once created, the account name is fixed even if the claim changes later at the provider. Choose a claim end users cannot edit; see [choose an immutable OpenID Connect username claim](hardening.md#choose-an-immutable-openid-connect-username-claim).
- **Groups in policy rules:** Groups from `groups_claim` are stored as `<id>:<group>` (for example, `company:decant-developers`). To scope a policy rule to a provider group in the web console, set **Applies to** to **Group** and **Scope ID** to `company:decant-developers`.
- **How roles combine and refresh:** A user's active roles are the roles manually granted by an Admin in Decant plus the roles mapped from `roles_claim` at their most recent sign-in. Groups and claim-mapped roles update **only when the person signs in again**—removing someone from a group at the provider does not change their Decant groups or mapped roles until their next sign-in.
- **Users with no assigned role:** If no claim value matches `role_map`, `default_role` is unset, and no Admin has manually granted a role, sign-in still succeeds and the web console displays **No role assigned**. To restrict who can sign in at all, limit application access inside your identity provider.
- **Managing accounts through the API:** Provider accounts have no Decant password, cannot be marked as break-glass Admins, do not appear on the **Local users** page in the web console, and cannot be deleted. Manage them as an Admin through the management API, using an API token created under **Personal tokens** and sent as `Authorization: Bearer <token>`:
    - Call `GET /api/v1/users` (without `local=true`) to list all user accounts, including provider accounts. The `roles` list shows only roles an Admin granted in Decant, not roles mapped from provider claims, so a provider user can appear to have no roles; to see effective roles, that person opens `GET /api/v1/me` while signed in.
    - Call `PATCH /api/v1/users/{name}` using the full prefixed name, URL-encoded (such as `PATCH /api/v1/users/company:alex`) to change an account after its first sign-in. Send `{"roles": ["developer"]}` to grant roles; the list replaces all roles granted in Decant and leaves roles mapped from claims alone. Send `{"disabled": true}` to disable the account, or `{"disabled": false}` to re-enable it.
- **Immediate access revocation:** Disabling an account in Decant immediately ends its active sessions and blocks all of its personal pull tokens and API tokens (see [revoke access by disabling or deleting the account](hardening.md#revoke-access-by-disabling-or-deleting-the-account)). Disabling the person only at the identity provider does **not** end existing Decant sessions or personal tokens—they keep working until their lifetimes expire. For immediate cut-off, disable the account in Decant as well.

## Understand session and token lifetimes

- **Web sessions:** A session ends after **1 hour** idle or **12 hours** in total, whichever comes first (or earlier if `max_sign_in_age` is configured to a shorter duration).
- **Personal pull and API tokens:** A provider user's personal tokens stop working once `max_sign_in_age` (default `720h`, or 30 days) has passed since their last sign-in through the provider. Signing in through the provider again makes unexpired tokens work again without needing to reissue them.
- **Provider removal or issuer change:** Removing a provider from `config.json` or changing its `issuer` immediately stops sessions and personal tokens for accounts linked to the old issuer from working.
- **Changing `issuer` while keeping the same `id`:** Decant matches existing accounts by `(issuer, sub)`. If the new `issuer` was configured in Decant before, accounts already linked to that issuer and subject are found again and reused. For anyone with no account linked to the new `(issuer, sub)` pair, Decant treats their next sign-in as a first sign-in. If the new issuer supplies a username whose `<id>:<username>` name is already in use (the usual case when usernames stay the same), sign-in is refused with `name_taken`. If it supplies a different, unused username, Decant creates a separate new account without the old account's Admin-granted roles or tokens.

## Troubleshoot sign-in failures

When a provider callback fails, Decant redirects the browser to `/sign-in?error=<code>` and shows a message in the web console. For details, check the `sign_in_failed` audit event. The server log explains only two codes: `provider_unavailable`, where it shows why discovery failed, and `internal_error`, from v0.24.1. When recorded, a callback's `sign_in_failed` event includes the provider and reason, plus error detail only for `provider_error`, `exchange_failed`, and `invalid_claims`; no event is written for `unknown_provider`, `provider_unavailable`, `rate_limited`, `internal_error`, or a missing or unreadable sign-in cookie (one case of `unknown_state`).

Note that `provider_unavailable` and `unknown_provider` appear in `/sign-in?error=<code>` only when the condition occurs on the callback. If a browser requests `GET /api/v1/auth/<id>/start` before discovery finishes or with an unknown `id`, Decant answers directly with an API error instead of redirecting.

| Error code | Likely cause | What to do |
| --- | --- | --- |
| `unknown_state` | Sign-in was started in a different browser, took more than 10 minutes (the browser then drops the sign-in cookie), or the cookie is missing or unreadable. | Start sign-in again in the same browser and finish within 10 minutes. Check that cookies are enabled and that `public_url` is served over HTTPS, since the sign-in cookie is marked `Secure`. |
| `expired_state` | More than 10 minutes passed between starting sign-in and returning to the callback. | Start sign-in again and finish within 10 minutes. |
| `wrong_provider` | The callback arrived at a different provider `id` than the one that started the sign-in. | Start sign-in again from Decant's sign-in page and verify that each provider's redirect URI uses its own `id`. |
| `provider_error` | The provider returned an error (such as `access_denied`) or no authorization code. | Check the `sign_in_failed` audit event for the provider's error code, then review user assignment, consent, and client settings at the provider. |
| `exchange_failed` | The provider refused the authorization code (including one already used), or the ID token failed verification. | Check the `sign_in_failed` event's error detail for a wrong client secret, a non-`RS256` signing algorithm (such as `HS256`), an `issuer` or audience (`client_id`) mismatch, or clock skew greater than 60 seconds. |
| `invalid_claims` | The `username_claim` is missing or unusable on first sign-in, or `groups_claim` or `roles_claim` is not a string or list of strings. | Check `username_claim`, `groups_claim`, `roles_claim`, and `scopes` in `config.json`, and verify that the provider places those claims in the ID token rather than only the userinfo endpoint. |
| `name_taken` | Another account already holds `<id>:<username>`. | Inspect accounts with `GET /api/v1/users`. Resolve duplicate username claim values or an `issuer` change under an existing `id`. |
| `disabled` | The account is disabled in Decant. | If access should be restored, re-enable it as an Admin with `PATCH /api/v1/users/{name}` and `{"disabled": false}`. |
| `provider_unavailable` | Decant has not finished reading the provider's discovery document and signing keys. | Check `GET /api/v1/sign-in-options` and `identity: provider unavailable` in the logs. Verify outbound HTTPS, no HTTP redirects, exact `issuer` matching, and 2048–8192-bit RSA keys in the JWKS. |
| `unknown_provider` | The provider `id` is not present in `config.json`. | Check the `id` in `config.json` and the callback URI at the provider, then reload the sign-in page if a provider was removed. |
| `rate_limited` | 20 failed sign-ins from one IPv4 address or IPv6 `/64` network within 15 minutes (shared with password sign-in). | Wait for the 15-minute window to reset and review `sign_in_failed` events. Behind a reverse proxy, set `trusted_proxies` (see [configure the reverse proxy](hardening.md#configure-the-reverse-proxy)) so all users do not share the proxy's single IP address. |
| `internal_error` | An unexpected error occurred inside Decant. | Try again. If it repeats, look for `api: provider sign-in failed` in the server log (v0.24.1 or later), and check that Decant's database is healthy and its disk is not full. |
