# Content
### Introduction
### Analysis
### Design
### Implementation
- ~~IndexImpl~~
  - issues with this approach (serialization) *(u)*
- ~~ContextMap~~
- ~~ContextIndex~~
- Index implementations
  - text index (StringMap)
  - proof of concept
    - int index
    - date index
    - geo index
- DocTable
  - holumbus results
  - difference enum <-> hash
      - no table for uri to id mapping
      - merge (hash: easy, cheap, enum: new ids for second table, store last id)
  - hash based
    - collisions
      - propability (64 bit)
      - not that important in most use cases
      - MurMur hash

### Application
### Evaluation
### Conclusion
## Layout
- Infosboxes?
- Eidesstattliche Erklärung