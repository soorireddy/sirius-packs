# Sirius content packs

The one place Sirius content packs are kept. A pack is data only: tables, menus, roles,
pages, flows, task types, agents, systems and demo records. It never holds code. A
deployment reads this repository through one setting, `SIRIUS_CONTENT_PACKS_PATH`, and a
tenant installs packs from the catalogue.

This repository is private: packs are the product's domain content.

## Packs

| Pack | Layer | Needs | Tables | Top menu |
|---|---|---|---|---|
| `sirius.customers` Customers | domain | builder | organisation, contact | Customers |
| `sirius.crm` CRM | domain | builder, Customers | opportunity, activity | CRM |
| `sirius.service-desk` Service desk | domain | builder, Customers | service_category, ticket | Service desk |
| `sirius.assets` Assets | domain | builder | location, asset | Assets |
| `sirius.data-systems` Data systems | domain | connectors | (32 systems in the Connector Library, OFAC in Systems) | Integration Studio |
| `apps.policy-suite` Policy Suite | application | AI, builder | fleet, vehicle, truck, sanction_entry | Policy Suite |
| `apps.piam` PIAM | application | builder | site, access_zone, access_request, visitor, access_policy | PIAM |
| `apps.vms` Visitor Management | application | builder | site, host, visitor | Visitor Management |

"builder" is `sirius.builder-starter` and "AI" is `sirius.ai-starter`: the modules' starter
packs. Every manifest says its `layer`.

## Layers

A module installs; a content pack enables.

1. **Starter packs** (`sirius.<module>-starter`): one per Sirius module, built into the
   module itself, never kept here. Each tenant gets the starters of the modules it may use
   (licensed and, in SaaS, entitled by the platform administrator); a starter can be
   disabled, never removed, and a disabled starter switches its module off for the tenant.
2. **Domain packs** build one business area on the modules (`sirius.customers`,
   `sirius.crm`).
3. **Application packs** (`apps.<name>`) are one application on the domain packs and
   the modules. Pack ids and demo data never name a company.

A pack names the starters it needs in `packs` (every pack here holds tables, so each needs
`sirius.builder-starter`): it installs only for a tenant whose module is on. Install
Customers before CRM or Service desk; the others install on their own. Each pack brings
its own top menu, opening its tables' record lists; pages and flows join as they are built
in the product and exported. Every pack offers demo data: each pack's demo records stand
on their own, so they install whether or not the packs before it brought theirs.

A pack needs only packs of its own layer or below (starter, then domain, then application):
a domain pack never needs an application pack. The catalogue shows each pack's needs as met
or not for the tenant, and the installed packs that need it, so disabling a starter warns
which packs stop working.

## Layout

```text
<publisher>.<name>/              one folder per pack, named by its id
  manifest.json                  what the pack is and what it needs
  content/<kind>/<key>.json      what the pack owns, one file per item
  demo/<kind>/<key>.json         demo records (only when the manifest says "demo": true)
```

`manifest.json`:

| Field | Required | Meaning |
|---|---|---|
| `id` | yes | `publisher.name` in lower case, the same as the folder name |
| `name`, `summary` | yes | what the catalogue shows |
| `layer` | yes | `domain` (a business area for any customer) or `application` (one customer's application); starters are built into their modules |
| `version` | yes | `major.minor.patch` |
| `modules` | yes | each Sirius module its content runs on (`core`, `connectors`, `ai`, `builder`, `intake`) with the versions it works on: `{"core": ">=0.0.14", "ai": ">0.0.10, <0.1.0"}`; clauses `>=`, `>`, `<=`, `<`, `==` joined by commas, `*` for any version |
| `packs` | no | packs it needs, installed first; a module's starter (`sirius.builder-starter`) when its content needs the module on |
| `demo` | no | `true` when the pack carries demo records under `demo/` |
| `setup` | no | what a tenant fills in after installing: `[{"key", "kind", "label", "hint"}]` |

## Item kinds

Each Sirius module installs its own kinds. `GET /api/v1/content-packs` lists the kinds a
deployment installs.

| Kind | Module | File content |
|---|---|---|
| `table` | builder | `{"label", "description", "spec"}`: the spec as the table builder publishes it |
| `flow` | builder | `{"kind", "description", "design", "sample"}`: a flow, subflow, activity or playbook; installed through the publish gate, evaluated on `sample` |
| `page` | builder | the same shape as `flow`, for a page |
| `application` | core | `{"name", "description", "icon", "home_page", "menu": [{"label", "icon", "target_kind", "target", "section", "module", "permission"}]}`: the top menu, installed last |
| `record` | builder | demo only, `demo/record/<table>.<name>.json`: `{"values": {...}, "refs": {"<column>": "<table>.<name>"}}`, a reference naming another demo record |

An item may need others of its kind (a table extends or references another); the install
puts them first.

## Building a pack

Do not write the JSON by hand. Build in the product, then export:

1. Run Sirius locally with `SIRIUS_CONTENT_PACKS_PATH` pointing at this folder.
2. Build the tables and other content in a development tenant.
3. Export: `GET /api/v1/content-packs/exportable` lists what can go in a pack, and
   `POST /api/v1/content-packs/export` with the manifest, the items and `"save": true`
   writes the pack folder here. Files are sorted, stable JSON, so Git shows only real
   changes.
4. Check: `sirius-admin pack-check <folder>` lists every problem.
5. Install it into a fresh tenant from the catalogue, then commit.

## Versions

- A released version is never edited: every change gets a new version.
- Patch for fixes, minor for new items or new optional fields, major when a tenant's data
  or customisations need attention.
- An upgrade adds new items, replaces changed ones and removes the ones a version drops.
  It never touches demo records once a tenant has them.
- Raise a module's range (`"core": ">=0.0.15"`) when the pack needs a newer version of it.
