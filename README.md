![Awesome User Profile & Schema Management — Universal Directory Schemas, SCIM 2.0, and Identity Attribute Mapping](assets/banner.svg)

<p align="left">
  <a href="https://github.com/ishandutta2007/Awesome-Awesome-Awesome"><img src="https://img.shields.io/badge/Awesome-%E2%9C%94-blueviolet?style=flat-square&logo=github" alt="Awesome"/></a>
  <a href="https://discord.gg/jc4xtF58Ve"><img src="https://img.shields.io/badge/Discord-5865F2?style=for-the-badge&logo=discord&logoColor=white" alt="Discord" /></a>
  <a href="https://github.com/ishandutta2007"><img alt="GitHub followers" src="https://img.shields.io/github/followers/ishandutta2007?label=Follow" /></a>
</p>

# Awesome User Profile & Schema Management

## 🧭 Top User Profile & Schema Management Ecosystem



**Curated List of SaaS Products & Open-Source GitHub Projects**  

*Focused on Universal Directory Schemas, SCIM 2.0 Provisioning, Custom Identity Attributes, LDAP/X.500 Directories & Attribute Mapping*  

**Last updated: January 2027**



This repository tracks notable **SaaS platforms** and **open-source projects** for **User Profile & Schema Management**. These tools define, validate, transform, synchronize, and govern user identity attributes across directories, HRIS systems, SaaS applications, and APIs—supporting custom JSON Schemas, SCIM 2.0 (RFC 7643/7644) extensions, LDAP objectClasses, and bidirectional attribute mappings.



**Examples** include Okta Profile Editor, JumpCloud, Microsoft Entra ID, Rippling, PingDirectory, Auth0, Clerk, OneLogin, BetterCloud, and SailPoint (the category leaders). 



**Open-source emphasis**: This section is heavily expanded with every major active project for self-hosted identity directories, JSON-schema-driven user stores, SCIM 2.0 servers/mappers, and Identity Governance & Administration (IGA) engines — ideal for IAM architects, platform engineers, and developers building unified user directories.



Contributions welcome! Open a PR to add/update entries. Keep descriptions factual and link to official sites.



## 📋 Table of Contents

- [📊 Sector Overview & Market Dynamics](#-sector-overview--market-dynamics)
- [☁️ SaaS/Hosted Platforms](#️-saashosted-platforms)
- [🛠️ Open-Source GitHub Projects](#️-open-source-github-projects)
- [📈 Star History](#-star-history)
- [💖 Support](#-support)



## 📊 Sector Overview & Market Dynamics

The global Identity and Access Management (IAM) and user directory market is estimated at **$20B+ in 2026–2027**, growing at ~13% CAGR as enterprises standardize on SCIM 2.0, JSON Schema, and unified identity graphs. The sector is **moderately fragmented**: hyperscalers and incumbents (Microsoft Entra ID, Okta, Ping Identity) anchor enterprise workforce directories, while developer-first CIAM and schema-normalization platforms (Clerk, WorkOS, Auth0) capture fast-growing SaaS and AI-native workloads.

## ☁️ SaaS/Hosted Platforms

| Platform | Description | Pricing | Free Tier Limit | Company Size (Revenue / Valuation) |
| :--- | :--- | :--- | :--- | :--- |
| **[Microsoft Entra ID](https://microsoft.com)** | Enterprise cloud identity service supporting directory schema extensions, custom security attributes, claims mapping policies, and automated HR-to-AD/Entra provisioning. | $6/user/mo (Entra ID P1) / $9/user/mo (Entra ID P2) | Free tier included with Azure/M365 (up to 50,000 objects, basic SSO) | $245B+ revenue (Microsoft Corp) |
| **[Rippling](https://rippling.com)** | Unified workforce management and identity platform acting as a single source of truth for employee profile attributes, custom fields, and downstream app provisioning. | $8/user/mo (Platform base) + $7/user/mo (Identity & Access) | 14-day guided demo / trial (no free-forever tier) | $13.5B valuation |
| **[Okta Universal Directory & Profile Editor](https://okta.com)** | Cloud identity directory enabling custom user profile schemas, Expression Language attribute transformations, and bidirectional attribute mappings across apps and HR sources. | $2/user/mo (Single Sign-On) / $6/user/mo (Universal Directory + Lifecycle) | 30-day free trial, up to 100 MAU (Developer Edition: 15,000 MAU free) | $2.6B+ ARR (Okta) |
| **[Auth0](https://auth0.com)** | Developer-friendly CIAM platform providing structured `user_metadata` and `app_metadata` JSON profiles, Actions for dynamic attribute enrichment, and custom OIDC claims. | $35/mo (Essentials, up to 500 MAU) | Free forever up to 25,000 MAU, 2 social connections, unlimited logins | $2.6B+ ARR (Okta-owned, $6.5B acq.) |
| **[PingDirectory](https://pingidentity.com)** | High-scale enterprise LDAP and JSON/SCIM user profile store engineered for complex customer and workforce schemas, fine-grained attribute access controls, and real-time sync. | $3/user/mo (Workforce) / $0.005/MAU (Customer, est. $35,000/yr min) | 30-day free trial (PingOne Cloud) | $2.8B valuation (Ping Identity) |
| **[JumpCloud](https://jumpcloud.com)** | Open directory platform unifying user identities, custom attributes, LDAP/RADIUS schemas, and SCIM provisioning across devices and cloud applications. | $9/user/mo (Core Directory) / $19/user/mo (Platform) | Free forever for up to 10 users and 10 devices | $2.56B valuation |
| **[Transmit Security / ForgeRock Identity Cloud](https://forgerock.com)** | Enterprise CIAM and workforce directory platform supporting extensible managed object schemas, relationship graphs, and dynamic attribute policies. | $3/user/mo (Workforce) / $0.01/MAU (CIAM, est. $25,000/yr min) | 30-day free developer sandbox trial | $2.3B acq. (ForgeRock) |
| **[SailPoint Identity Security Cloud](https://sailpoint.com)** | Enterprise Identity Governance and Administration (IGA) platform managing authoritative identity profiles, attribute aggregation, and policy-driven lifecycle state changes. | $12/user/mo (est. $50,000/yr enterprise minimum) | 30-day guided enterprise PoC trial | $1.2B+ ARR (Thoma Bravo) |
| **[OneLogin](https://oneidentity.com)** | Cloud IAM solution featuring custom user fields, rule-based attribute mappings, Smart Hooks, and real-time Active Directory/Workday schema synchronization. | $2/user/mo (Advanced Directory) / $4/user/mo (Professional) | 30-day free trial with full Advanced features | $1.2B+ parent rev (One Identity) |
| **[WorkOS](https://workos.com)** | Enterprise readiness platform normalizing disparate HRIS and IdP Directory Sync (SCIM) user schemas into a clean, consistent JSON user profile model. | $125/mo per Directory Sync connection (after free tier) | Free forever up to 1,000,000 MAU (User Management) + 1 free SSO/Directory connection | $500M+ valuation |
| **[Clerk](https://clerk.com)** | Modern user management platform offering typed `publicMetadata`, `privateMetadata`, and `unsafeMetadata` schemas alongside customizable JWT session claim templates. | $25/mo (Pro, includes 10,000 MAU) | Free forever up to 10,000 MAU, prebuilt UI, custom session claims | $300M+ valuation |
| **[BetterCloud](https://bettercloud.com)** | SaaS management and identity orchestration platform automating user profile updates, custom attribute workflows, and lifecycle actions across SaaS suites. | $4/user/mo (Discover) / $8/user/mo (Manage) | 14-day free trial (scoped to 1–2 SaaS integrations) | $150M+ est. ARR |



## 🛠️ Open-Source GitHub Projects

- **[Keycloak](https://github.com/keycloak/keycloak)** [![GitHub_Stars](https://img.shields.io/github/stars/keycloak/keycloak?style=social&color=white)](https://github.com/keycloak/keycloak/stargazers)  
  Enterprise open-source IAM server featuring Declarative User Profile schemas, custom attribute validators, user storage SPIs, and flexible protocol mappers.

- **[Authelia](https://github.com/authelia/authelia)** [![GitHub_Stars](https://img.shields.io/github/stars/authelia/authelia?style=social&color=white)](https://github.com/authelia/authelia/stargazers)  
  Open-source authentication and authorization server providing 2FA, SSO, and extensible LDAP/file-backed user profile attributes.

- **[SuperTokens](https://github.com/supertokens/supertokens-core)** [![GitHub_Stars](https://img.shields.io/github/stars/supertokens/supertokens-core?style=social&color=white)](https://github.com/supertokens/supertokens-core/stargazers)  
  Open-source user authentication and session management platform with customizable user metadata schemas and multi-tenant profile storage.

- **[Authentik](https://github.com/goauthentik/authentik)** [![GitHub_Stars](https://img.shields.io/github/stars/goauthentik/authentik?style=social&color=white)](https://github.com/goauthentik/authentik/stargazers)  
  Flexible open-source Identity Provider supporting dynamic JSON user attributes, custom property mappings (Python expressions), and SCIM 2.0 outbound provisioning.

- **[Ory Kratos](https://github.com/ory/kratos)** [![GitHub_Stars](https://img.shields.io/github/stars/ory/kratos?style=social&color=white)](https://github.com/ory/kratos/stargazers)  
  Cloud-native, headless user management system powered by customizable JSON Schema (`identity.schema.json`) definitions for user traits, validation rules, and verification flows.

- **[Casdoor](https://github.com/casdoor/casdoor)** [![GitHub_Stars](https://img.shields.io/github/stars/casdoor/casdoor?style=social&color=white)](https://github.com/casdoor/casdoor/stargazers)  
  UI-first open-source IAM platform featuring customizable user profile fields, field visibility/validation rules, and multi-application attribute sync.

- **[Logto](https://github.com/logto-io/logto)** [![GitHub_Stars](https://img.shields.io/github/stars/logto-io/logto?style=social&color=white)](https://github.com/logto-io/logto/stargazers)  
  Open-source Auth0 alternative offering built-in user profile fields, arbitrary `customData` JSON storage, Management APIs, and custom JWT claims scripting.

- **[Dex](https://github.com/dexidp/dex)** [![GitHub_Stars](https://img.shields.io/github/stars/dexidp/dex?style=social&color=white)](https://github.com/dexidp/dex/stargazers)  
  OpenID Connect Identity Provider that acts as a portal to other identity providers via pluggable connectors (LDAP, SAML, OIDC) with claims mapping.

- **[ZITADEL](https://github.com/zitadel/zitadel)** [![GitHub_Stars](https://img.shields.io/github/stars/zitadel/zitadel?style=social&color=white)](https://github.com/zitadel/zitadel/stargazers)  
  Turnkey open-source identity infrastructure built on event sourcing with multi-tenant metadata key-value schemas, custom claims actions, and audit-ready profile history.

- **[Better Auth](https://github.com/better-auth/better-auth)** [![GitHub_Stars](https://img.shields.io/github/stars/better-auth/better-auth?style=social&color=white)](https://github.com/better-auth/better-auth/stargazers)  
  TypeScript authentication framework allowing developers to extend core user and session database schemas with type-safe custom fields and automatic migrations.

- **[Supabase Auth (GoTrue)](https://github.com/supabase/auth)** [![GitHub_Stars](https://img.shields.io/github/stars/supabase/auth?style=social&color=white)](https://github.com/supabase/auth/stargazers)  
  Open-source authentication server supporting structured `raw_user_meta_data` and `raw_app_meta_data` JSONB columns paired with PostgreSQL row-level security triggers.

- **[LLDAP (Light LDAP)](https://github.com/lldap/lldap)** [![GitHub_Stars](https://img.shields.io/github/stars/lldap/lldap?style=social&color=white)](https://github.com/lldap/lldap/stargazers)  
  Lightweight, opinionated open-source authentication server providing a simplified LDAP interface, GraphQL API, and custom user/group attribute management.

- **[Kanidm](https://github.com/kanidm/kanidm)** [![GitHub_Stars](https://img.shields.io/github/stars/kanidm/kanidm?style=social&color=white)](https://github.com/kanidm/kanidm/stargazers)  
  Modern, security-hardened identity management platform written in Rust featuring strict schema enforcement, POSIX account attributes, and OAuth2/OIDC claims.

- **[Samba Active Directory](https://github.com/samba-team/samba)** [![GitHub_Stars](https://img.shields.io/github/stars/samba-team/samba?style=social&color=white)](https://github.com/samba-team/samba/stargazers)  
  Open-source implementation of Active Directory Domain Services supporting standard and custom AD LDAP schema extensions, Group Policy, and Kerberos.

- **[FreeIPA](https://github.com/freeipa/freeipa)** [![GitHub_Stars](https://img.shields.io/github/stars/freeipa/freeipa?style=social&color=white)](https://github.com/freeipa/freeipa/stargazers)  
  Integrated open-source security information management solution combining 389 Directory Server, MIT Kerberos, Dogtag PKI, and extensible user/host profile schemas.

- **[OpenLDAP](https://github.com/openldap/openldap)** [![GitHub_Stars](https://img.shields.io/github/stars/openldap/openldap?style=social&color=white)](https://github.com/openldap/openldap/stargazers)  
  Foundational open-source implementation of the Lightweight Directory Access Protocol (LDAP) supporting custom `.schema` objectClasses, attributeTypes, and overlays.

- **[389 Directory Server](https://github.com/389ds/389-ds-base)** [![GitHub_Stars](https://img.shields.io/github/stars/389ds/389-ds-base?style=social&color=white)](https://github.com/389ds/389-ds-base/stargazers)  
  Enterprise-grade, high-performance open-source LDAPv3 server (upstream for Red Hat Directory Server) with dynamic schema management and multi-supplier replication.

- **[MidPoint (Evolveum)](https://github.com/Evolveum/midpoint)** [![GitHub_Stars](https://img.shields.io/github/stars/Evolveum/midpoint?style=social&color=white)](https://github.com/Evolveum/midpoint/stargazers)  
  Comprehensive open-source Identity Governance and Administration (IGA) platform with XML/XSD schema extensions, inbound/outbound attribute mappings, and role-based provisioning.

- **[Apache Syncope](https://github.com/apache/syncope)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/syncope?style=social&color=white)](https://github.com/apache/syncope/stargazers)  
  Open-source enterprise system for managing digital identities, custom plain/derived/virtual user schemas, and bidirectional connectors across LDAP, SQL, and REST resources.

- **[Gluu Server / Janssen Project](https://github.com/JanssenProject/jans)** [![GitHub_Stars](https://img.shields.io/github/stars/JanssenProject/jans?style=social&color=white)](https://github.com/JanssenProject/jans/stargazers)  
  Cloud-native open-source IAM and digital identity platform supporting extensible LDAP/Couchbase/SQL user schemas, SCIM 2.0 APIs, and custom interception scripts.

- **[go-scim2 / scim](https://github.com/elimity-com/scim)** [![GitHub_Stars](https://img.shields.io/github/stars/elimity-com/scim?style=social&color=white)](https://github.com/elimity-com/scim/stargazers)  
  Open-source Go library implementing RFC 7643/7644 schemas, resource extensions, and attribute filtering for building SCIM 2.0 service providers.

- **[Apache Directory SCIMple](https://github.com/apache/directory-scimple)** [![GitHub_Stars](https://img.shields.io/github/stars/apache/directory-scimple?style=social&color=white)](https://github.com/apache/directory-scimple/stargazers)  
  Apache's open-source Java implementation of the SCIM 2.0 (RFC 7643/7644) specification for building standardized, schema-validated user provisioning endpoints.

- **[scim2-models](https://github.com/yaal-coop/scim2-models)** [![GitHub_Stars](https://img.shields.io/github/stars/yaal-coop/scim2-models?style=social&color=white)](https://github.com/yaal-coop/scim2-models/stargazers)  
  Pythonic, Pydantic-powered implementation of SCIM 2.0 Core and Enterprise User schemas with full JSON Schema validation and serialization.

### Additional Strong Open-Source Options

- **[JSON Schema (Ajv)](https://github.com/ajv-validator/ajv)** [![GitHub_Stars](https://img.shields.io/github/stars/ajv-validator/ajv?style=social&color=white)](https://github.com/ajv-validator/ajv/stargazers) — High-speed runtime validation of custom user profile payloads and metadata extensions.
- **[Open Policy Agent (OPA)](https://github.com/open-policy-agent/opa)** [![GitHub_Stars](https://img.shields.io/github/stars/open-policy-agent/opa?style=social&color=white)](https://github.com/open-policy-agent/opa/stargazers) — Evaluate fine-grained authorization decisions directly against enriched user profile attributes (ABAC).
- **[OpenFGA](https://github.com/openfga/openfga)** [![GitHub_Stars](https://img.shields.io/github/stars/openfga/openfga?style=social&color=white)](https://github.com/openfga/openfga/stargazers) — Pair user profile attributes with Zanzibar-style relationship-based access control (ReBAC) tuples.
- **[FreeRADIUS](https://github.com/FreeRADIUS/freeradius-server)** [![GitHub_Stars](https://img.shields.io/github/stars/FreeRADIUS/freeradius-server?style=social&color=white)](https://github.com/FreeRADIUS/freeradius-server/stargazers) — Map directory user profile attributes into network VLAN, QoS, and RADIUS vendor-specific attributes.
- **[Bento (formerly Benthos)](https://github.com/warpstreamlabs/bento)** [![GitHub_Stars](https://img.shields.io/github/stars/warpstreamlabs/bento?style=social&color=white)](https://github.com/warpstreamlabs/bento/stargazers) — Declarative, stream-based JSON attribute mapping and schema transformation pipelines between HRIS and IdPs.

---

## 📈 Star History

[![Star History Chart](https://www.star-history.com/svg?repos=ishandutta2007/Awesome-User-Profile-Schema-Management&type=date&legend=top-left)](https://www.star-history.com/#ishandutta2007/Awesome-User-Profile-Schema-Management&type=date&legend=top-left)

## 💖 Support

Thank you for exploring **Awesome User Profile & Schema Management**! If you found this curated directory of SCIM 2.0, JSON Schema, and identity attribute management tools helpful, please consider giving it a **⭐ star**, **forking** the repository, and **sharing** it with your team.

[![Sponsor](https://img.shields.io/badge/Sponsor-%E2%9D%A4-ff69b4?style=for-the-badge&logo=github)](https://github.com/sponsors/ishandutta2007) — [Buy me a coffee / Sponsor on GitHub](https://github.com/sponsors/ishandutta2007)
