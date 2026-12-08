# Change Log

## [v2.3.0](https://github.com/auth0/myorganization-js/tree/v2.3.0) (2026-12-08)

[Full Changelog](https://github.com/auth0/myorganization-js/compare/v2.2.0...v2.3.0)

**Added**

- Added `client.organization.delete()` to permanently delete the Organization (`DELETE /`, scope `delete:my_org:organizations`) [\#75](https://github.com/auth0/myorganization-js/pull/75)
- Added `client.organization.domains.update(domain_id, { use_for_organization_discovery })` to update a domain. Only `use_for_organization_discovery` can be changed, and the value must be one of the `allowed_values` from the Organization Template [\#75](https://github.com/auth0/myorganization-js/pull/75)
- Added `client.organization.identityProviders.directoryProvisioning` with `get`, `create`, `update`, `delete`, and `verify` to manage Google Workspace directory provisioning. `update` accepts `synchronize_automatically` to turn periodic automatic synchronization on or off [\#75](https://github.com/auth0/myorganization-js/pull/75)
- Added `client.organization.identityProviders.tests` with `create` and `get` to start an identity provider test and poll for its result [\#75](https://github.com/auth0/myorganization-js/pull/75)
- Added `client.organization.configuration.identityProviderInstructions.get()` and `client.organization.configuration.identityProviderProvisioningInstructions.get()` to retrieve setup instructions for identity providers and user provisioning. Both accept an optional `locale` (defaults to `en`) [\#75](https://github.com/auth0/myorganization-js/pull/75)
- Added `use_for_organization_discovery` on `OrgDomain` and as an optional field on `CreateOrganizationDomainRequestContent`, and `OrgUseForOrganizationDiscoveryConfig` (`default_value`, `allowed_values`) on the Organization Template configuration [\#75](https://github.com/auth0/myorganization-js/pull/75)
- Added `user_attributes` on the `configuration.identityProviders.get()` strategies when a User Attribute Profile is configured [\#75](https://github.com/auth0/myorganization-js/pull/75)

## [v2.2.0](https://github.com/auth0/myorganization-js/tree/v2.2.0) (2026-11-16)

[Full Changelog](https://github.com/auth0/myorganization-js/compare/v2.1.0...v2.2.0)

**Breaking**

- Removed the under-development `client.organizationDetails.delete()` endpoint (`DELETE /`) from the SDK [\#72](https://github.com/auth0/myorganization-js/pull/72)

**Added**

- Added `client.organization.identityProviders.provisioning.scimTokens.get(idp_id, idp_scim_token_id)` to retrieve SCIM token metadata (`GET /identity-providers/{idp_id}/provisioning/scim-tokens/{idp_scim_token_id}`). The token value is never returned [\#72](https://github.com/auth0/myorganization-js/pull/72)
- Added `scopes` on `CreateIdpProvisioningScimTokenRequestContent`, limited to scopes allowed by the connection profile. `token_lifetime` on SCIM token creation now also accepts `null` for a non-expiring token [\#72](https://github.com/auth0/myorganization-js/pull/72)
- Added `identity_provider_association` on `OrgDomain` [\#72](https://github.com/auth0/myorganization-js/pull/72)
- Added `domain_aliases_config` on the `IdentityProvidersConfig` response, typed as `IdentityProvidersConfigDomainAliases` and exposing `domain_verification` [\#72](https://github.com/auth0/myorganization-js/pull/72)
- Added `organization_deletion_behavior` (`allow` or `allow_if_empty`) on the configuration response [\#72](https://github.com/auth0/myorganization-js/pull/72)
- Added `google_workspace` (`sync_users`) to the identity provider provisioning configuration [\#72](https://github.com/auth0/myorganization-js/pull/72)
- Added new OAuth scopes for identity provider tests and related resources, along with types for identity provider tests and the update-domain response [\#72](https://github.com/auth0/myorganization-js/pull/72)
- Request options now accept `additionalBodyParameters`, and the base client options accept `tenantDomain` [\#72](https://github.com/auth0/myorganization-js/pull/72)

**Fixed**

- Removed `id` and `access_level` from the Adfs, GoogleApps, Oidc, Okta, PingFederate, Samlp and Waad identity provider request types [\#72](https://github.com/auth0/myorganization-js/pull/72)

## [v2.1.0](https://github.com/auth0/myorganization-js/tree/v2.1.0) (2026-09-17)

[Full Changelog](https://github.com/auth0/myorganization-js/compare/v2.0.0...v2.1.0)

**Added**

- Added organization member management to the stable package on `client.organization` [\#68](https://github.com/auth0/myorganization-js/pull/68)
    - `members.list()` (paginated) and `members.get(user_id)` for reading members
    - `members.roles.list(user_id)` (paginated), `members.roles.assign(user_id, { role_ids })`, and `members.roles.unassign(user_id, { role_ids })` for member role management
    - `invitations.list()` (paginated), `invitations.create()`, `invitations.get(invitation_id)`, `invitations.delete({ invitations })`, and `invitations.roles.list(invitation_id)` for member invitations
    - `memberships.deleteMemberships({ members })` for removing members from the organization
    - `roles.list()` (paginated) for listing organization roles
    - `userStores.list()` for listing user stores, with `member_access_level` and `is_enabled` filters
- Added SCIM provisioning configuration on identity providers via the optional `provisioning` field, including `on_login` behavior and `scim` token scopes (`get:users`, `post:users`, `patch:users`, `delete:users`, `put:users`) [\#68](https://github.com/auth0/myorganization-js/pull/68)
- Added `OrganizationMemberAccessLevelEnum` along with the `access_level` field on organization members and the `member_access_level` field on user stores [\#68](https://github.com/auth0/myorganization-js/pull/68)
- Added the `UserStore` type and member invitation types, including `MemberInvitation` and `CreateMemberInvitationInvitee`, plus the request and response content for creating, listing, and deleting invitations [\#68](https://github.com/auth0/myorganization-js/pull/68)

## [v2.0.0](https://github.com/auth0/myorganization-js/tree/v2.0.0) (2026-08-26)

[Full Changelog](https://github.com/auth0/myorganization-js/compare/v1.1.1...v2.0.0)

**Breaking**

- Member management moved to the beta channel (`@auth0/myorganization-js@beta`) and is removed from the stable package: `organization.members` (`list`, `get`), `organization.members.roles` (`list`, `assign`, `unassign`), `organization.invitations` (`list`, `create`, `get`, `delete`), `organization.memberships` (`deleteMemberships`), and `organization.roles` (`list`), along with their types [\#58](https://github.com/auth0/myorganization-js/pull/58)
- Renamed `organization.domains.identityProviders.get(domain_id)` to `organization.domains.identityProviders.list(domain_id)`, now returning `ListDomainIdentityProvidersResponseContent` [\#58](https://github.com/auth0/myorganization-js/pull/58)
- Identity provider response `options` and `attributes` are now optional on the affected `Idp*Response` types, so they may be `undefined` [\#58](https://github.com/auth0/myorganization-js/pull/58)
- Corrected the SAML and ADFS identity provider request types: on `IdpSamlpOptionsRequest` the certificate field is renamed from `cert` to `signingCert` on both variants, and `metadataUrl` + `signSAMLRequest` (metadata variant) and `signInEndpoint` + `signingCert` + `signSAMLRequest` (manual variant) are now required; on `IdpAdfsOptionsRequest` the `fedMetadataXml` variant now requires `fedMetadataXml` [\#58](https://github.com/auth0/myorganization-js/pull/58)

**Added**

- `organization.identityProviders.list()` now accepts an optional request object for filtering; existing no-argument calls continue to work [\#58](https://github.com/auth0/myorganization-js/pull/58)
- New OAuth scopes `read:my_org:user_stores` and `delete:my_org:organizations` [\#58](https://github.com/auth0/myorganization-js/pull/58)
- Cross-app access and third-party client access support on identity providers, including the `use_for_third_party_client_access` and `cross_app_access_resource_app` fields [\#58](https://github.com/auth0/myorganization-js/pull/58)

See the [migration guide](https://github.com/auth0/myorganization-js/blob/main/MIGRATION.md) for upgrade steps.

## [v1.1.1](https://github.com/auth0/myorganization-js/tree/v1.1.1) (2026-08-27)

[Full Changelog](https://github.com/auth0/myorganization-js/compare/v1.1.0...v1.1.1)

**Deprecated**

- Deprecated `organization.invitations.delete`; the underlying `DELETE /member-invitations/{invitation_id}` endpoint is being decommissioned and will be replaced by `POST /delete-member-invitations` [\#55](https://github.com/auth0/myorganization-js/pull/55)
- Deprecated `organization.members.roles.unassign`; the underlying `DELETE /members/{user_id}/roles` endpoint is being decommissioned and will be replaced by `POST /members/{user_id}/unassign-roles` [\#55](https://github.com/auth0/myorganization-js/pull/55)

## [v1.1.0](https://github.com/auth0/myorganization-js/tree/v1.1.0) (2026-06-16)

[Full Changelog](https://github.com/auth0/myorganization-js/compare/v1.0.1...v1.1.0)

**Added**

- Added organization member management on `client.organization` [\#52](https://github.com/auth0/myorganization-js/pull/52)
    - `members.list()` (paginated) and `members.get(user_id)` for reading members
    - `members.roles.list(user_id)` (paginated), `members.roles.assign(user_id, { role_ids })`, and `members.roles.unassign(user_id, { role_ids })` for member role management
    - `memberships.deleteMemberships({ members })` for removing members from the organization
    - `invitations.list()` (paginated), `invitations.create()`, `invitations.get(invitation_id)`, and `invitations.delete(invitation_id)` for member invitations
    - `roles.list()` (paginated) for listing organization roles
- Added new types: `CreateMemberInvitationInvitee`, `CreateMemberInvitationResponseContent`, `GetOrganizationMemberRolesResponseContent`, `ListMembersInvitationsResponseContent`, `ListOrganizationMembersResponseContent`, `ListRolesResponseContent`, `OrganizationMemberRolesChangeRequestContent`, and `OrgMemberId` [\#52](https://github.com/auth0/myorganization-js/pull/52)

## [v1.0.1](https://github.com/auth0/myorganization-js/tree/v1.0.1) (2026-05-15)

[Full Changelog](https://github.com/auth0/myorganization-js/compare/v1.0.0...v1.0.1)

**Fixed**

- Updated `BearerAuthProvider` to use `EndpointSupplier` instead of plain `Supplier`, enabling scope-aware token resolution by passing endpoint metadata through to token functions [\#48](https://github.com/auth0/myorganization-js/pull/48)
- Added `AUTH_SCHEME`, `AUTH_CONFIG_ERROR_MESSAGE` constants, and `createInstance` factory method to `BearerAuthProvider` [\#48](https://github.com/auth0/myorganization-js/pull/48)
- Changed `canCreate` to accept `Partial<Options>` for safer null checks [\#48](https://github.com/auth0/myorganization-js/pull/48)

## [v1.0.0](https://github.com/auth0/myorganization-js/tree/v1.0.0) (2026-04-09)

[Full Changelog](https://github.com/auth0/myorganization-js/compare/v1.0.0-beta.6...v1.0.0)

Early Access (EA) release of the Auth0 MyOrganization JavaScript/TypeScript SDK.

**API Surface**

- Organization details management (read and update)
- Domain management with verification workflows
- Identity provider configuration and attribute mapping
- Identity provider provisioning with SCIM token management
- Organization configuration (branding, metadata, enabled features)

**Key Features**

- Token supplier pattern for dynamic, scoped token retrieval
- Custom fetcher support for advanced authentication scenarios (e.g., DPoP)
- Configurable logging with automatic redaction of sensitive headers
- Cursor-based pagination for list endpoints
- Passthrough `fetch()` method for endpoints not yet supported by the SDK
- Built-in retry logic, error handling with `cause` property, and telemetry headers
- Full TypeScript type coverage

**Platform Support**

- Node.js >= 20
- Browser environments
- Dual package format (CommonJS and ESM)

**Changed**

- Updated `typescript-eslint` from 8.58.0 to 8.58.1 [\#44](https://github.com/auth0/myorganization-js/pull/44)
- Updated `@napi-rs/wasm-runtime` from 1.1.2 to 1.1.3 [\#44](https://github.com/auth0/myorganization-js/pull/44)

## [v1.0.0-beta.6](https://github.com/auth0/myorganization-js/tree/v1.0.0-beta.6) (2026-04-06)

**Breaking**

- chore!: bump minimum Node.js version from 18 to 20 [\#40](https://github.com/auth0/myorganization-js/pull/40) ([fern-api[bot]](https://github.com/apps/fern-api))
    - Bumped `engines.node` requirement from `>=18.0.0` to `>=20.0.0`
    - Updated `@types/node` from `^18.19.70` to `^22.0.0`

**Added**

- Added `fetch()` passthrough method on the base client for making requests to endpoints not yet supported, using the configured auth, retry, logging, and headers [\#38](https://github.com/auth0/myorganization-js/pull/38) ([fern-api[bot]](https://github.com/apps/fern-api))
- Added `cause` property to `MyOrganizationError` and `MyOrganizationTimeoutError`, preserving the original error through the error handling chain [\#38](https://github.com/auth0/myorganization-js/pull/38) ([fern-api[bot]](https://github.com/apps/fern-api))

**Changed**

- Removed `CustomPager` in favor of the existing `Page` class for pagination [\#38](https://github.com/auth0/myorganization-js/pull/38)
- Updated `BinaryResponse.bytes()` return type from `ReturnType<Response["bytes"]>` to `Promise<Uint8Array>` for broader runtime compatibility [\#38](https://github.com/auth0/myorganization-js/pull/38)
- Updated `@auth0/auth0-auth-js` from 1.5.0 to 1.6.0 [\#37](https://github.com/auth0/myorganization-js/pull/37)
- Bumped dev dependencies: vitest v3 to v4, TypeScript 5.7 to 5.9, prettier 3.7 to 3.8, webpack 5.97 to 5.105, pnpm 10.20 to 10.33 [\#38](https://github.com/auth0/myorganization-js/pull/38)

## [v1.0.0-beta.5](https://github.com/auth0/myorganization-js/tree/v1.0.0-beta.5) (2026-03-23)

**Breaking**

- chore!: regenerate SDK with pagination support for domains list [\#34](https://github.com/auth0/myorganization-js/pull/34) ([fern-api[bot]](https://github.com/apps/fern-api))
    - Changed `organization.domains.list()` return type from `HttpResponsePromise` to `Promise<Page>` with cursor-based pagination (`from`/`take` parameters)
    - Added new `core/pagination` module with `Page` and `CustomPager` classes
    - Added `BadRequestError` (400) handling to the domains list endpoint
- chore!: regenerate SDK with member type changes and scope updates [\#35](https://github.com/auth0/myorganization-js/pull/35) ([fern-api[bot]](https://github.com/apps/fern-api))
    - Removed `google-sync` provisioning method from `IdpProvisioningMethodEnum` and `IdentityProvidersConfigProvisioningMethodsEnum` (affects identity providers configuration client)
    - Renamed `OrgMemberId` type to `OrgMemberIdReadOnly`
    - Removed `is_guest` field from `OrgMember`
    - Removed `CreateMemberInvitationResponseContent` type
    - Made `BaseUserAttributeMapItem.user_attribute` optional
    - Changed `MemberInvitation.roles` type from `string[]` to `OrgMemberRoleId[]`

**Added**

- Added new OAuth scope `delete:my_org:memberships` (deletes membership without deleting underlying users)
- Added DPoP examples for vanilla and React SPAs [\#29](https://github.com/auth0/myorganization-js/pull/29)

**Changed**

- Updated `delete:my_org:members` scope description to clarify it deletes underlying users
- Updated `jose` from 6.2.1 to 6.2.2
- Bumped `typedoc`, `ts-api-utils`, `yaml`, and other dev dependencies

## [v1.0.0-beta.4](https://github.com/auth0/myorganization-js/tree/v1.0.0-beta.4) (2026-03-18)

**Added**

- feat: upgrade Fern SDK with logging, auth refactor, and new OAuth scopes [\#21](https://github.com/auth0/myorganization-js/pull/21) ([fern-api[bot]](https://github.com/apps/fern-api))
    - Added configurable `core.logging` module with automatic redaction of sensitive headers
    - Added `BearerAuthProvider` pattern replacing direct `token` option
    - Added new OAuth scopes: `create:my_org:client_grants`, `create:my_org:clients`, `read:my_org:clients`, `delete:my_org:clients`
    - Added `BodyIsNullError` type and `Accept` header auto-set based on `responseType`
- chore: regenerate SDK with API definition updates and core fetcher improvements [\#27](https://github.com/auth0/myorganization-js/pull/27) ([fern-api[bot]](https://github.com/apps/fern-api))
    - Split `OrgDetails` into `OrgDetails` (write) and `OrgDetailsRead` (read)
    - Added `cache: "no-store"` for streaming/SSE requests with Cloudflare Workers compatibility
    - Refactored Node.js runtime detection to avoid bundler warnings
- chore: regenerate SDK with updated API definitions and type changes [\#30](https://github.com/auth0/myorganization-js/pull/30) ([fern-api[bot]](https://github.com/apps/fern-api))
    - Renamed `google-apps` strategy key to `googleapps` in `IdentityProvidersConfigStrategyOverride`
    - Renamed `logout` feature to `universal_logout` in `IdentityProvidersConfigEnabledFeaturesEnum`
    - Removed `domain_aliases_config` field from `IdentityProvidersConfig`
    - Made several fields optional in `MemberInvitation` type
- Add framework documentation and examples for MyOrganization SDK [\#19](https://github.com/auth0/myorganization-js/pull/19)

**Fixed**

- fix: delegate custom fetcher to core.fetcher for proper request handling [\#25](https://github.com/auth0/myorganization-js/pull/25)
- fix: resolve header loss and duplicate auth in custom fetcher mode [\#28](https://github.com/auth0/myorganization-js/pull/28)

**Changed**

- Updated license to Apache-2.0 and added NOTICE file [\#20](https://github.com/auth0/myorganization-js/pull/20)
- Updated `@auth0/auth0-auth-js` from 1.3.0 to 1.5.0
- Updated `jose` from 6.1.3 to 6.2.1
- Bumped `lint-staged`, `typescript-eslint`, `eslint`, `webpack`, and other dev dependencies

## [v1.0.0-beta.3](https://github.com/auth0/myorganization-js/tree/v1.0.0-beta.3) (2025-12-22)

**Added**

- feat: Add attribute mapping endpoints for Identity Providers and Provisioning [\#17](https://github.com/auth0/myorganization-js/pull/17) ([fern-api[bot]](https://github.com/apps/fern-api))
    - Added `updateAttributes` endpoint for Identity Providers to refresh attribute mappings with admin-defined defaults
    - Added `updateAttributes` endpoint for Identity Provider Provisioning configurations
    - Added new attribute mapping types: `IdpUserAttributeMapItem`, `BaseUserAttributeMapItem`, `IdpProvisioningUserAttributeMapItem`
    - Enhanced Identity Provider and Provisioning responses to include attribute mapping information

**Changed**

- Updated `@auth0/auth0-auth-js` from 1.2.0 to 1.3.0
- Updated ESLint from 9.39.1 to 9.39.2
- Updated `typescript-eslint` from 8.48.0 to 8.50.0
- Updated TypeDoc from 0.28.14 to 0.28.15
- Updated various other dev dependencies to their latest versions

## [v1.0.0-beta.2](https://github.com/auth0/myorganization-js/tree/v1.0.0-beta.2) (2025-11-28)

**Added**

- chore(deps): update dependencies and API types [\#10](https://github.com/auth0/myorganization-js/pull/10) ([fern-api[bot]](https://github.com/apps/fern-api))

## [v1.0.0-beta.1](https://github.com/auth0/myorganization-js/tree/v1.0.0-beta.1) (2025-11-10)

[Full Changelog](https://github.com/auth0/myorganization-js/compare/v1.0.0-beta.0...v1.0.0-beta.1)

**Changed**

- Updated `jose` dependency from `6.1.0` to `6.1.1`
- Removed `members` and `invitations` resources from organization API client
- Removed request interface definitions: `ListOrganizationMembersRequestParameters`, `DeleteOrganizationMemberRequestParameters`, `CreateMemberInvitationRequestContent`, and `AssignOrganizationMemberRoleRequestContent`

**Fixed**

- Improved error handling for identity provider operations with HTTP 409 Conflict support

## [v1.0.0-beta.0](https://github.com/auth0/myorganization-js/tree/v1.0.0-beta.0) (2025-11-07)

**Initial beta release of Auth0 MyOrganization JavaScript SDK**

### Features

- Complete MyOrganization API client implementation
- TypeScript support with full type coverage
- Token supplier pattern for dynamic authentication
- Support for custom fetcher implementations
- Built-in telemetry and error handling
- Dual package support (CommonJS and ESM)
- Comprehensive API documentation
- Browser and Node.js compatibility (>=18.0.0)

### API Support

- Organization management and details
- Member management (add, remove, update)
- Role assignment and management
- Domain management (create, verify, delete)
- Identity Provider (IdP) integration
- Member invitations
- SCIM provisioning tokens
- Organization verification

### Developer Experience

- Flexible authentication patterns (token-based and token supplier)
- Strong TypeScript types for all API operations
- Built-in retry logic and error handling
- Automatic Auth0-Client telemetry headers
- Custom error types for better error handling
- Comprehensive reference documentation

[Full Changelog](https://github.com/auth0/myorganization-js/commits/v1.0.0-beta.0)
