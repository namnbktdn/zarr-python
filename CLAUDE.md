# zarr-python — Claude Code Guide

## What this project is

zarr-python is a mature scientific Python library implementing chunked, compressed N-dimensional arrays. It implements the [Zarr specification](https://zarr-specs.readthedocs.io/) (v2 and v3) with pluggable storage backends, a codec pipeline, and a fully async-first core wrapped by synchronous convenience APIs.

Python ≥ 3.12 required.

## Dev environment (hatch)

```bash
pip install hatch
hatch env show          # list all environments
```

**Run the test suite** (the most common environment to use):
```bash
hatch env run --env test.py3.12-optional run
```

**Run with coverage** (required before any PR):
```bash
hatch env run --env test.py3.12-optional run-coverage
```

**Other useful hatch commands:**
```bash
hatch env run --env test.py3.12-optional run-hypothesis   # property-based tests
hatch --env docs run serve                                 # live docs at localhost:8000
hatch --env docs run build                                 # build static docs
```

Hatch environments: `dev` (everything), `test` (matrix: py3.12/3.13/3.14 × minimal/optional), `min_deps`, `upstream`, `docs`, `doctest`, `gputest`.

## Linting and formatting

ruff handles both lint and format; mypy is strict on `src/`:

```bash
ruff check src tests
ruff format src tests
mypy src
```

Pre-commit hooks via `prek` (Rust-based, compatible with `.pre-commit-config.yaml`):
```bash
uv tool install prek
prek install        # installs hooks
prek run --all-files
```

Line length: 100 chars.

## Project layout

```
src/zarr/
  __init__.py          # top-level exports (Array, Group, open, create, …)
  api/                 # synchronous.py + asynchronous.py — high-level user API
  core/
    array.py           # AsyncArray + Array (~6100 lines — the heart of the library)
    group.py           # AsyncGroup + Group
    codec_pipeline.py  # codec composition and execution
    chunk_grids.py     # RegularChunkGrid, ShardedChunkGrid
    indexing.py        # slicing, orthogonal, block, mask, coordinate indexing
    metadata/          # v2.py + v3.py — on-disk format metadata
    dtype/             # ZDType system, numpy dtype wrappers
    buffer/            # cpu.py (numpy), gpu.py (CuPy)
    config.py          # donfig-based global config
    sync.py            # async→sync bridge
  abc/                 # Abstract base classes: Store, Codec, Buffer, Metadata
  storage/             # LocalStore, MemoryStore, ZipStore, FSSpecStore, ObstoreStore
  codecs/              # Bytes, Blosc, Gzip, Zstd, Sharding, Transpose, CRC32C, …
  testing/             # exported test utilities for downstream projects
  experimental/        # unstable features (cache_store, etc.)
  _cli/cli.py          # zarr CLI (typer)
  registry.py          # plugin entrypoint registry

tests/
  test_array.py        # 2400 lines — array functionality
  test_group.py        # 2300 lines
  test_indexing.py     # 2200 lines
  test_unified_chunk_grid.py
  test_api.py
  test_store/          # per-backend tests
  test_codecs/         # per-codec tests
  test_dtype/
  test_metadata/
  test_regression/
  benchmarks/          # pytest-benchmark; disabled by default
```

## Core abstractions

| Class | Where | Role |
|---|---|---|
| `Array` / `AsyncArray` | `core/array.py` | Chunked N-d array, sync/async |
| `Group` / `AsyncGroup` | `core/group.py` | Hierarchical container |
| `Store` (ABC) | `abc/store.py` | Persistence backend interface |
| `Codec` (ABC) | `abc/codec.py` | Encoder/decoder (ArrayArray, ArrayBytes, BytesBytes) |
| `ChunkGrid` | `core/chunk_grids.py` | Chunk layout strategy |
| `ArrayV2/V3Metadata` | `core/metadata/` | On-disk format metadata |
| `ZDType` | `core/dtype/` | Zarr-aware dtype |
| `config` | `core/config.py` | Global donfig config object |
| `Buffer` / `NDBuffer` | `core/buffer/` | CPU/GPU memory abstraction |

**Design patterns to know:**
- **Async-first**: all core work is `async`; sync `Array`/`Group` wrap via `sync.py`.
- **Registry**: codecs, buffers, chunk encodings registered via entrypoints (`registry.py`).
- **Codec pipeline**: ordered list of transformations applied to each chunk (e.g. transpose → shard → compress).
- **V2/V3 compat**: two separate metadata classes; `zarr_format` arg selects which.

## Changelog (required for every PR)

zarr uses [towncrier](https://towncrier.readthedocs.io/) — every PR needs a fragment in `changes/`:

```bash
towncrier create    # interactive; or manually:
# changes/{issue-number}.{bugfix|feature|doc|removal|misc}.md
```

## Documentation

- Format: mkdocs + mkdocstrings; source in `docs/`
- Docstrings: numpydoc format for all public API
- Code blocks in docs must be tagged `exec="true"`, `test="true"`, or `exec="false" reason="…"` — bare ` ```python ``` ` fences fail CI.

## Testing notes

- `pytest-asyncio` in auto mode — `async def test_*` works directly.
- Markers: `gpu`, `s3`, `slow_hypothesis`.
- `filterwarnings = "error"` — warnings become errors; no silent deprecations.
- `--doctest-modules` runs doctests in source files.
- The `zarr.testing` package exports test utilities (`AbstractStoreTest`, Hypothesis strategies) for downstream projects.
- Benchmarks in `tests/benchmarks/` are disabled by default; enable with `--benchmark-enable`.

## Contributing workflow

1. Open a GitHub issue before starting work.
2. Branch off `main`: `git checkout -b my-fix upstream/main`.
3. Make changes, add a `changes/` fragment.
4. Run `hatch env run --env test.py3.12-optional run-coverage` — must be 100%.
5. Run `prek run --all-files` (or `ruff check` + `mypy src` at minimum).
6. Open a PR; descriptions and comments must be in your own words.

Upstream remote: `git remote add upstream git@github.com:zarr-developers/zarr-python.git`
