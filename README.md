# Anthropic Python API Library

## What We Cannot Say

- `certifies_zero_unknowns: false`.
- **Fork provenance and authorship boundary:** `Atlas3DSS/anthropic-sdk-python` is a GitHub fork of [`anthropics/anthropic-sdk-python`](https://github.com/anthropics/anthropic-sdk-python) (MIT License, Copyright 2023 Anthropic, PBC; Stainless-generated SDK). All non-README code/assets match upstream commit `6c3b8078871e0ce339f8c3f48de3392a2f4a15e3` (`0` non-README code commits ahead of `6c3b8078871e0ce339f8c3f48de3392a2f4a15e3`, upstream release `0.3.13`, 2023-09-12); the sole Atlas3DSS addition is this README-only epistemic header. Atlas3DSS makes no claim of original authorship over any SDK code, tests, types, or upstream documentation.
- **Unverified runtime, test, and security posture:** Atlas3DSS has not run `pytest`, `mypy`, `pyright`, `nox`, or live API requests against this snapshot, and has not independently audited upstream code, bundled `src/anthropic/tokenizer.json`, or `poetry.lock` dependencies for defects, vulnerabilities, or compatibility with current Python runtimes.
- **Stale snapshot and API-surface limits:** As of 2026-12-09, commit `6c3b8078871e0ce339f8c3f48de3392a2f4a15e3` is 1,950 commits behind `anthropics/anthropic-sdk-python:main`. This snapshot implements only the legacy text-completions resource (`POST /v1/complete` via `client.completions.create`, `anthropic-version: 2023-06-01`, `claude-2` and `claude-instant-1` literals) and offline `client.count_tokens`. It does not include the Messages API or later Claude model families; this fork does not establish whether live Anthropic endpoints still accept `v0.3.13` requests, whether `claude-2` remains callable, or whether offline `count_tokens()` matches current server billing.
- **Preserved upstream documentation hazards:** In the verbatim upstream README below, first-person references (`we`, `our`) refer to Anthropic, not Atlas3DSS. The PyPI badge, `pip install anthropic` command, and upstream `api.md` URL resolve to current upstream releases rather than this frozen `0.3.13` tree (see local [api.md](./api.md) for this commit's surface). Unmodified upstream documentation defects remain verbatim below: the status-code table omits `409` (`ConflictError`), the streaming diff under *Migration from v0.2.x and below* has an unclosed quote (`text = "`), async/timeout snippets omit `import asyncio` and `import httpx`, and the *Timeouts* override example passes `timeout=5 * 1000` (5,000 seconds in `httpx`).
- **No maintenance or compatibility guarantee:** This fork does not prove or guarantee upstream syncing, security backports, or backwards compatibility.

## What We Can Falsify

| # | Falsifiable Statement | Binary Kill Condition | Status |
|---|---|---|---|
| 1 | All non-README code/assets in `Atlas3DSS/anthropic-sdk-python` match upstream `anthropics/anthropic-sdk-python` commit `6c3b8078871e0ce339f8c3f48de3392a2f4a15e3` (`0` non-README code commits ahead of `6c3b8078871e0ce339f8c3f48de3392a2f4a15e3`); the sole Atlas3DSS addition is this README-only epistemic header. | `git diff 6c3b8078871e0ce339f8c3f48de3392a2f4a15e3..HEAD -- . ':!README.md'` outputs any non-empty diff. | `not yet falsified` |
| 2 | `pyproject.toml` and `src/anthropic/_version.py` declare version `0.3.13`, and `src/anthropic/resources/__init__.py` exports only `Completions` and `AsyncCompletions` (matching local `api.md`, which documents only `client.count_tokens` and `POST /v1/complete`). | `pyproject.toml` or `src/anthropic/_version.py` declares a version other than `0.3.13`, or `src/anthropic/resources/__init__.py` exports any resource other than `Completions` and `AsyncCompletions`. | `not yet falsified` |
| 3 | `src/anthropic/_client.py` defaults to `base_url="https://api.anthropic.com"` and header `"anthropic-version": "2023-06-01"`, while `src/anthropic/_base_client.py` defines `DEFAULT_TIMEOUT = Timeout(timeout=600.0, connect=5.0)`, `DEFAULT_MAX_RETRIES = 2`, and automatic retry checks for HTTP `409`, `429`, and `>= 500`. | Any of those defaults, header strings, or retry status checks differs in `src/anthropic/_client.py` or `src/anthropic/_base_client.py`. | `not yet falsified` |
| 4 | The preserved upstream README status-code table lists every HTTP status-code subclass returned by `BaseClient._make_status_error` in `src/anthropic/_base_client.py`. | `src/anthropic/_base_client.py` maps an HTTP status code to a dedicated `APIStatusError` subclass absent from the README table (observed: HTTP `409` maps to `exceptions.ConflictError` in `src/anthropic/_base_client.py`, omitted from the table). | `falsified` |
| 5 | Executing `pytest` (with a mock server on `API_BASE_URL` for `tests/api_resources/`), `mypy`, `pyright`, and `nox -s test-pydantic-v1` against this `0.3.13` tree completes with zero errors. | Any test in `tests/` or configured static check (`mypy`, `pyright`) exits non-zero on this checkout. | `untested` |
| 6 | Requests emitted by this `0.3.13` client (`POST /v1/complete`, `anthropic-version: 2023-06-01`, `model="claude-2"`) succeed against live `https://api.anthropic.com`, and local `client.count_tokens()` via `src/anthropic/tokenizer.json` matches live server token billing. | Live `https://api.anthropic.com` rejects the `v0.3.13` request/model with a 4xx status, or `client.count_tokens(text)` diverges from server-reported input token counts on a test prompt. | `untested` |

## What We Cannot Falsify

The following are chosen human commitments and policy boundaries with zero weight inside formal or empirical verdicts:

- **Custodial fork policy:** Keeping `Atlas3DSS/anthropic-sdk-python` as a public fork pinned to upstream `0.3.13` (`6c3b8078871e0ce339f8c3f48de3392a2f4a15e3`) instead of syncing upstream `main` or removing the fork is an organizational curation choice.
- **Verbatim upstream preservation:** Retaining the upstream README verbatim below this header (including upstream first-person voice, links, and minor documentation typos) is an attribution and non-distortion policy.
- **License choice:** Distribution under the upstream [MIT License](./LICENSE) (`Copyright 2023 Anthropic, PBC`) is a legal licensing commitment, not an empirical claim.
- **Upstream design and versioning conventions:** Upstream engineering preferences documented below (Stainless OpenAPI generation, Pydantic response models, `python-dotenv` usage, `"basic"` VS Code type checking, and the upstream SemVer minor-version exception policy) are normative conventions, not falsifiable statements.

---

> **Upstream Documentation (`anthropics/anthropic-sdk-python`, commit `6c3b8078871e0ce339f8c3f48de3392a2f4a15e3`, release `0.3.13`, MIT License — Copyright 2023 Anthropic, PBC):** Preserved verbatim below.

[![PyPI version](https://img.shields.io/pypi/v/anthropic.svg)](https://pypi.org/project/anthropic/)

The Anthropic Python library provides convenient access to the Anthropic REST API from any Python 3.7+
application. It includes type definitions for all request params and response fields,
and offers both synchronous and asynchronous clients powered by [httpx](https://github.com/encode/httpx).

## Migration from v0.2.x and below

In `v0.3.0`, we introduced a fully rewritten SDK.

The new version uses separate sync and async clients, unified streaming, typed params and structured response objects, and resource-oriented methods:

**Sync before/after:**

```diff
- client = anthropic.Client(os.environ["ANTHROPIC_API_KEY"])
+ client = anthropic.Anthropic(api_key=os.environ["ANTHROPIC_API_KEY"])
  # or, simply provide an ANTHROPIC_API_KEY environment variable:
+ client = anthropic.Anthropic()

- rsp = client.completion(**params)
- rsp["completion"]
+ rsp = client.completions.create(**params)
+ rsp.completion
```

**Async before/after:**

```diff
- client = anthropic.Client(os.environ["ANTHROPIC_API_KEY"])
+ client = anthropic.AsyncAnthropic(api_key=os.environ["ANTHROPIC_API_KEY"])

- await client.acompletion(**params)
+ await client.completions.create(**params)
```

The `.completion_stream()` and `.acompletion_stream()` methods have been removed;
simply pass `stream=True`to `.completions.create()`.

Streaming responses are now incremental; the full text is not sent in each message,
as v0.3 sends the `Anthropic-Version: 2023-06-01` header.

<details>
<summary>Example streaming diff</summary>

```diff py
  import anthropic

- client = anthropic.Client(os.environ["ANTHROPIC_API_KEY"])
+ client = anthropic.Anthropic()

  # Streams are now incremental diffs of text
  # rather than sending the whole message every time:
  text = "
- stream = client.completion_stream(**params)
- for data in stream:
-     diff = data["completion"].replace(text, "")
-     text = data["completion"]
+ stream = client.completions.create(**params, stream=True)
+ for data in stream:
+     diff = data.completion # incremental text
+     text += data.completion
      print(diff, end="")

  print("Done. Final text is:")
  print(text)
```

</details>

## Documentation

The API documentation can be found [here](https://docs.anthropic.com/claude/reference/).

## Installation

```sh
pip install anthropic
```

## Usage

The full API of this library can be found in [api.md](https://www.github.com/anthropics/anthropic-sdk-python/blob/main/api.md).

```python
from anthropic import Anthropic, HUMAN_PROMPT, AI_PROMPT

anthropic = Anthropic(
    # defaults to os.environ.get("ANTHROPIC_API_KEY")
    api_key="my api key",
)

completion = anthropic.completions.create(
    model="claude-2",
    max_tokens_to_sample=300,
    prompt=f"{HUMAN_PROMPT} how does a court case get to the Supreme Court?{AI_PROMPT}",
)
print(completion.completion)
```

While you can provide an `api_key` keyword argument, we recommend using [python-dotenv](https://pypi.org/project/python-dotenv/)
and adding `ANTHROPIC_API_KEY="my api key"` to your `.env` file so that your API Key is not stored in source control.

## Async Usage

Simply import `AsyncAnthropic` instead of `Anthropic` and use `await` with each API call:

```python
from anthropic import AsyncAnthropic, HUMAN_PROMPT, AI_PROMPT

anthropic = AsyncAnthropic(
    # defaults to os.environ.get("ANTHROPIC_API_KEY")
    api_key="my api key",
)


async def main():
    completion = await anthropic.completions.create(
        model="claude-2",
        max_tokens_to_sample=300,
        prompt=f"{HUMAN_PROMPT} how does a court case get to the Supreme Court?{AI_PROMPT}",
    )
    print(completion.completion)


asyncio.run(main())
```

Functionality between the synchronous and asynchronous clients is otherwise identical.

## Streaming Responses

We provide support for streaming responses using Server Side Events (SSE).

```python
from anthropic import Anthropic, HUMAN_PROMPT, AI_PROMPT

anthropic = Anthropic()

stream = anthropic.completions.create(
    prompt=f"{HUMAN_PROMPT} Your prompt here{AI_PROMPT}",
    max_tokens_to_sample=300,
    model="claude-2",
    stream=True,
)
for completion in stream:
    print(completion.completion, end="", flush=True)
```

The async client uses the exact same interface.

```python
from anthropic import AsyncAnthropic, HUMAN_PROMPT, AI_PROMPT

anthropic = AsyncAnthropic()

stream = await anthropic.completions.create(
    prompt=f"{HUMAN_PROMPT} Your prompt here{AI_PROMPT}",
    max_tokens_to_sample=300,
    model="claude-2",
    stream=True,
)
async for completion in stream:
    print(completion.completion, end="", flush=True)
```

## Using Types

Nested request parameters are [TypedDicts](https://docs.python.org/3/library/typing.html#typing.TypedDict). Responses are [Pydantic models](https://docs.pydantic.dev), which provide helper methods for things like serializing back into json ([v1](https://docs.pydantic.dev/1.10/usage/models/), [v2](https://docs.pydantic.dev/latest/usage/serialization/)). To get a dictionary, you can call `dict(model)`.

This helps provide autocomplete and documentation within your editor. If you would like to see type errors in VS Code to help catch bugs earlier, set `python.analysis.typeCheckingMode` to `"basic"`.

## Token counting

You can estimate billing for a given request with the `client.count_tokens()` method, eg:

```py
client = Anthropic()
client.count_tokens('Hello world!')  # 3
```

## Handling errors

When the library is unable to connect to the API (e.g., due to network connection problems or a timeout), a subclass of `anthropic.APIConnectionError` is raised.

When the API returns a non-success status code (i.e., 4xx or 5xx
response), a subclass of `anthropic.APIStatusError` will be raised, containing `status_code` and `response` properties.

All errors inherit from `anthropic.APIError`.

```python
import anthropic

client = anthropic.Anthropic()

try:
    client.completions.create(
        prompt=f"{anthropic.HUMAN_PROMPT} Your prompt here{anthropic.AI_PROMPT}",
        max_tokens_to_sample=300,
        model="claude-2",
    )
except anthropic.APIConnectionError as e:
    print("The server could not be reached")
    print(e.__cause__)  # an underlying Exception, likely raised within httpx.
except anthropic.RateLimitError as e:
    print("A 429 status code was received; we should back off a bit.")
except anthropic.APIStatusError as e:
    print("Another non-200-range status code was received")
    print(e.status_code)
    print(e.response)
```

Error codes are as followed:

| Status Code | Error Type                 |
| ----------- | -------------------------- |
| 400         | `BadRequestError`          |
| 401         | `AuthenticationError`      |
| 403         | `PermissionDeniedError`    |
| 404         | `NotFoundError`            |
| 422         | `UnprocessableEntityError` |
| 429         | `RateLimitError`           |
| >=500       | `InternalServerError`      |
| N/A         | `APIConnectionError`       |

### Retries

Certain errors will be automatically retried 2 times by default, with a short exponential backoff.
Connection errors (for example, due to a network connectivity problem), 409 Conflict, 429 Rate Limit,
and >=500 Internal errors will all be retried by default.

You can use the `max_retries` option to configure or disable this:

```python
from anthropic import Anthropic, HUMAN_PROMPT, AI_PROMPT

# Configure the default for all requests:
anthropic = Anthropic(
    # default is 2
    max_retries=0,
)

# Or, configure per-request:
anthropic.with_options(max_retries=5).completions.create(
    prompt=f"{HUMAN_PROMPT} Can you help me effectively ask for a raise at work?{AI_PROMPT}",
    max_tokens_to_sample=300,
    model="claude-2",
)
```

### Timeouts

Requests time out after 10 minutes by default. You can configure this with a `timeout` option,
which accepts a float or an [`httpx.Timeout`](https://www.python-httpx.org/advanced/#fine-tuning-the-configuration):

```python
from anthropic import Anthropic, HUMAN_PROMPT, AI_PROMPT

# Configure the default for all requests:
anthropic = Anthropic(
    # default is 10 minutes
    timeout=20.0,
)

# More granular control:
anthropic = Anthropic(
    timeout=httpx.Timeout(60.0, read=5.0, write=10.0, connect=2.0),
)

# Override per-request:
anthropic.with_options(timeout=5 * 1000).completions.create(
    prompt=f"{HUMAN_PROMPT} Where can I get a good coffee in my neighbourhood?{AI_PROMPT}",
    max_tokens_to_sample=300,
    model="claude-2",
)
```

On timeout, an `APITimeoutError` is thrown.

Note that requests which time out will be [retried twice by default](#retries).

## Default Headers

We automatically send the `anthropic-version` header set to `2023-06-01`.

If you need to, you can override it by setting default headers per-request or on the client object.

Be aware that doing so may result in incorrect types and other unexpected or undefined behavior in the SDK.

```python
from anthropic import Anthropic

client = Anthropic(
    default_headers={"anthropic-version": "My-Custom-Value"},
)
```

## Advanced: Configuring custom URLs, proxies, and transports

You can configure the following keyword arguments when instantiating the client:

```python
import httpx
from anthropic import Anthropic

client = Anthropic(
    # Use a custom base URL
    base_url="http://my.test.server.example.com:8083",
    proxies="http://my.test.proxy.example.com",
    transport=httpx.HTTPTransport(local_address="0.0.0.0"),
)
```

See the httpx documentation for information about the [`proxies`](https://www.python-httpx.org/advanced/#http-proxying) and [`transport`](https://www.python-httpx.org/advanced/#custom-transports) keyword arguments.

## Advanced: Managing HTTP resources

By default we will close the underlying HTTP connections whenever the client is [garbage collected](https://docs.python.org/3/reference/datamodel.html#object.__del__) is called but you can also manually close the client using the `.close()` method if desired, or with a context manager that closes when exiting.

## Versioning

This package generally attempts to follow [SemVer](https://semver.org/spec/v2.0.0.html) conventions, though certain backwards-incompatible changes may be released as minor versions:

1. Changes that only affect static types, without breaking runtime behavior.
2. Changes to library internals which are technically public but not intended or documented for external use. _(Please open a GitHub issue to let us know if you are relying on such internals)_.
3. Changes that we do not expect to impact the vast majority of users in practice.

We take backwards-compatibility seriously and work hard to ensure you can rely on a smooth upgrade experience.

We are keen for your feedback; please open an [issue](https://www.github.com/anthropics/anthropic-sdk-python/issues) with questions, bugs, or suggestions.

## Requirements

Python 3.7 or higher.
