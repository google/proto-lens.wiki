The next major release will be `0.4`.  This is already going to be a breaking change due to the `proto-lens-protoc` package reorganization, so we'll try to get several breaking changes in at once.

### Pending changes for `0.4.0.0`:

- [x] NFData instances [PR](../pull/207)
- [x] Hide constructors and modify Show instances [PR](../pull/174)
- [x] Add our own replacement for `Data.Default` [Issue](../pull/210)
- [x] Simplify type classes around field overloading [PR](../pull/208)
- [x] Update changelogs from `0.3.*` release [PR](../pull/213)
- [ ] Update descriptor protos [PR](../pull/217)

### Pending changes that will happen later in `0.4.x`:

- [ ] Reenable proto-lens-protobuf-types in stackage [Issue](../issues/#214)
- [ ] Support ghc-8.6.1.  (May land in `0.4.0.0` if feasible.)
- [ ] Cannot handle enum variants that begin with non-constructor identifiers [Issue](../issues/199)
- [ ] Handle non-capitalized enum values [Issue](../issues/152)
- [ ] Merge `proto-lens-combinators` (or something similar) into the `proto-lens` package