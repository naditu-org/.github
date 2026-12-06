<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/naditu-org/.github/main/profile/assets/org-banner-dark.png">
    <source media="(prefers-color-scheme: light)" srcset="https://raw.githubusercontent.com/naditu-org/.github/main/profile/assets/org-banner-light.png">
    <img alt="Naditu — Enterprise AI Ontology & MCP Governance" src="https://raw.githubusercontent.com/naditu-org/.github/main/profile/assets/org-banner-dark.png" width="100%">
  </picture>
</p>

<p align="center">
  <a href="https://naditu.com"><img src="https://img.shields.io/badge/Platform-naditu.com-141414" alt="naditu.com"></a>
  <a href="https://ontoloji.org/en"><img src="https://img.shields.io/badge/Open_Reference-ontoloji.org_(CC_BY_4.0)-ea580c" alt="Ontoloji.org"></a>
  <a href="https://glama.ai/mcp/connectors/org.ontoloji/ontology-reference"><img src="https://glama.ai/mcp/connectors/org.ontoloji/ontology-reference/badges/score.svg" alt="Glama MCP Score"></a>
  <a href="https://x.com/Naditudev"><img src="https://img.shields.io/badge/X-@Naditudev-141414" alt="@Naditudev on X"></a>
</p>

**Naditu** builds zero-copy **Enterprise AI Ontology** and **Model Context Protocol (MCP)** governance software that connects live ERP, CRM, and manufacturing (MES) databases to AI assistants — enforcing typed domain objects, deterministic semantic joins, caller-scoped RBAC, and human-gated write approvals inside your own infrastructure boundary.

We also maintain **[Ontoloji.org](https://ontoloji.org/en)** — the open, bilingual (English & Turkish) **CC BY 4.0 Enterprise AI Ontology Reference** documenting 23 `DefinedTerm` specifications, SQL chasm-trap prevention patterns, and 35 ERP/CRM/MES/MCP architecture guides.

---

### Open-Source Packages & Public MCP Endpoints

| Project | Transport | Registry / Verification | Description |
| :--- | :--- | :--- | :--- |
| **[`naditu-org/ontology-mcp`](https://github.com/naditu-org/ontology-mcp)** | `stdio` · `Streamable HTTP` · `Docker` | [`org.ontoloji/ontology-reference`](https://registry.modelcontextprotocol.io/v0/servers?search=ontoloji) · [Glama Grade A](https://glama.ai/mcp/connectors/org.ontoloji/ontology-reference) | Zero-dependency MCP server exposing all 4 search/catalog tools and 6 bilingual `ontoloji://` Markdown corpora. |

#### Connect in One Command (`Claude Code`)

```bash
claude mcp add --transport http ontoloji https://ontoloji.org/mcp
```

---

### Architecture & Reference Documentation

- **[Enterprise AI Ontology Architecture](https://naditu.com/ontology)** — Why transport-only MCP gateways still hallucinate on multi-table ERP schemas without a semantic object & join layer.
- **[ERP, CRM & MES Connector Topologies](https://naditu.com/connectors)** — Reference patterns across `SAP S/4HANA`, `Oracle NetSuite`, `Microsoft Dynamics 365`, `Logo Tiger`, `Netsis`, `Mikro`, `PostgreSQL`, and `MSSQL`.
- **[MCP Tools & Policy Inspector](https://naditu.com/docs/mcp-tools)** — Interactive specification of read-only query compilation, caller RBAC, PII masking, and two-phase action approvals.
- **[Security & Zero-Copy Data Boundary](https://naditu.com/security)** — On-premises & VPC deployment guarantees.
- **[Ontoloji.org Bilingual Corpus (EN / TR)](https://ontoloji.org/en)** — Open CC BY 4.0 23-term glossary and 35 engineering guides.
