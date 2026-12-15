[All reports](https://github.com/teavamc/bugfix-reports/wiki) · [Deep Agents](https://github.com/teavamc/bugfix-reports/wiki/deepagents)

# How a failed read erased earlier conversation history

By [teavamc](https://github.com/teavamc/bugfix-reports)

Deep Agents SDK · 2026-12-15 · [Baseline 7a5037d](https://github.com/langchain-ai/deepagents/tree/7a5037def4127ee277ae9bd67e44c97cd72d76b8/libs/deepagents) · Local verification

I asked an agent to continue a conversation after saving its Markdown archive as UTF-16. The agent answered normally. When I reopened the archive, the entire first section was gone. Only the second section remained.

## Before the fix

| Step | What I observed in the file |
| --- | --- |
| First summary | The archive contains the first turn. |
| Save the same text as UTF-16 | I read it back as UTF-16 and verified the text was unchanged. |
| Second summary | The SDK tries UTF-8, fails to decode the existing file and writes the new section over it. |

The [sync and async archive paths](https://github.com/langchain-ai/deepagents/blob/7a5037def4127ee277ae9bd67e44c97cd72d76b8/libs/deepagents/deepagents/middleware/summarization.py#L1582-L1706) both start with an empty string. After a failed read the string stays empty. The next step interprets that value as permission to create a file, which replaces the previous contents on this backend.

## How I reproduced it

I used the published 0.7.53 package, two turns on one thread and a real temporary directory. The two models are deterministic test doubles. No API key or external storage is required.

```python
"""Deep Agents 0.7.53. Run locally, no keys needed."""
from pathlib import Path
from tempfile import TemporaryDirectory

from deepagents.backends import FilesystemBackend
from deepagents.middleware.summarization import SummarizationMiddleware
from langchain.agents import create_agent
from langchain_core.language_models.fake_chat_models import FakeMessagesListChatModel
from langchain_core.messages import AIMessage, HumanMessage
from langgraph.checkpoint.memory import InMemorySaver


with TemporaryDirectory() as root:
    backend = FilesystemBackend(root_dir=root, virtual_mode=True)
    recap = FakeMessagesListChatModel(responses=[AIMessage(content="recap")])
    agent = create_agent(
        model=FakeMessagesListChatModel(responses=[AIMessage(content=t) for t in ("done 1", "done 2")]),
        middleware=[SummarizationMiddleware(model=recap, backend=backend, trigger=("messages", 5), keep=("messages", 2))],
        checkpointer=InMemorySaver(),
    )

    def turn(tag):
        messages = [m for i in range(4) for m in (HumanMessage(content=f"{tag}-{i}"), AIMessage(content="OK"))]
        agent.invoke({"messages": [*messages, HumanMessage(content="Continue")]}, {"configurable": {"thread_id": "demo"}})

    turn("first")
    [archive] = Path(root).rglob("*.md")
    # Simulate a user saving the Markdown file as UTF-16 in a text editor.
    original = archive.read_bytes().decode("utf-8")
    assert "first-0" in original
    archive.write_bytes(original.encode("utf-16"))
    assert archive.read_bytes().decode("utf-16") == original

    turn("second")
    raw = archive.read_bytes()
    text = raw.decode("utf-16" if raw.startswith((b"\xff\xfe", b"\xfe\xff")) else "utf-8")
    print("first section retained:", "first-0" in text, "second section saved:", "second-0" in text)
    assert "first-0" in text, "Previous archive contents were overwritten"
```

The last assertion fails on 0.7.53. The same thing happened when I simulated a timeout on a valid UTF-8 archive, returned a permission error, returned no download response or supplied undecodable bytes.

## After the fix

In a local experiment I separated a confirmed missing file from an unsuccessful read. A fresh session still creates its archive. An existing session follows these paths.

```text
Read the session archive
  ├─ Valid text       → append the new section
  ├─ Empty or missing → write the first section
  └─ Read failed      → leave the file untouched
                        return the summary without an archive path
                        report that the new section was not saved
```

*Figure 1. The decision is made before any edit or write. A new session skips the read.*

I also tested what happens after the backend recovers. Each letter represents the section produced by one compaction.

| Turn | Read outcome | Archive after the turn | Result |
| --- | --- | --- | --- |
| A | Fresh session | A | Summary and archive path |
| B | Temporary read failure | A, byte for byte | Summary, warning and no path |
| C | Read succeeds | A + C | Summary and original archive path |

The failed turn is not automatically backfilled. Manual compaction reports the archival failure in its tool response. The change does not transcode a file or change the append strategy discussed in [#7643](https://github.com/langchain-ai/deepagents/issues/7643).

## Verification and limits

I used Windows, Python 3.12.1, LangChain 1.6.0 and LangGraph 1.3.3. I applied the same regression tests to both revisions.

| Scope | Baseline | Local change |
| --- | --- | --- |
| Two-turn checks across sync and async | 4 passed, 10 failed | 14 passed |
| Summarization and compact tool tests | 134 passed, 11 failed | 145 passed |
| Middleware and end-to-end tests, including the focused set | 1,151 passed, 11 failed, 2 expected failures | 1,162 passed, 2 expected failures |

Only the 11 regression cases changed outcome in the broader suite. Eight additional recovery checks and eight manual compaction checks passed locally. Ruff passed for all changed files. The SDK type check produced the same two deprecation warnings on both revisions.

I measured the Markdown archive on disk. I did not establish loss of checkpoints, run external services or test concurrent writers. A backend that misreports a read failure as `file_not_found` remains a risk.
