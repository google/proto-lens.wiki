The next major release will be `0.4`.  This is already going to be a breaking change due to the `proto-lens-protoc` package reorganization, so we'll try to get several breaking changes in at once.

### Pending changes for `0.4.0.0`:

- [ ] NFData instances [PR](#207)
- [ ] Hide constructors and modify Show instances [PR](#174)
- [ ] Add our own replacement for `Data.Default` [Issue](#194)
- [ ] Add a deprecation warning for the `Fields*` modules

### Pending bugfixes that will happen later in `0.4.x`:

- [ ] Cannot handle enum variants that begin with non-constructor identifiers [Issue](#199)
- [ ] Handle non-capitalized enum values [Issue](#152)

### Pending changes for `0.5.x`:
(This release is not yet scheduled.)

- [ ] Stop generating the `*_Fields.hs` modules.