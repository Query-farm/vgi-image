<p align="center">
  <a href="https://query.farm">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/logo/wordmark-dark.svg">
      <img src="https://query.farm/media-kit/logo/wordmark-light.svg" alt="Query.Farm" width="300">
    </picture>
  </a>
</p>

<h1 align="center">Image Info, EXIF/GPS, Perceptual Hashing & Thumbnails in DuckDB</h1>

<p align="center">
  <a href="https://github.com/Query-farm/vgi-image/actions/workflows/ci.yml"><img src="https://github.com/Query-farm/vgi-image/actions/workflows/ci.yml/badge.svg?branch=main" alt="CI"></a>
  <a href="https://github.com/Query-farm/vgi-image/releases/latest"><img src="https://img.shields.io/github/v/release/Query-farm/vgi-image?sort=semver&color=45632F" alt="Latest release"></a>
  <a href="https://query.farm/products/orchard/connectors/image/"><img src="https://img.shields.io/badge/docs-Orchard-D9A441" alt="Documentation on Orchard"></a>
  <a href="LICENSE"><img src="https://img.shields.io/badge/license-MIT-blue" alt="License: MIT"></a>
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/shields/vgi-worker.svg" alt="vgi worker: query.farm" height="20"></a>
</p>

<p align="center"><b>vgi-image</b> · a <a href="https://query.farm/vgi/">VGI</a> worker by <a href="https://query.farm">Query.Farm</a></p>

Decode images, read **EXIF**, compute **perceptual hashes**, make **thumbnails**
and **convert formats** inside DuckDB — with SQL, over plain `BLOB` columns.

<p align="center">
  <a href="https://query.farm/products/orchard/connectors/image/">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://query.farm/media-kit/products/orchard/orchard-banner-dark.png">
      <img src="https://query.farm/media-kit/products/orchard/orchard-banner-light.png" alt="Documentation and hosting on Orchard: every function and table with runnable examples; run it yourself or let Query.Farm host it" width="640">
    </picture>
  </a>
</p>

## Quick start

```sql
SET allow_extension_repositories = 'allowed';

CREATE EXTENSION REPOSITORY IF NOT EXISTS query_farm
    WITH PREFIX 'https://duckdb-extensions.query.farm';

INSTALL vgi FROM query_farm;
LOAD vgi FROM query_farm;

ATTACH 'img' AS img (
  TYPE vgi,
  LOCATION 'github-auto://Query-farm/vgi-image'
);

-- Compute the 64-bit DCT perceptual hash of an image BLOB.
SELECT img.main.phash(
  from_hex(
    '89504e470d0a1a0a0000000d4948445200000002000000020802000000fdd49a73000000164944415478da6360608812608862601088121088020009be01a9f633974e0000000049454e44ae426082'
  )
);

-- Read every EXIF tag of a geotagged sample JPEG as a name-to-value map
-- (here its four GPS tags).
SELECT img.main.exif(content) AS exif
FROM read_blob(
  'https://raw.githubusercontent.com/Query-farm/vgi-image/v0.4.0/test/sql/data/gps.jpg'
);

-- Extract decimal latitude and longitude from a geotagged image's EXIF GPS
-- block.
SELECT (img.main.exif_gps(content)).lat AS lat,
  (img.main.exif_gps(content)).lon AS lon
FROM read_blob(
  'https://raw.githubusercontent.com/Query-farm/vgi-image/v0.4.0/test/sql/data/gps.jpg'
);
```

## Documentation

- **[Orchard: Image Info, EXIF/GPS, Perceptual Hashing & Thumbnails](https://query.farm/products/orchard/connectors/image/)**: every function and table, with examples you can run, and setup for each way to run the worker (release binary, signed Docker image, or your own server).
- [Catalog reference](https://query.farm/products/orchard/connectors/image/#catalog): the full list of functions and tables with their arguments and columns.
- [Executed notebooks](notebooks/README.md): worked analyses using the published worker.
- [What is VGI?](https://query.farm/vgi/): the protocol that connects workers like this one to DuckDB.

<p align="center">
  <a href="https://query.farm/vgi/"><img src="https://query.farm/media-kit/products/vgi/vgi-logo.png" alt="VGI: Vector Gateway Interface" width="160"></a>
</p>

## Development

```sh
make test-unit   # cargo test --workspace (pure logic + Arrow-boundary tests)
make test-sql    # build the release worker, run the DuckDB SQL E2E suite
make test        # both of the above (the full local gate)
make lint        # cargo clippy -D warnings + cargo fmt --check
make fixtures    # regenerate the committed test/sql/data/* images
```

## License

MIT, see [LICENSE](LICENSE). Written by [Query.Farm](https://query.farm).

Copyright 2026 Query Farm LLC - https://query.farm
