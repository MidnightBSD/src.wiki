
## Rust Ports

New port add the following initially to makefile

``` make
USES= cargo
CARGO_CRATES=  # Leave empty initially
```

``` bash
make clean
make extract
make cargo-crates > Makefile.crates
```

Non-standard locations for cargo locks

CARGO_CARGOTOML=  path/to/Cargo.toml
CARGO_CARGOLOCK=  path/to/Cargo.lock

### Update flow

``` make
PORTNAME=    kanidm-client
USE_GITHUB=  yes
GH_ACCOUNT=  kanidm
GH_TAGNAME=  abc123  # Specific commit
USES=        cargo
```

``` bash
# After modifying GH_TAGNAME:
rm Makefile.crates
make clean
make extract
make cargo-crates > Makefile.crates
make makesum
```
