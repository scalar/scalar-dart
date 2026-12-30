# Scalar Dart API

Complete reference of every operation, grouped by resource. See [the README](./README.md) for usage and configuration.

## Contents

- [`Registry`](#registry)
  - [List all API Documents](#list-all-api-documents)
  - [List API Documents in a namespace](#list-api-documents-in-a-namespace)
  - [Create API Document](#create-api-document)
  - [Update API Document metadata](#update-api-document-metadata)
  - [Delete API Document](#delete-api-document)
  - [Get API Document](#get-api-document)
  - [Update API Document version](#update-api-document-version)
  - [Delete API Document version](#delete-api-document-version)
  - [Get API Document version metadata](#get-api-document-version-metadata)
  - [Create API Document version](#create-api-document-version)
  - [Add access group](#add-access-group)
  - [Remove access group](#remove-access-group)
- [`Schemas`](#schemas)
  - [List all shared components](#list-all-shared-components)
  - [Create a shared component](#create-a-shared-component)
  - [Update shared component metadata](#update-shared-component-metadata)
  - [Delete a shared component](#delete-a-shared-component)
  - [`Schemas Version`](#schemas-version)
    - [Get a shared component document](#get-a-shared-component-document)
    - [Delete a shared component version](#delete-a-shared-component-version)
    - [Create a shared component version](#create-a-shared-component-version)
  - [`Schemas AccessGroup`](#schemas-accessgroup)
    - [Add shared component access group](#add-shared-component-access-group)
    - [Remove shared component access group](#remove-shared-component-access-group)
- [`LoginPortals`](#loginportals)
  - [Get a login portal](#get-a-login-portal)
  - [Update portal metadata](#update-portal-metadata)
  - [Delete a login portal](#delete-a-login-portal)
  - [Create a portal](#create-a-portal)
  - [List all portals](#list-all-portals)
- [`AccessGroups`](#accessgroups)
  - [Create an access group](#create-an-access-group)
  - [Get an access group](#get-an-access-group)
  - [Update an access group](#update-an-access-group)
  - [Delete an access group](#delete-an-access-group)
  - [`AccessGroups Domains`](#accessgroups-domains)
    - [Add an allowed email domain](#add-an-allowed-email-domain)
    - [Remove an allowed email domain](#remove-an-allowed-email-domain)
- [`Rules`](#rules)
  - [List all rules](#list-all-rules)
  - [Create a rule](#create-a-rule)
  - [Update rule metadata](#update-rule-metadata)
  - [Delete a rule](#delete-a-rule)
  - [Get a rule](#get-a-rule)
  - [Add rule access group](#add-rule-access-group)
  - [Remove rule access group](#remove-rule-access-group)
- [`Themes`](#themes)
  - [List all themes](#list-all-themes)
  - [Create a theme](#create-a-theme)
  - [Update theme metadata](#update-theme-metadata)
  - [Update theme document](#update-theme-document)
  - [Delete a theme](#delete-a-theme)
  - [Get a theme](#get-a-theme)
- [`Teams`](#teams)
  - [List teams](#list-teams)
  - [`Teams Members`](#teams-members)
    - [List team members](#list-team-members)
    - [Change a member role](#change-a-member-role)
    - [Remove a member](#remove-a-member)
  - [`Teams Invites`](#teams-invites)
    - [Invite a member](#invite-a-member)
    - [Resend an invite](#resend-an-invite)
    - [Cancel an invite](#cancel-an-invite)
- [`ScalarDocs`](#scalardocs)
  - [List all projects](#list-all-projects)
  - [Create a project](#create-a-project)
  - [Publish a project](#publish-a-project)
  - [List all docs projects](#list-all-docs-projects)
  - [Create a docs project](#create-a-docs-project)
  - [Get a docs project](#get-a-docs-project)
  - [Update a docs project](#update-a-docs-project)
  - [Delete a docs project](#delete-a-docs-project)
  - [Publish a docs project](#publish-a-docs-project)
  - [Read the site config](#read-the-site-config)
  - [Write the site config](#write-the-site-config)
  - [Get the site domains](#get-the-site-domains)
  - [Check domain DNS](#check-domain-dns)
- [`Namespaces`](#namespaces)
  - [List namespaces](#list-namespaces)
- [`Authentication`](#authentication)
  - [Exchange token](#exchange-token)
  - [Get current user](#get-current-user)
- [`Sdks`](#sdks)
  - [List all SDKs](#list-all-sdks)
  - [Create an SDK](#create-an-sdk)
  - [Get an SDK](#get-an-sdk)
  - [Update an SDK](#update-an-sdk)
  - [Delete an SDK](#delete-an-sdk)
  - [Build an SDK](#build-an-sdk)
  - [`Sdks Versions`](#sdks-versions)
    - [Create an SDK version](#create-an-sdk-version)
    - [Delete an SDK version](#delete-an-sdk-version)
  - [`Sdks Repositories`](#sdks-repositories)
    - [Link a repository](#link-a-repository)
    - [Unlink a repository](#unlink-a-repository)
    - [Update publishing settings](#update-publishing-settings)
- [`Mcp`](#mcp)
  - [`Mcp Servers`](#mcp-servers)
    - [List all MCP servers](#list-all-mcp-servers)
    - [Create an MCP server](#create-an-mcp-server)

## Setup

```dart
import 'package:scalar_dart/scalar_dart.dart';

final client = ScalarClient.fromEnvironment();
```

## `Registry`

Registry

### List all API Documents

List all API documents across every namespace the caller can access.

| Direction | Type |
| --- | --- |
| Model | [`ApiDocument`](./lib/src/models/registry/api_document.dart) |

```dart
final response = await client.registry.listAllApiDocuments();
print(response);
```

### List API Documents in a namespace

List API documents in a namespace.

| Direction | Type |
| --- | --- |
| Model | [`ApiDocument`](./lib/src/models/registry/api_document.dart) |

```dart
final response = await client.registry.listApiDocuments('acme');
print(response);
```

### Create API Document

Create an API document.

| Direction | Type |
| --- | --- |
| Response | [`RegistryCreateApiDocumentResponse`](./lib/src/models/registry/registry_create_api_document_response.dart) |

```dart
final registryCreateApiDocumentResponse = await client.registry.createApiDocument(
  'acme',
  title: 'Acme API',
  version: '1.2.0',
  slug: 'acme-api',
  document:
      '{"openapi":"3.1.0","info":{"title":"Acme API","version":"1.2.0"},"paths":{}}',
);
print(registryCreateApiDocumentResponse);
```

### Update API Document metadata

Update metadata for an API document.

```dart
final response = await client.registry.updateApiDocument(
  'acme-api',
  namespace: 'acme',
);
print(response);
```

### Delete API Document

Delete an API document and all versions.

```dart
final response = await client.registry.deleteApiDocument(
  'acme-api',
  namespace: 'acme',
);
print(response);
```

### Get API Document

Get a specific API document version.

```dart
final text = await client.registry.retrieveApiDocumentVersion(
  '1.2.0',
  namespace: 'acme',
  slug: 'acme-api',
);
print(text);
```

### Update API Document version

Update the registry file content for an API document version.

| Direction | Type |
| --- | --- |
| Response | [`RegistryUpdateApiDocumentVersionResponse`](./lib/src/models/registry/registry_update_api_document_version_response.dart) |

```dart
final registryUpdateApiDocumentVersionResponse = await client.registry
    .updateApiDocumentVersion(
      '1.2.0',
      namespace: 'acme',
      slug: 'acme-api',
      document:
          '{"openapi":"3.1.0","info":{"title":"Acme API","version":"1.2.0"},"paths":{}}',
    );
print(registryUpdateApiDocumentVersionResponse);
```

### Delete API Document version

Delete a specific API document version.

```dart
final response = await client.registry.deleteApiDocumentVersion(
  '1.2.0',
  namespace: 'acme',
  slug: 'acme-api',
);
print(response);
```

### Get API Document version metadata

Get metadata (uid, content shas, version sha, tags) for a specific API document version.

| Direction | Type |
| --- | --- |
| Response | [`ManagedDocVersion`](./lib/src/models/managed_doc_version.dart) |

```dart
final managedDocVersion = await client.registry
    .listApiDocumentVersionMetadata(
      '1.2.0',
      namespace: 'acme',
      slug: 'acme-api',
    );
print(managedDocVersion);
```

### Create API Document version

Create a new API document version.

| Direction | Type |
| --- | --- |
| Response | [`ManagedDocVersion`](./lib/src/models/managed_doc_version.dart) |

```dart
final managedDocVersion = await client.registry.createApiDocumentVersion(
  'acme-api',
  namespace: 'acme',
  version: '1.2.0',
  document:
      '{"openapi":"3.1.0","info":{"title":"Acme API","version":"1.2.0"},"paths":{}}',
);
print(managedDocVersion);
```

### Add access group

Add an access group to an API document.

```dart
final response = await client.registry.createApiDocumentAccessGroup(
  'acme-api',
  namespace: 'acme',
  accessGroupSlug: 'acme-api',
);
print(response);
```

### Remove access group

Remove an access group from an API document.

```dart
final response = await client.registry.deleteApiDocumentAccessGroup(
  'acme-api',
  namespace: 'acme',
  accessGroupSlug: 'acme-api',
);
print(response);
```

## `Schemas`

Schemas

### List all shared components

List schemas in a namespace.

| Direction | Type |
| --- | --- |
| Model | [`Schema`](./lib/src/models/schemas/schema.dart) |

```dart
final response = await client.schemas.list('acme');
print(response);
```

### Create a shared component

Create a schema in a namespace.

| Direction | Type |
| --- | --- |
| Response | [`Uid`](./lib/src/models/uid.dart) |

```dart
final uid = await client.schemas.create(
  'acme',
  title: 'Customer',
  version: '1.2.0',
  slug: 'customer',
  document:
      '{"type":"object","properties":{"name":{"type":"string","examples":["Acme"]}}}',
);
print(uid);
```

### Update shared component metadata

Update schema metadata.

```dart
final response = await client.schemas.update('customer', namespace: 'acme');
print(response);
```

### Delete a shared component

Delete a schema and all related versions.

```dart
final response = await client.schemas.delete('customer', namespace: 'acme');
print(response);
```

### `Schemas Version`

Schemas

#### Get a shared component document

Get a specific schema version document.

```dart
final text = await client.schemas.version.retrieve(
  '1.2.0',
  namespace: 'acme',
  slug: 'customer',
);
print(text);
```

#### Delete a shared component version

Delete a schema version.

```dart
final response = await client.schemas.version.delete(
  '1.2.0',
  namespace: 'acme',
  slug: 'customer',
);
print(response);
```

#### Create a shared component version

Create a schema version.

| Direction | Type |
| --- | --- |
| Response | [`SchemaVersionCreateResponse`](./lib/src/models/schemas/version/schema_version_create_response.dart) |

```dart
final schemaVersionCreateResponse = await client.schemas.version.create(
  'customer',
  namespace: 'acme',
  version: '1.2.0',
  document:
      '{"type":"object","properties":{"name":{"type":"string","examples":["Acme"]}}}',
);
print(schemaVersionCreateResponse);
```

### `Schemas AccessGroup`

Schemas

#### Add shared component access group

Add an access group to a schema.

```dart
final response = await client.schemas.accessGroup.create(
  'customer',
  namespace: 'acme',
  accessGroupSlug: 'acme-api',
);
print(response);
```

#### Remove shared component access group

Remove an access group from a schema.

```dart
final response = await client.schemas.accessGroup.delete(
  'customer',
  namespace: 'acme',
  accessGroupSlug: 'acme-api',
);
print(response);
```

## `LoginPortals`

Login Portals

### Get a login portal

Get a login portal by slug.

| Direction | Type |
| --- | --- |
| Response | [`LoginPortalRetrieveResponse`](./lib/src/models/login_portals/login_portal_retrieve_response.dart) |

```dart
final loginPortalRetrieveResponse = await client.loginPortals.retrieve(
  'acme-login',
);
print(loginPortalRetrieveResponse);
```

### Update portal metadata

Update metadata for a login portal.

```dart
final response = await client.loginPortals.update('acme-login');
print(response);
```

### Delete a login portal

Delete a login portal.

```dart
final response = await client.loginPortals.delete('acme-login');
print(response);
```

### Create a portal

Create a login portal for the current team.

| Direction | Type |
| --- | --- |
| Response | [`Uid`](./lib/src/models/uid.dart) |

```dart
final uid = await client.loginPortals.create(
  title: 'Acme Private Documentation',
  slug: 'acme-login',
  email: LoginPortalEmailParam(
    logo: '',
    logoSize: '100',
    buttonText: 'Login',
    message: 'Click to access private documentation hosted by scalar.com',
    title: 'Private Docs',
    mainColor: '#2a2f45',
    mainBackground: '#f6f6f6',
    cardColor: '#2a2f45',
    cardBackground: '#fff',
    buttonColor: '#fff',
    buttonBackground: '#0f0f0f',
  ),
  page: LoginPortalPageParam(
    title: 'Scalar Private Docs',
    description: 'Login to access your documentation',
    head: '',
    script: '',
    theme: '',
    companyName: '',
    logo: '',
    logoUrl: '',
    favicon: '',
    termsLink: '',
    privacyLink: '',
    formTitle: 'Scalar Private Docs',
    formDescription: 'Login to access your documentation',
    formImage: '',
  ),
);
print(uid);
```

### List all portals

List all login portals for the current team.

| Direction | Type |
| --- | --- |
| Model | [`LoginPortal`](./lib/src/models/login_portals/login_portal.dart) |

```dart
final response = await client.loginPortals.list();
print(response);
```

## `AccessGroups`

Access Groups

### Create an access group

Create a group for the current team. Requires docs edit permission and the access groups billing feature. Domains are exact email domains, without wildcards or implicit subdomain matching.

| Direction | Type |
| --- | --- |
| Response | [`AccessGroupCreateResponse`](./lib/src/models/access_groups/access_group_create_response.dart) |

```dart
final accessGroupCreateResponse = await client.accessGroups.create();
print(accessGroupCreateResponse);
```

### Get an access group

Get a group and its email and domain allowlists by slug.

| Direction | Type |
| --- | --- |
| Response | [`AccessGroupRetrieveResponse`](./lib/src/models/access_groups/access_group_retrieve_response.dart) |

```dart
final accessGroupRetrieveResponse = await client.accessGroups.retrieve(
  'acme-api',
);
print(accessGroupRetrieveResponse);
```

### Update an access group

Update group metadata. Requires docs edit permission. After changing the slug, use the new slug in subsequent requests.

```dart
final response = await client.accessGroups.update('acme-api');
print(response);
```

### Delete an access group

Delete a group and remove its project assignments. Requires docs edit permission.

```dart
final response = await client.accessGroups.delete('acme-api');
print(response);
```

### `AccessGroups Domains`

Access Groups

#### Add an allowed email domain

Allow an exact email domain in a group. Requires docs edit permission. A group supports up to 1000 domains.

```dart
final response = await client.accessGroups.domains.create(
  'acme-api',
  domain: 'example.com',
);
print(response);
```

#### Remove an allowed email domain

Remove an exact email domain from a group. Requires docs edit permission. Other allowed domains and emails are preserved.

```dart
final response = await client.accessGroups.domains.delete(
  'acme-api',
  domain: 'example.com',
);
print(response);
```

## `Rules`

Rules

### List all rules

List all rulesets in a namespace.

| Direction | Type |
| --- | --- |
| Model | [`Rule`](./lib/src/models/rules/rule.dart) |

```dart
final response = await client.rules.listRulesets('acme');
print(response);
```

### Create a rule

Create a rule in a namespace.

| Direction | Type |
| --- | --- |
| Response | [`Uid`](./lib/src/models/uid.dart) |

```dart
final uid = await client.rules.createRuleset(
  'acme',
  title: 'Acme API Rules',
  slug: 'acme-rules',
  document: 'extends: ["spectral:oas"]\nrules:\n  info-contact: warn\n',
);
print(uid);
```

### Update rule metadata

Update rule metadata by slug.

```dart
final response = await client.rules.updateRuleset(
  'acme-rules',
  namespace: 'acme',
);
print(response);
```

### Delete a rule

Delete a rule by slug.

```dart
final response = await client.rules.deleteRuleset(
  'acme-rules',
  namespace: 'acme',
);
print(response);
```

### Get a rule

Get a rule document by slug.

```dart
final text = await client.rules.retrieveRulesetDocument(
  'acme-rules',
  namespace: 'acme',
);
print(text);
```

### Add rule access group

Grant an access group to a rule.

```dart
final response = await client.rules.createRulesetAccessGroup(
  'acme-rules',
  namespace: 'acme',
  accessGroupSlug: 'acme-api',
);
print(response);
```

### Remove rule access group

Remove an access group from a rule.

```dart
final response = await client.rules.deleteRulesetAccessGroup(
  'acme-rules',
  namespace: 'acme',
  accessGroupSlug: 'acme-api',
);
print(response);
```

## `Themes`

Themes

### List all themes

List all team themes.

| Direction | Type |
| --- | --- |
| Model | [`Theme`](./lib/src/models/themes/theme.dart) |

```dart
final response = await client.themes.list();
print(response);
```

### Create a theme

Create a team theme.

| Direction | Type |
| --- | --- |
| Response | [`Uid`](./lib/src/models/uid.dart) |

```dart
final uid = await client.themes.create(
  name: 'Acme Theme',
  slug: 'acme-theme',
  document: ':root { --scalar-color-1: #1f2937; }',
);
print(uid);
```

### Update theme metadata

Update theme metadata.

```dart
final response = await client.themes.update('acme-theme');
print(response);
```

### Update theme document

Replace the theme document.

```dart
final response = await client.themes.replaceDocument(
  'acme-theme',
  document: ':root { --scalar-color-1: #1f2937; }',
);
print(response);
```

### Delete a theme

Delete a theme by slug.

```dart
final response = await client.themes.delete('acme-theme');
print(response);
```

### Get a theme

Get the theme document by slug.

```dart
final text = await client.themes.retrieve('acme-theme');
print(text);
```

## `Teams`

Teams

### List teams

List all available teams

| Direction | Type |
| --- | --- |
| Model | [`Team`](./lib/src/models/teams/team.dart) |

```dart
final response = await client.teams.list();
print(response);
```

### `Teams Members`

Teams

#### List team members

List the members of the current team, along with the invites still outstanding.

| Direction | Type |
| --- | --- |
| Response | [`TeamMemberListResponse`](./lib/src/models/teams/members/team_member_list_response.dart) |

```dart
final teamMemberListResponse = await client.teams.members.list();
print(teamMemberListResponse);
```

#### Change a member role

Change what a member of the current team is allowed to do.

```dart
final response = await client.teams.members.update(
  'UakgbKJ5m9gl0JDMbcJqL',
  role: Role.owner,
);
print(response);
```

#### Remove a member

Remove someone from the current team.

```dart
final response = await client.teams.members.delete('UakgbKJ5m9gl0JDMbcJqL');
print(response);
```

### `Teams Invites`

Teams

#### Invite a member

Invite someone to the current team by email.

```dart
final response = await client.teams.invites.member(
  email: 'alex@example.com',
  role: Role.owner,
);
print(response);
```

#### Resend an invite

Send the invite email again.

```dart
final response = await client.teams.invites.resend('UakgbKJ5m9gl0JDMbcJqL');
print(response);
```

#### Cancel an invite

Withdraw an invite that has not been accepted.

```dart
final response = await client.teams.invites.cancel('UakgbKJ5m9gl0JDMbcJqL');
print(response);
```

## `ScalarDocs`

Scalar Docs

### List all projects

List all guide projects.

| Direction | Type |
| --- | --- |
| Model | [`GithubProject`](./lib/src/models/scalar_docs/github_project.dart) |

```dart
final response = await client.scalarDocs.listGuides();
print(response);
```

### Create a project

Create a guide project.

| Direction | Type |
| --- | --- |
| Response | [`ScalarDocCreateGuideResponse`](./lib/src/models/scalar_docs/scalar_doc_create_guide_response.dart) |

```dart
final scalarDocCreateGuideResponse = await client.scalarDocs.createGuide(
  name: 'Acme Documentation',
  isPrivate: false,
  allowedUsers: [''],
  allowedDomains: [''],
);
print(scalarDocCreateGuideResponse);
```

### Publish a project

Start a new publish process.

| Direction | Type |
| --- | --- |
| Response | [`ScalarDocPublishGuideResponse`](./lib/src/models/scalar_docs/scalar_doc_publish_guide_response.dart) |

```dart
final scalarDocPublishGuideResponse = await client.scalarDocs.publishGuide(
  'acme-docs',
);
print(scalarDocPublishGuideResponse);
```

### List all docs projects

List the docs projects on the team, a page of 50 at a time unless `limit` says otherwise: send the `nextCursor` of a page as `cursor` to get the next one.

| Direction | Type |
| --- | --- |
| Response | [`ScalarDocListProjectsResponse`](./lib/src/models/scalar_docs/scalar_doc_list_projects_response.dart) |

```dart
final scalarDocListProjectsResponse = await client.scalarDocs.listProjects();
print(scalarDocListProjectsResponse);
```

### Create a docs project

Create a docs project. Omit `provider` to have Scalar host the repository.

| Direction | Type |
| --- | --- |
| Response | [`DocsProject`](./lib/src/models/scalar_docs/docs_project.dart) |

```dart
final docsProject = await client.scalarDocs.createProject(
  name: 'Acme Documentation',
  provider: ScalarDocCreateProjectParamsProvider.forgejo,
);
print(docsProject);
```

### Get a docs project

Get a single docs project by its slug.

| Direction | Type |
| --- | --- |
| Response | [`DocsProject`](./lib/src/models/scalar_docs/docs_project.dart) |

```dart
final docsProject = await client.scalarDocs.retrieveProject('acme-docs');
print(docsProject);
```

### Update a docs project

Update project settings. Set `isPrivate` with `accessGroups` to put the site behind a login.

```dart
final response = await client.scalarDocs.updateProject('acme-docs');
print(response);
```

### Delete a docs project

Delete a docs project, its deploys, its publish records and its cached builds.

```dart
final response = await client.scalarDocs.deleteProject('acme-docs');
print(response);
```

### Publish a docs project

Start a build and deploy of the tracked branch, of `commitSha`, or of the archive uploaded as `uploadUid`. The returned `publishUid` identifies the publish record.

| Direction | Type |
| --- | --- |
| Response | [`ScalarDocPublishProjectResponse`](./lib/src/models/scalar_docs/scalar_doc_publish_project_response.dart) |

```dart
final scalarDocPublishProjectResponse = await client.scalarDocs
    .publishProject('acme-docs');
print(scalarDocPublishProjectResponse);
```

### Read the site config

Read `scalar.config.json` straight from the project repository, without cloning it. `baseToken` is the compare-and-swap handle for a later write.

| Direction | Type |
| --- | --- |
| Response | [`ScalarDocListProjectConfigResponse`](./lib/src/models/scalar_docs/scalar_doc_list_project_config_response.dart) |

```dart
final scalarDocListProjectConfigResponse = await client.scalarDocs
    .listProjectConfig('acme-docs');
print(scalarDocListProjectConfigResponse);
```

### Write the site config

Commit `scalar.config.json` straight to the project repository. Pass the `baseToken` from the read this edit was based on; a conflict means the file moved underneath it.

| Direction | Type |
| --- | --- |
| Response | [`ScalarDocUpdateProjectConfigResponse`](./lib/src/models/scalar_docs/scalar_doc_update_project_config_response.dart) |

```dart
final scalarDocUpdateProjectConfigResponse = await client.scalarDocs
    .updateProjectConfig(
      'acme-docs',
      content: '{"name":"Acme Documentation"}',
    );
print(scalarDocUpdateProjectConfigResponse);
```

### Get the site domains

The domains the project serves on — the Scalar-hosted one and the custom one, when set.

| Direction | Type |
| --- | --- |
| Response | [`ScalarDocListProjectDomainResponse`](./lib/src/models/scalar_docs/scalar_doc_list_project_domain_response.dart) |

```dart
final scalarDocListProjectDomainResponse = await client.scalarDocs
    .listProjectDomain('acme-docs');
print(scalarDocListProjectDomainResponse);
```

### Check domain DNS

Whether the project custom domain points at Scalar yet. `expected` is the CNAME record to create; `found` is what resolves today. A project with no custom domain reports `verified` with no expected record, because Scalar serves its own subdomain directly.

| Direction | Type |
| --- | --- |
| Response | [`ScalarDocListProjectDomainStatusResponse`](./lib/src/models/scalar_docs/scalar_doc_list_project_domain_status_response.dart) |

```dart
final scalarDocListProjectDomainStatusResponse = await client.scalarDocs
    .listProjectDomainStatus('acme-docs');
print(scalarDocListProjectDomainStatusResponse);
```

## `Namespaces`

Namespaces

### List namespaces

Get all namespaces for the current team

```dart
final response = await client.namespaces.list();
print(response);
```

## `Authentication`

Authentication

### Exchange token

Exchange an API key for an access token.

| Direction | Type |
| --- | --- |
| Response | [`AuthenticationExchangePersonalTokenResponse`](./lib/src/models/authentication/authentication_exchange_personal_token_response.dart) |

```dart
final authenticationExchangePersonalTokenResponse = await client
    .authentication
    .exchangePersonalToken(personalToken: 'scalar_example_personal_token');
print(authenticationExchangePersonalTokenResponse);
```

### Get current user

Get the authenticated user, including their available teams and theme, and the team and role this token acts with.

| Direction | Type |
| --- | --- |
| Response | [`User`](./lib/src/models/authentication/user.dart) |

```dart
final user = await client.authentication.listCurrentUser();
print(user);
```

## `Sdks`

SDKs

### List all SDKs

List the SDKs on the team, a page of 50 at a time unless `limit` says otherwise: send the `nextCursor` of a page as `cursor` to get the next one. `namespace` and `slug` narrow the list to the SDKs that have them. `targets` are the languages its config declares, which the next build builds. `current` (the version label per language a request without a version serves) and each version label’s `languages`, highest label first, are what is served, and can include a language a later config dropped: a version keeps the languages its builds produced. Also returns the `currentVersion` and `latestVersion` tags.

| Direction | Type |
| --- | --- |
| Response | [`SdkListResponse`](./lib/src/models/sdks/sdk_list_response.dart) |

```dart
final sdkListResponse = await client.sdks.list();
print(sdkListResponse);
```

### Create an SDK

Create an SDK from an existing API document on the team. Its current version must have content. Send languages or a config declaring targets; omit languages to derive them from config. SDK and target counts must fit the team plan. Config is a JSON string.

| Direction | Type |
| --- | --- |
| Response | [`Uid`](./lib/src/models/uid.dart) |

```dart
final uid = await client.sdks.create(apiUid: 'UakgbKJ5m9gl0JDMbcJqL');
print(uid);
```

### Get an SDK

Get a single SDK by its uid. `targets` are the languages its config declares, which the next build builds. `current` (the version label per language a request without a version serves) and each version label’s `languages`, highest label first, are what is served, and can include a language a later config dropped: a version keeps the languages its builds produced. Also returns the `currentVersion` and `latestVersion` tags.

| Direction | Type |
| --- | --- |
| Response | [`Sdk`](./lib/src/models/sdks/sdk.dart) |

```dart
final sdk = await client.sdks.retrieve('UakgbKJ5m9gl0JDMbcJqL');
print(sdk);
```

### Update an SDK

Update SDK metadata, its linked API, or its JSON-string config. Targets using native GitHub delivery need separate repositories; delivery writes each package at the repository root. Sharing a repository across language targets in this SDK and using reserved promote branches are rejected before config saves. A `config` replaces the whole saved one, so send it complete: a language sent without its `destinations`, `promotion` and `publish` is unlinked from its repository, takes the team's policy for production and is no longer published.

```dart
final response = await client.sdks.update('UakgbKJ5m9gl0JDMbcJqL');
print(response);
```

### Delete an SDK

Delete an SDK and every version it holds.

```dart
final response = await client.sdks.delete('UakgbKJ5m9gl0JDMbcJqL');
print(response);
```

### Build an SDK

Start a build with the SDK's saved config, or with the `config` sent. Every input is optional: `version` is the version of the linked API description to build (default: its latest version), `customCodeRef` the branch, tag or commit each language merges as custom code (default: each language's `scalar-next` branch), `languages` the languages to build (default: every language the config declares), and `config` a JSON-string config to build once in place of the saved one, without saving it. Git destinations in a sent `config` are ignored: each language keeps the one in the saved config, if any. A language the SDK does not have yet is not built from a sent `config`: add it to the saved config with `updateSdk` first. A successful build of a sent `config` ships like any other: for each language the saved config declares it becomes the version's active build, and unless that language's policy is `manual` (its saved `promotion`, else the team's policy for production) it can also become the current build and sync to the linked repository. An SDK whose config comes from a linked git repository refuses `config` with a 403. The response names the version built and `buildUid`, the build's uid in the SDK's history. A 503 means the custom code could not be read from GitHub and nothing was built; try again.

| Direction | Type |
| --- | --- |
| Response | [`SdkBuildResponse`](./lib/src/models/sdks/sdk_build_response.dart) |

```dart
final sdkBuildResponse = await client.sdks.build('UakgbKJ5m9gl0JDMbcJqL');
print(sdkBuildResponse);
```

### `Sdks Versions`

SDKs

#### Create an SDK version

Create a version label from a version of the SDK's API document and start its build. The label is the document version, and it becomes `latestVersion` when it is the highest.

```dart
final response = await client.sdks.versions.create(
  'UakgbKJ5m9gl0JDMbcJqL',
  version: '1.2.0',
);
print(response);
```

#### Delete an SDK version

Permanently delete one version label of an SDK and its builds. A label that is the current build of any language promoting manually is refused with 409 and nothing is deleted; promote or roll back to another build for that language first. Each other language whose current build was of that label moves to the active build of the highest remaining label that has one for the language, and has no current build when none has; `currentVersion` shows the result. Each language that moved to another build syncs it to its linked repository unless the repository already holds it. When it was `latestVersion`, that tag moves to the highest remaining label holding an active build. An SDK's last version cannot be deleted.

```dart
final response = await client.sdks.versions.delete(
  '1.2.0',
  uid: 'UakgbKJ5m9gl0JDMbcJqL',
);
print(response);
```

### `Sdks Repositories`

SDKs

#### Link a repository

Link an existing language target to a GitHub repository accessible through the Scalar GitHub App. Requires team edit permission and a paid SDK automation plan. Native delivery writes at the repository root; use a separate repository for each target. Directory fields are unsupported. Linking can immediately sync the current build under an automatic policy; pass promotion: manual to hold it back. If GitHub access is missing, connect GitHub and grant the App access in Scalar Dashboard before retrying.

| Direction | Type |
| --- | --- |
| Response | [`SdkRepositoryLinkResponse`](./lib/src/models/sdks/repositories/sdk_repository_link_response.dart) |

```dart
final sdkRepositoryLinkResponse = await client.sdks.repositories.link(
  'UakgbKJ5m9gl0JDMbcJqL',
  language: SdkRepositoryLinkParamsLanguage.typescript,
  repositoryId: 123456789,
);
print(sdkRepositoryLinkResponse);
```

#### Unlink a repository

Unlink one language target from its repository.

```dart
final response = await client.sdks.repositories.unlink(
  SdkRepositoryUnlinkParamsLanguage.typescript,
  uid: 'UakgbKJ5m9gl0JDMbcJqL',
);
print(response);
```

#### Update publishing settings

Toggle publish-on-merge and the release settings for a linked target.

```dart
final response = await client.sdks.repositories.updatePublishing(
  SdkRepositoryUpdatePublishingParamsLanguage.typescript,
  uid: 'UakgbKJ5m9gl0JDMbcJqL',
  publishOnMerge: true,
);
print(response);
```

## `Mcp`

### `Mcp Servers`

MCP

#### List all MCP servers

List every MCP server on the team, each with its environments and the version tag a request that names no version gets there.

| Direction | Type |
| --- | --- |
| Model | [`McpServerListResponseItem`](./lib/src/models/mcp/servers/mcp_server_list_response.dart) |

```dart
final response = await client.mcp.servers.list();
print(response);
```

#### Create an MCP server

Create an MCP server linking the API documents of the named versions and the named docs projects. The server builds from each linked document’s versions, not only the version named.

| Direction | Type |
| --- | --- |
| Response | [`McpServerCreateResponse`](./lib/src/models/mcp/servers/mcp_server_create_response.dart) |

```dart
final mcpServerCreateResponse = await client.mcp.servers.create(
  name: 'Acme MCP',
);
print(mcpServerCreateResponse);
```
