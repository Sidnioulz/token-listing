# 3 -> 4 (expected)

* [ ] `names` -> `platforms` with `name`, `value`, `deprecated` keys
* [ ] review originalValue -> aliasChain change
* [ ] finalise `source` to match with Resolver Spec & JSON `$refs` DTCG changes

# 1 -> 3

* Renamed `names` to `platforms` in meta to avoid conflict with "token name"?????
* 
* Added default to `meta.modes.*.`
* Removed `path` as redundant
* Made `extensions.LISTING.source` a Resolver Spec set name
* Removed `meta.names.type` as not useful
* Removed `meta.names.built` as not useful
* Added `meta.names.description` to support free-form LLM context
* Made `extensions.LISTING.source` a Resolver Spec set name with loc information
* Made `extensions.LISTING.sourceOfTruth` and `meta.sourceOfTruth` the name of the platform acting as a source of truth for a given token and/or globally
* Clarify that previewValue must be valid CSS
