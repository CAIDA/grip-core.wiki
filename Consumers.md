TODO: fill the rest of the page

## Consumer Logic

### MOAS

#### Prefix-event Categories

1. NEW
1. NEWREC (recurring)
1. ONGOING
1. FINISHED

#### Prefix-event Identifier

Prefix-event is identified by prefix and all its origins.

#### Workflow

*main flow*
- for all prefixes
  + for all full-feed peers (each peer has one origin per prefix)
    - get origin
    - skip sets and confederations
    - save origin to data structure if new
  + if there are more than one origins (from more than one peers)
    - call `add_moas` function
- call `clean_moas`

*`add_moas`*

- if brand-new moas
  + save in hashmap, log time
- if we've seen it before
  + if it's already finished
    - if end time is within window
      + NEWREC
    - else
      + NEW
    - log time, start=end=ts
  + on-going
    - mark end time as ts (keep updating the end time)

*`clean_moas`*

- for each prefix
  + for each moas of this prefix
  + if moas is too old, remove from hashmap
  + if the end time of the moas is smaller than current time
    - meaning in current time it's not on-going
    - mark event as finished (start=0)

#### Q&A

##### when is an MOAS marked as FINISHED?

When in the current timestamp, the prefix is nolonger announced by the same set
of origins. for example, for an MOAS of AS1 and AS2, if the prefix is announced
by the following origins, the AS1-AS2 event will finish:
- AS1
- AS2
- {} (no origin)
- AS1,AS2,AS3
- AS3
- AS1,AS3

### SUBMOAS/DEFCON

#### Prefix-event Categories

1. NEW
1. FINISHED

There is no recurring (NEWREC) states because `bvc_subpfx` consumer does not have caching window.

#### Prefix-event Identifier

Prefix-event is identified by prefix and all its origins.

#### Workflow

- find all super-sub prefix pairs in the current view
  - use patricia tree to find overlapping prefixes
  - if submoas, super-prefix and sub-prefix origins must be at least different by one
  - if defcon, all origins must be the same
- for each pair of current sub-super prefixes
  + if the new pair exist not in previous view
    - NEW event
- for each pair of previous sub-super prefixes
  + if the previous pair not exist in the current view
    - FINISHED event

### NEWEDGE

#### Prefix-event Categories

1. NEW
1. NEWREC (recurring)
1. ONGOING
1. FINISHED

#### Prefix-event Identifier

Prefix-event is identified by prefix and the two ASes that forms the new edge (the triplet).

#### Workflow

- for all prefixes in the current view
  + for each full-feed peer
  + loop through all pairs of edges
    - skipping sets
    - skipping prepending
    - check triplet status (triple -- prefix, asn1, asn2) (`insert_update_edges`)
      + NEW, NEWREC
      + if asn1 never seen, NEW
      + if ASN1-ASN2 not seen, NEW or NEW REC
      + if seen, updating timestamp and check for NEWREC
    - if the edge is nolonger in the current view, it's finished


## Prefix Events Caching

Caching is enabled to capture recurring events for certain window to avoid
conducting duplicate active probing for recurring events.

### Recurring Prefix Events

The recurring prefix events are defined as prefix events that have the same features as events a WINDOW time ago (e.g. 24 hours ago).

The features are defined as follows:
- MOAS: pfx, origins
- Edges: as1, as2
- Submoas, subpfx, superpfx, suborigins, superorigins
- Defcon: subpfx, superpfx, origins

### Caching Deployment

There are currently two places that have caching: consumer and tagger.
- At the consumers, the recurring events will be discarded and will not show up
  in the later chain of components.
- At the tagger, the recurring events will be tagged
  `recurring-pfx-event` and be passed on to the later components.

Enabled at consumer-level:
- [X] MOAS
  - 24 hours
- [ ] SUBMOAS
  - 24 hours
- [ ] DEFCON
  - 24 hours
- [X] EDGES
  - 24 hours

Enabled at tagger-level:
- [X] MOAS
  - 24 hours
- [X] SUBMOAS
  - 24 hours
- [X] DEFCON
  - 24 hours
- [X] EDGES
  - 24 hours

Because we have also implemented the same caching mechanism in the tagger
component for all event types, the caching at consumer side is not strictly
necessary. Therefore, in the context of rerunning the consumers, the cache period can be
reduced or removed if needed.

