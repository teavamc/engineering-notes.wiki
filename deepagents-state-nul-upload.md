[All reports](https://github.com/teavamc/bugfix-reports/wiki) · [Deep Agents](https://github.com/teavamc/bugfix-reports/wiki/deepagents)

# A one-digit edit breaks a UTF-16LE upload

By [teavamc](https://github.com/teavamc/bugfix-reports)

Deep Agents SDK · 2026-12-15 · [Baseline 8a20d74](https://github.com/langchain-ai/deepagents/tree/8a20d7425e7364a36c47f05ef5062826d7dae08a/libs/deepagents) · Local verification, pending upstream review

I uploaded a file containing `ID=42` and replaced the digit `4` with `10`. The edit reported success. When I downloaded the file, it had grown from 10 bytes to 11 and could no longer be decoded as UTF-16LE.

## Before the fix

The file has no byte order mark. Each character in this sample takes two bytes. The first download still matches the upload exactly. The damage happens during the edit.

```text
                      I     D     =     4     2
Uploaded   10 bytes   49 00 44 00 3d 00 34 00 32 00
                                        ↓
Edited     11 bytes   49 00 44 00 3d 00 31 30 00 32 00
                                        └───┘
                                     ASCII "10"
```

*Figure 1. Measured bytes in hexadecimal. The edit replaces one byte (34) with two (31 30), leaving the final byte without a partner.*

[StateBackend.upload_files](https://github.com/langchain-ai/deepagents/blob/8a20d7425e7364a36c47f05ef5062826d7dae08a/libs/deepagents/deepagents/backends/state.py#L327-L353) accepts any input that decodes as UTF-8. The zero bytes in this example are legal UTF-8. The backend therefore treats the upload as editable text. Searching for `4` also returns a match.

## How I reproduced it

I ran this with `deepagents==0.7.53`. It uses a real LangGraph state channel and needs no model, API key or external store. The assertion fails on the published package.

```python
from langgraph.graph import StateGraph, START, END
from deepagents.backends import StateBackend
from deepagents.middleware.filesystem import FilesystemState

def check(state):
    backend = StateBackend()
    path = "/inventory.txt"
    data = "ID=42".encode("utf-16-le")
    [upload] = backend.upload_files([(path, data)])
    assert upload.error is None
    assert backend.download_files([path])[0].content == data
    edit = backend.edit(path, "4", "10")
    after = backend.download_files([path])[0].content
    print(edit.error, len(data), len(after), after.hex(" "))
    assert edit.error and after == data

g = StateGraph(FilesystemState)
g.add_node("check", check)
g.add_edge(START, "check")
g.add_edge("check", END)
g.compile().invoke({"files": {}})
```

## After the fix

I tested a local change that reuses the [StoreBackend upload rule](https://github.com/langchain-ai/deepagents/pull/7710). If an upload contains a NUL byte or fails UTF-8 decoding, both backends store it as base64. Their existing search and edit logic already handles that representation.

| Observation | Released StateBackend | Local change | StoreBackend control |
| --- | --- | --- | --- |
| Search for `4` | 1 match | 0 matches | 0 matches |
| Replace `4` with `10` | Success | Rejected | Rejected |
| Download | 11 bytes, invalid | 10 bytes, identical | 10 bytes, identical |

For an ordinary UTF-8 upload, both backends still produce `ID=102`. The change also treats valid UTF-8 uploads containing an intentional NUL as binary. That trade-off deserves review. It affects new uploads and overwrites only. It neither detects every possible encoding nor repairs existing files.

## Verification and limits

I used Python 3.12.1 on Windows, LangChain 1.6.0 and LangGraph 1.3.3. I ran the same tests against the baseline and local change with the same locked dependencies.

| Checks | Baseline | Local change |
| --- | --- | --- |
| Two backends × sync and async × three payloads | 10 passed, 2 failed | 12 passed |
| State, store, composite and utility tests | 329 passed, 3 failed | 332 passed |
| All backend unit tests | 1,216 passed, 19 failed | 1,219 passed, 16 failed |

One expected failure remained in the focused tests. The broader run had 107 skips and two expected failures on each side. I compared the JUnit results by test ID. Only the three new failing cases changed outcome. The same 16 filesystem, grep and symlink tests failed on both runs. I allowed loopback for the Windows asyncio event loop.

Ruff lint and formatting passed for all four changed files. The SDK type check reported the same two deprecation warnings on both revisions. I did not run the full SDK suite, external integrations or upstream CI.
