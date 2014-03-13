# Content
### Introduction
- Overview
  - what is holumbus?
  - what is hayoo?
  - what did they accomplish?

- Motivation
  (issues with holumbus)
  - no live updates
  - rigid index
    - just one index implementation
  - ease of use
    - Holumbus requires
      - intimite haskell knowledge
      - knowledge of the internal data structures
    - no live updates
      - can the crawler "update" an index or just rebuilt from cache??
        a single typo -> rebuild the whole index?
- Goals
  - identify and fix crashes and space leaks
  - flexible index
    - allow different index implementations
    - allow special handling of "data types" (date, geo)
    - easy way to add compression and change it
      (without changing the index implementation)
  - ease of use
    - eDSL
      (was that a goal at the beginning? maybe just mention it in the design chapter??)
    - JSON API
  - snapshots?

### Analysis
### Design
### Implementation
- ~~IndexImpl~~
  - ~~issues with this approach (serialization)~~
- ~~ContextMap~~
- ~~ContextIndex~~
- Index implementations
  - ~~text index (StringMap)~~
  - ~~int index~~
  - ~~date index~~
  - geo index
- ApiDocument
- ~~DocTable~~
  - ~~Document data type~~
  - ~~holumbus results~~
  - ~~difference enum <-> hash~~
      - ~~no table for uri to id mapping~~
      - ~~merge (hash: easy, cheap, enum: new ids for second table, store last id)~~
  - ~~hash based~~
    - ~~collisions~~
      - ~~probability (64 bit)~~
      - ~~not that important in most use cases~~
      - ~~MurMur hash~~

### Application
### Evaluation & Benchmark
### Conclusion

## Assorted content
- ~~moving the mvar for more granular access~~
- adjust code

## Layout
- infosboxes?
- diagrams
- Eidesstattliche Erklärung englisch?
- ~~thesis title~~
- replace \$ with simple dollar signs in code listings (broken syntax highlighting)
- ~~submission date~~

## Questions
- should we mention the ditched typeclass-less approach?
- ~~how should we reference (hackage) web links? footnote?~~

## Random stuff
- "evaluation and benchmark" chapter may need a more appropriate name - strictness stuff is neither evaluation nor benchmark material