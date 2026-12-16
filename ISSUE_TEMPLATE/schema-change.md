---
name: Schema change proposal
about: Propose a change to the canonical event schema
labels: schema-change
---

<!-- 
  Schema changes have the widest blast radius in the ecosystem.
  Every consumer of @onlooker-community/schema is affected: the ecosystem
  plugins that emit events, and everything that reads the event log.
  
  Read the versioning policy in the schema README before proceeding:
  https://github.com/onlooker-community/onlooker/tree/main/packages/schema
-->

## What change is needed

<!-- Describe the change precisely. New field? New event type? Changed type? Removed field? -->

## Why is this needed

<!-- What use case does this enable that the current schema doesn't support? -->

## Is this additive or breaking?

- [ ] **Additive**: a new event type, a new optional payload field, or a relaxed enum (minor release)
- [ ] **Breaking**: removes an event type, makes an optional field required, tightens an enum, or changes `additionalProperties` (major release, bumps `schema_version`)

## Affected consumers

<!-- Which repos and packages will need to be updated? -->

- [ ] `ecosystem` plugins (list which):
- [ ] `onlooker` (app, API, or CLI)
- [ ] Other:

## Migration plan (for breaking changes)

<!-- 
  How will existing consumers be migrated?
  What is the proposed deprecation timeline?
  How will readers handle events from both the old and new schema_version at once?
-->

## Proposed schema diff

```json
// Before
{
  ...
}

// After
{
  ...
}
```
