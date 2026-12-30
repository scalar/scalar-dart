# Scalar Dart SDK Reference

## Operations

### client.registry.listAllApiDocuments

List all API Documents

- HTTP: `GET /v1/apis`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.listApiDocuments

List API Documents in a namespace

- HTTP: `GET /v1/apis/{namespace}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.createApiDocument

Create API Document

- HTTP: `POST /v1/apis/{namespace}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.updateApiDocument

Update API Document metadata

- HTTP: `PATCH /v1/apis/{namespace}/{slug}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.deleteApiDocument

Delete API Document

- HTTP: `DELETE /v1/apis/{namespace}/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.retrieveApiDocumentVersion

Get API Document

- HTTP: `GET /v1/apis/{namespace}/{slug}/version/{semver}`
- Response body: `text/plain`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.updateApiDocumentVersion

Update API Document version

- HTTP: `PATCH /v1/apis/{namespace}/{slug}/version/{semver}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.deleteApiDocumentVersion

Delete API Document version

- HTTP: `DELETE /v1/apis/{namespace}/{slug}/version/{semver}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.listApiDocumentVersionMetadata

Get API Document version metadata

- HTTP: `GET /v1/apis/{namespace}/{slug}/version/{semver}/metadata`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.createApiDocumentVersion

Create API Document version

- HTTP: `POST /v1/apis/{namespace}/{slug}/version`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.createApiDocumentAccessGroup

Add access group

- HTTP: `POST /v1/apis/{namespace}/{slug}/access-group`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.registry.deleteApiDocumentAccessGroup

Remove access group

- HTTP: `DELETE /v1/apis/{namespace}/{slug}/access-group`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.schemas.list

List all shared components

- HTTP: `GET /v1/schemas/{namespace}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.schemas.create

Create a shared component

- HTTP: `POST /v1/schemas/{namespace}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.schemas.update

Update shared component metadata

- HTTP: `PATCH /v1/schemas/{namespace}/{slug}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.schemas.delete

Delete a shared component

- HTTP: `DELETE /v1/schemas/{namespace}/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.schemas.version.retrieve

Get a shared component document

- HTTP: `GET /v1/schemas/{namespace}/{slug}/version/{semver}`
- Response body: `text/plain`
- Errors: `400, 401, 403, 404, 422, 500`

### client.schemas.version.delete

Delete a shared component version

- HTTP: `DELETE /v1/schemas/{namespace}/{slug}/version/{semver}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.schemas.version.create

Create a shared component version

- HTTP: `POST /v1/schemas/{namespace}/{slug}/version`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.schemas.accessGroup.create

Add shared component access group

- HTTP: `POST /v1/schemas/{namespace}/{slug}/access-group`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.schemas.accessGroup.delete

Remove shared component access group

- HTTP: `DELETE /v1/schemas/{namespace}/{slug}/access-group`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.loginPortals.retrieve

Get a login portal

- HTTP: `GET /v1/login-portals/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.loginPortals.update

Update portal metadata

- HTTP: `PATCH /v1/login-portals/{slug}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.loginPortals.delete

Delete a login portal

- HTTP: `DELETE /v1/login-portals/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.loginPortals.create

Create a portal

- HTTP: `POST /v1/login-portals`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.loginPortals.list

List all portals

- HTTP: `GET /v1/login-portals`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.accessGroups.create

Create an access group

- HTTP: `POST /v1/access-groups`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.accessGroups.retrieve

Get an access group

- HTTP: `GET /v1/access-groups/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.accessGroups.update

Update an access group

- HTTP: `PATCH /v1/access-groups/{slug}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.accessGroups.delete

Delete an access group

- HTTP: `DELETE /v1/access-groups/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.accessGroups.domains.create

Add an allowed email domain

- HTTP: `POST /v1/access-groups/{slug}/domains`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.accessGroups.domains.delete

Remove an allowed email domain

- HTTP: `DELETE /v1/access-groups/{slug}/domains`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.rules.listRulesets

List all rules

- HTTP: `GET /v1/rulesets/{namespace}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.rules.createRuleset

Create a rule

- HTTP: `POST /v1/rulesets/{namespace}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.rules.updateRuleset

Update rule metadata

- HTTP: `PATCH /v1/rulesets/{namespace}/{slug}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.rules.deleteRuleset

Delete a rule

- HTTP: `DELETE /v1/rulesets/{namespace}/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.rules.retrieveRulesetDocument

Get a rule

- HTTP: `GET /v1/rulesets/{namespace}/{slug}`
- Response body: `text/plain`
- Errors: `400, 401, 403, 404, 422, 500`

### client.rules.createRulesetAccessGroup

Add rule access group

- HTTP: `POST /v1/rulesets/{namespace}/{slug}/access-group`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.rules.deleteRulesetAccessGroup

Remove rule access group

- HTTP: `DELETE /v1/rulesets/{namespace}/{slug}/access-group`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.themes.list

List all themes

- HTTP: `GET /v1/themes`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.themes.create

Create a theme

- HTTP: `POST /v1/themes`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.themes.update

Update theme metadata

- HTTP: `PATCH /v1/themes/{slug}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.themes.replaceDocument

Update theme document

- HTTP: `PUT /v1/themes/{slug}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.themes.delete

Delete a theme

- HTTP: `DELETE /v1/themes/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.themes.retrieve

Get a theme

- HTTP: `GET /v1/themes/{slug}`
- Response body: `text/plain`
- Errors: `400, 401, 403, 404, 422, 500`

### client.teams.list

List teams

- HTTP: `GET /v1/teams`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.teams.members.list

List team members

- HTTP: `GET /v1/teams/members`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.teams.members.update

Change a member role

- HTTP: `PATCH /v1/teams/members/{uid}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.teams.members.delete

Remove a member

- HTTP: `DELETE /v1/teams/members/{uid}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.teams.invites.member

Invite a member

- HTTP: `POST /v1/teams/invites`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.teams.invites.resend

Resend an invite

- HTTP: `PATCH /v1/teams/invites/{uid}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.teams.invites.cancel

Cancel an invite

- HTTP: `DELETE /v1/teams/invites/{uid}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.listGuides

List all projects

- HTTP: `GET /v1/guides`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.createGuide

Create a project

- HTTP: `POST /v1/guides`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.publishGuide

Publish a project

- HTTP: `POST /v1/guides/{slug}/publish`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.listProjects

List all docs projects

- HTTP: `GET /v1/docs`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.createProject

Create a docs project

- HTTP: `POST /v1/docs`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.retrieveProject

Get a docs project

- HTTP: `GET /v1/docs/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.updateProject

Update a docs project

- HTTP: `PATCH /v1/docs/{slug}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.deleteProject

Delete a docs project

- HTTP: `DELETE /v1/docs/{slug}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.publishProject

Publish a docs project

- HTTP: `POST /v1/docs/{slug}/publish`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.listProjectConfig

Read the site config

- HTTP: `GET /v1/docs/{slug}/config`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.updateProjectConfig

Write the site config

- HTTP: `PUT /v1/docs/{slug}/config`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.listProjectDomain

Get the site domains

- HTTP: `GET /v1/docs/{slug}/domain`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.scalarDocs.listProjectDomainStatus

Check domain DNS

- HTTP: `GET /v1/docs/{slug}/domain/status`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.namespaces.list

List namespaces

- HTTP: `GET /v1/namespaces`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.authentication.exchangePersonalToken

Exchange token

- HTTP: `POST /v1/auth/exchange`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.authentication.listCurrentUser

Get current user

- HTTP: `GET /v1/auth/me`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.list

List all SDKs

- HTTP: `GET /v1/sdks`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.create

Create an SDK

- HTTP: `POST /v1/sdks`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.retrieve

Get an SDK

- HTTP: `GET /v1/sdks/{uid}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.update

Update an SDK

- HTTP: `PATCH /v1/sdks/{uid}`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.delete

Delete an SDK

- HTTP: `DELETE /v1/sdks/{uid}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.build

Build an SDK

- HTTP: `POST /v1/sdks/{uid}/build`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.versions.create

Create an SDK version

- HTTP: `POST /v1/sdks/{uid}/versions`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.versions.delete

Delete an SDK version

- HTTP: `DELETE /v1/sdks/{uid}/versions/{version}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.repositories.link

Link a repository

- HTTP: `POST /v1/sdks/{uid}/repositories`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.repositories.unlink

Unlink a repository

- HTTP: `DELETE /v1/sdks/{uid}/repositories/{language}`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.sdks.repositories.updatePublishing

Update publishing settings

- HTTP: `POST /v1/sdks/{uid}/repositories/{language}/publishing`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.mcp.servers.list

List all MCP servers

- HTTP: `GET /v1/mcp/servers`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

### client.mcp.servers.create

Create an MCP server

- HTTP: `POST /v1/mcp/servers`
- Request body: `application/json`
- Response body: `application/json`
- Errors: `400, 401, 403, 404, 422, 500`

## Models

- `Model400`
- `Model401`
- `Model403`
- `Model404`
- `Model422`
- `Model500`
- `ApiDocument`
- `Nanoid`
- `Version`
- `Slug`
- `Namespace`
- `ManagedDocVersion`
- `Method`
- `AccessGroup`
- `Schema`
- `ManagedSchemaVersion`
- `Timestamp`
- `Uid`
- `LoginPortalEmail`
- `LoginPortalPage`
- `LoginPortal`
- `AccessGroupName`
- `Email`
- `EmailDomain`
- `Rule`
- `Theme`
- `Team`
- `TeamName`
- `TeamImage`
- `TeamMember`
- `Role`
- `TeamInvite`
- `GithubProject`
- `ActiveDeployment`
- `GithubProjectRepository`
- `User`
- `TeamSummary`
- `Sdk`
- `SdkTargetSummary`
- `SdkVersion`
- `DocsProject`
- `McpServer`
