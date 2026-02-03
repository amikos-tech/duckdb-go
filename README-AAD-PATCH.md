# DuckDB Go Driver with AAD Encryption Patch

This fork includes support for using a custom DuckDB build with Additional
Authenticated Data (AAD) support for Parquet Modular Encryption (PME).

## Why This Fork?

The standard DuckDB does not set the `aad_file_unique` field when writing
encrypted Parquet files. This causes interoperability issues with Apache
Arrow/PyArrow, which always expects this field for AAD computation during
decryption.

## Building with Patched DuckDB

### Prerequisites

1. Clone and build the patched DuckDB:
```bash
git clone https://github.com/amikos-tech/duckdb.git
cd duckdb
git checkout feat/parquet-encryption-aad-interop
make release
```

2. Set environment variables:
```bash
export DUCKDB_SRC=/path/to/amikos-tech/duckdb
export CGO_CFLAGS="-I${DUCKDB_SRC}/src/include"
export CGO_LDFLAGS="-L${DUCKDB_SRC}/build/release/src -lduckdb"
```

3. Build your Go application with the `duckdb_use_lib` tag:
```bash
go build -tags "duckdb_use_lib" ./...
```

## Related Changes

- DuckDB patch: https://github.com/amikos-tech/duckdb/tree/feat/parquet-encryption-aad-interop
