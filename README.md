# blood-hf

Hugging Face Hub REST API and Datasets Server client for Blood (`namespace hf`).

All I/O is capability-injected: callers explicitly wire `http.Client`, `std.sys.Clock`, and (optionally) `std.sys.Env` via Blood's `provide { ... }` layers — making offline tests with `http.Client.Stub`, `std.sys.Clock.Test`, and `std.sys.Env.Test` 100% deterministic.

## Install

```bash
blood pkg add github:NusretOzates/blood-hf@v0.1.0 --name hf --caps Clock,Env,Fs,Net,Process,Random,Scheduler
```

## Usage

```blood
// Read HF_TOKEN / HUGGING_FACE_HUB_TOKEN and optional HF_ENDPOINT from environment
let cfg = hf.ClientConfig.from_env()

provide { hf.Hub.Live(cfg) } {
    // 1. Pin a dataset branch/tag to its exact Git commit SHA
    let sha = hf.Hub.resolve_revision("openai/gsm8k", "main")?

    // 2. Discover dataset configs and splits on datasets-server.huggingface.co
    let splits = hf.Hub.list_splits("openai/gsm8k")?

    // 3. Paginate dataset rows (auto-discovers config if omitted)
    let rows = hf.Hub.fetch_rows(
        hf.DatasetQuery { repo_id: "openai/gsm8k", split: "test", revision: sha },
        50,
    )?

    // 4. Browse repository files and download raw blobs pinned to the commit SHA
    let files = hf.Hub.list_files("openai/gsm8k", sha, "main")?
    let blob = hf.Hub.download_file("openai/gsm8k", sha, "README.md")?
}
```

## Features

- **Hub API:** `resolve_revision`, `dataset_info`, `list_files` (`/api/datasets/.../tree/...`), and `download_file` (`/datasets/.../resolve/...`).
- **Datasets Server API:** `list_splits` (`/splits`), `fetch_rows_page` (`/rows`), and auto-paginating `fetch_rows` with config auto-discovery.
- **Resilience:** automatic retries with exponential backoff and `Retry-After` support on HTTP `429`, `502`, `503`, `504`, and retryable transport errors.
- **Typed errors:** `HfError` distinguishes `InvalidRepoId`, `Unauthorized` (401), `Forbidden` (403), `NotFound` (404), `RateLimited` (429), `HttpStatus`, `Network`, and `InvalidResponse`.
- **Auth & mirrors:** `ClientConfig.from_env()` supports `HF_TOKEN`, `HUGGING_FACE_HUB_TOKEN`, and `HF_ENDPOINT`.

## Development

```bash
blood pkg lock
blood check
blood lint src/
blood test
```
