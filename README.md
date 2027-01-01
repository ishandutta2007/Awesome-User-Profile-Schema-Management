# Awesome-User-Profile-Schema-Management

# Top User Profile & Schema Management Ecosystem

**Curated List of SaaS Products & Open-Source GitHub Projects**  
*Focused on Universal Directory Schemas, SCIM 2.0 Provisioning, Custom Identity Attributes, LDAP/X.500 Directories & Attribute Mapping*  
**Last updated: January 2027**

This repository tracks notable **SaaS platforms** and **open-source projects** for **User Profile & Schema Management**. These tools define, validate, transform, synchronize, and govern user identity attributes across directories, HRIS systems, SaaS applications, and APIs—supporting custom JSON Schemas, SCIM 2.0 (RFC 7643/7644) extensions, LDAP objectClasses, and bidirectional attribute mappings.

**Examples** include Okta Profile Editor, JumpCloud, Microsoft Entra ID, Rippling, PingDirectory, Auth0, Clerk, OneLogin, BetterCloud, and SailPoint (the category leaders). 

**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted identity directories, JSON-schema-driven user stores, SCIM 2.0 servers/mappers, and Identity Governance & Administration (IGA) engines — ideal for IAM architects, platform engineers, and developers building unified user directories.

Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.

## Table of Contents
- [SaaS/Hosted Platforms](#saashosted-platforms)
- [Open-Source GitHub Projects](#open-source-github-projects)
- [How to Contribute](#how-to-contribute)
- [Disclaimer](#disclaimer)

## SaaS/Hosted Platforms

- **[Okta Universal Directory & Profile Editor](https://okta.com)**  
  Cloud identity directory enabling custom user profile schemas, Expression Language attribute transformations, and bidirectional attribute mappings across apps and HR sources.

- **[JumpCloud](https://jumpcloud.com)**  
  Open directory platform unifying user identities, custom attributes, LDAP/RADIUS schemas, and SCIM provisioning across devices and cloud applications.

- **[Microsoft Entra ID](https://microsoft.com)**  
  Enterprise cloud identity service supporting directory schema extensions, custom security attributes, claims mapping policies, and automated HR-to-AD/Entra provisioning.

- **[Rippling](https://rippling.com)**  
  Unified workforce management and identity platform acting as a single source of truth for employee profile attributes, custom fields, and downstream app provisioning.

- **[PingDirectory](https://pingidentity.com)**  
  High-scale enterprise LDAP and JSON/SCIM user profile store engineered for complex customer and workforce schemas, fine-grained attribute access controls, and real-time sync.

- **[Auth0](https://auth0.com)**  
  Developer-friendly CIAM platform providing structured `user_metadata` and `app_metadata` JSON profiles, Actions for dynamic attribute enrichment, and custom OIDC claims.

- **[Clerk](https://clerk.com)**  
  Modern user management platform offering typed `publicMetadata`, `privateMetadata`, and `unsafeMetadata` schemas alongside customizable JWT session claim templates.

- **[OneLogin](https://oneidentity.com)**  
  Cloud IAM solution featuring custom user fields, rule-based attribute mappings, Smart Hooks, and real-time Active Directory/Workday schema synchronization.

- **[BetterCloud](https://bettercloud.com)**  
  SaaS management and identity orchestration platform automating user profile updates, custom attribute workflows, and lifecycle actions across SaaS suites.

- **[SailPoint Identity Security Cloud](https://sailpoint.com)**  
  Enterprise Identity Governance and Administration (IGA) platform managing authoritative identity profiles, attribute aggregation, and policy-driven lifecycle state changes.

- **[WorkOS](https://workos.com)**  
  Enterprise readiness platform normalizing disparate HRIS and IdP Directory Sync (SCIM) user schemas into a clean, consistent JSON user profile model.

- **[Transmit Security / ForgeRock Identity Cloud](https://forgerock.com)**  
  Enterprise CIAM and workforce directory platform supporting extensible managed object schemas, relationship graphs, and dynamic attribute policies.

## Open-Source GitHub Projects

- **[Ory Kratos](https://github.com)**  
  Cloud-native, headless user management system powered by customizable JSON Schema (`identity.schema.json`) definitions for user traits, validation rules, and verification flows.

- **[Keycloak](https://github.com)**  
  Enterprise open-source IAM server featuring Declarative User Profile schemas, custom attribute validators, user storage SPIs, and flexible protocol mappers.

- **[Authentik](https://github.com)**  
  Flexible open-source Identity Provider supporting dynamic JSON user attributes, custom property mappings (Python expressions), and SCIM 2.0 outbound provisioning.

- **[ZITADEL](https://github.com)**  
  Turnkey open-source identity infrastructure built on event sourcing with multi-tenant metadata key-value schemas, custom claims actions, and audit-ready profile history.

- **[MidPoint (Evolveum)](https://github.com)**  
  Comprehensive open-source Identity Governance and Administration (IGA) platform with XML/XSD schema extensions, inbound/outbound attribute mappings, and role-based provisioning.

- **[Apache Syncope](https://github.com)**  
  Open-source enterprise system for managing digital identities, custom plain/derived/virtual user schemas, and bidirectional connectors across LDAP, SQL, and REST resources.

- **[OpenLDAP](https://github.com)**  
  Foundational open-source implementation of the Lightweight Directory Access Protocol (LDAP) supporting custom `.schema` objectClasses, attributeTypes, and overlays.

- **[389 Directory Server](https://github.com)**  
  Enterprise-grade, high-performance open-source LDAPv3 server (upstream for Red Hat Directory Server) with dynamic schema management and multi-supplier replication.

- **[FreeIPA](https://github.com)**  
  Integrated open-source security information management solution combining 389 Directory Server, MIT Kerberos, Dogtag PKI, and extensible user/host profile schemas.

- **[Samba Active Directory](https://github.com)**  
  Open-source implementation of Active Directory Domain Services supporting standard and custom AD LDAP schema extensions, Group Policy, and Kerberos.

- **[LLDAP (Light LDAP)](https://github.com)**  
  Lightweight, opinionated open-source authentication server providing a simplified LDAP interface, GraphQL API, and custom user/group attribute management.

- **[Kanidm](https://github.com)**  
  Modern, security-hardened identity management platform written in Rust featuring strict schema enforcement, POSIX account attributes, and OAuth2/OIDC claims.

- **[Gluu Server / Janssen Project](https://github.com)**  
  Cloud-native open-source IAM and digital identity platform supporting extensible LDAP/Couchbase/SQL user schemas, SCIM 2.0 APIs, and custom interception scripts.

- **[Logto](https://github.com)**  
  Open-source Auth0 alternative offering built-in user profile fields, arbitrary `customData` JSON storage, Management APIs, and custom JWT claims scripting.

- **[Better Auth](https://github.com)**  
  TypeScript authentication framework allowing developers to extend core user and session database schemas with type-safe custom fields and automatic migrations.

- **[Supabase Auth (GoTrue)](https://github.com)**  
  Open-source authentication server supporting structured `raw_user_meta_data` and `raw_app_meta_data` JSONB columns paired with PostgreSQL row-level security triggers.

- **[SCIM2-Server / PySCIM / Penn State SCIMple](https://github.com)**  
  Apache's open-source Java implementation of the SCIM 2.0 (RFC 7643/7644) specification for building standardized, schema-validated user provisioning endpoints.

- **[scim2-models](https://github.com)**  
  Pythonic, Pydantic-powered implementation of SCIM 2.0 Core and Enterprise User schemas with full JSON Schema validation and serialization.

- **[go-scim2 / scim](https://github.com)**  
  Open-source Go library implementing RFC 7643/7644 schemas, resource extensions, and attribute filtering for building SCIM 2.0 service providers.

- **[Casdoor](https://github.com)**  
  UI-first open-source IAM platform featuring customizable user profile fields, field visibility/validation rules, and multi-application attribute sync.

### Additional Strong Open-Source Options

- **[JSON Schema (Ajv / jsonschema)](https://github.com)** for high-speed runtime validation of custom user profile payloads and metadata extensions.
- **[Open Policy Agent (OPA)](https://github.com)** for evaluating fine-grained authorization decisions directly against enriched user profile attributes (ABAC).
- **[Bento (formerly Benthos)](https://github.com)** for declarative, stream-based JSON attribute mapping and schema transformation pipelines between HRIS and IdPs.
- **[FreeRADIUS](https://github.com)** for mapping directory user profile attributes into network VLAN, QoS, and RADIUS vendor-specific attributes.
- **[OpenFGA](https://github.com)** for pairing user profile attributes with Zanzibar-style relationship-based access control (ReBAC) tuples.
