---
layout: post
title: "Context Engineering: What Comes After the Prompt"
date: 2026-12-01 09:00:00+0300
description: "What context engineering is, why more context is not automatically better, the techniques teams use to manage it, and what happens when an agent maintains its own context."
author: Selcuk Senturk
lang: en
tags: [llm, ai-agents, context-engineering, ml-systems]
categories: [computer-science]
published: true
giscus_comments: true
related_posts: true
toc:
  beginning: true
mermaid:
  enabled: true
  zoomable: true
---

Give a coding agent a bug to fix in a repository it has never seen. Before it writes a single line, something has to decide what it gets to read. The whole repository won't fit in its context window, and filling the window with as much as possible tends to make the results worse rather than better. It could be shown the README, the failing test, the last twenty commits, or the output of every command it has run so far. Each of those choices changes what the agent does next, and none of them touch the model's weights.

Making those choices well, on every call and for as long as a task runs, is what people now call context engineering. This post covers what it means, why more context is not free, the techniques teams use in practice, and what happens when you let an agent maintain its own context over many tasks.

## What context engineering means

The context is everything the model sees when it produces an answer. For a simple chatbot that is mostly a system prompt and a conversation. For an agent it also includes tool definitions, examples, retrieved documents, the results of every tool call so far, and any notes the application has kept. The weights are fixed once training ends. The context can change on every call.

Anthropic's engineering team describes context engineering as the next step after prompt engineering. Writing a prompt is a one-off task, while context has to be curated again each time the application decides what to send to the model, and that includes everything outside the prompt itself. [Rajasekaran et al., 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

The difference matters most for agents, because an agent's context is mostly made of things nobody wrote by hand. The team behind the Manus agent reported that a typical task takes around 50 tool calls, and that the ratio of input to output tokens is around 100 to 1. [Ji, 2025](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus) The model reads far more than it writes, and most of what it reads piles up during the task rather than being written by anyone. Deciding what to keep is a design problem in its own right.

You have probably done some of this already. A coding assistant that reads an `AGENTS.md` or `CLAUDE.md` file before touching a repository is being given context. So is a support bot that retrieves today's return policy before it answers, the example I followed through a whole system in [From ML Models to AI Systems]({% post_url 2026-09-12-from-ml-models-to-ai-systems %}).

There are good reasons to solve problems in the context rather than in the weights. You can read a context, so when the model does something odd you can see which instruction it followed. A change takes effect on the next call, without a training run. And you can remove a single item, such as a rule that turned out to be wrong, by deleting one line. The ACE paper, which comes up again at the end of this post, lists these as reasons to adapt contexts rather than weights. [Zhang et al., 2026](https://arxiv.org/abs/2510.04618)

## Why more context is not free

The tempting approach is to give the model everything that might be relevant, since modern context windows hold hundreds of thousands of tokens. In practice this works less well than it sounds.

Anthropic describes the model as having a limited attention budget. In a transformer every token attends to every other token, which gives n² pairwise relationships for n tokens, and models see far fewer very long sequences than short ones during training. Each additional token draws a little from that budget, so context behaves like a finite resource with diminishing returns. [Rajasekaran et al., 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

Chroma measured the effect directly. In their Context Rot report they tested 18 models, including GPT-4.1, Claude 4, Gemini 2.5 and Qwen3, and found that performance changed significantly with input length, even on simple tasks. [Hong et al., 2025](https://www.trychroma.com/research/context-rot) A few of their findings are worth knowing:

- A single distracting passage, one that looks relevant but isn't, lowered performance, and four distractors lowered it further.
- The less the relevant passage resembled the wording of the question, the faster performance fell as the input grew.
- Surprisingly, models did better when the surrounding text was shuffled into random sentence order than when it was a coherent document.

Position matters too. In _Lost in the Middle_, Liu and colleagues showed that answer quality depends on where the relevant information sits in a long context, not just on whether it is there. [Liu et al., 2024](https://aclanthology.org/2024.tacl-1.9/)

Long contexts also fail in recognizable ways. Drew Breunig gave four of them names. A hallucination or other error that makes its way into the context and keeps getting referenced is context poisoning. A context so long that the model leans on it instead of what it learned in training is context distraction. Irrelevant material that still influences the answer is context confusion, and parts of the context that contradict each other produce context clash. [Breunig, 2025](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html)

And every token costs money and time on every call. With an input-to-output ratio like Manus's 100 to 1, input tokens dominate the bill.

Anthropic sums up the goal as finding "the smallest possible set of high-signal tokens" that gets the job done. [Rajasekaran et al., 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) The same post is careful to add that minimal does not have to mean short, because the model still needs enough information to behave as intended. A long, precise rule can be all signal, and a short vague one can be none. The goal is to leave out what the model doesn't need while keeping everything it does.

## The basic techniques

LangChain groups the techniques into four strategies. You can write context to somewhere outside the window, select what to pull into it, compress what is already there, or isolate parts of a task in separate contexts. [LangChain, 2025](https://www.langchain.com/blog/context-engineering-for-agents) That grouping is useful, but before any of it come the parts you write by hand.

The examples in this section use [Pydantic AI](https://ai.pydantic.dev/) 2.77, a Python framework for building agents from the team behind Pydantic. Two scenarios run through them. One is a support assistant for an online store, and the other is the coding agent from the start of this post, which fixes failing tests. I tested every snippet against the library, with scripted models standing in for a real LLM. The in-memory dictionaries stand in for real services such as an order database.

### The parts you write by hand

The system prompt, the tool definitions and the examples are the fixed core of the context, and they are easy to get wrong in two opposite directions.

Anthropic describes system prompts as needing the right altitude. Too low, and engineers hardcode brittle, step-by-step logic that breaks the moment a case doesn't fit. Too high, and the prompt offers vague guidance that gives the model no concrete signal. The useful middle is specific enough to guide behavior and loose enough to leave room for judgment. [Rajasekaran et al., 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

Tools need the same care, because their names and descriptions are part of the context too. Anthropic recommends a minimal set of tools with clear, non-overlapping purposes, and offers a simple test. If a human engineer couldn't say for sure which tool to use in a given situation, the model can't either. An agent with both a `search_docs` and a `search_knowledge_base` tool, described in nearly the same words, has no reliable way to choose between them.

For examples, the advice is to show a few diverse, canonical cases of the behavior you want rather than a long list of edge-case rules.

Here is what the hand-written parts look like for the support assistant. The instructions say what the agent is for and what it must not do, without scripting every case. Each tool's docstring becomes the description the model sees, and the `Literal` type turns `topic` into a fixed list of choices, so the model can't ask for a policy that doesn't exist. [Pydantic AI, Function Tools](https://ai.pydantic.dev/tools/)

```python
from dataclasses import dataclass
from datetime import date
from typing import Literal

from pydantic_ai import Agent, RunContext


@dataclass
class Order:
    order_id: str
    purchase_date: date
    items: list[str]


@dataclass
class StoreDeps:
    orders: dict[str, Order]  # in production: your order service
    policies: dict[str, str]  # in production: your policy CMS


support_agent = Agent(
    "anthropic:claude-sonnet-5-5",
    deps_type=StoreDeps,
    instructions=(
        "You answer customer questions for an online store. "
        "Before answering, look up the order and the current policy with your tools. "
        "Never rely on memory for dates, prices or policy terms. "
        "If the tools can't give you what you need, say so and offer to pass the case to a person."
    ),
)


@support_agent.tool
def get_order(ctx: RunContext[StoreDeps], order_id: str) -> Order | str:
    """Look up an order by its ID. Returns the purchase date and the items."""
    return ctx.deps.orders.get(order_id, f"No order found with ID {order_id}.")


@support_agent.tool
def get_policy(ctx: RunContext[StoreDeps], topic: Literal["returns", "shipping", "warranty"]) -> str:
    """Return the current store policy for one topic."""
    return ctx.deps.policies[topic]
```

The order details and the policy text are not in the instructions at all. The agent loads them through tools only when a question needs them, which is the subject of the next section.

### Selecting what to load, and when

The classic way to select context is retrieval-augmented generation (RAG). The application searches a document collection for passages related to the request and adds them to the prompt before the model answers. [Lewis et al., 2020](https://arxiv.org/abs/2005.11401)

Agents add a second option, which is to retrieve just in time. Instead of loading documents up front, the agent keeps lightweight references such as file paths, saved queries or links, and uses tools to load the content only when it needs it. Claude Code combines the two approaches. `CLAUDE.md` files are loaded into the context at the start, while `glob` and `grep` let the agent find and open other files as the task requires, which also avoids the problem of a search index going stale while the code changes. [Rajasekaran et al., 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

Manus takes the same idea further and treats the file system as the agent's extended memory. Large observations can be dropped from the context as long as they can be restored. A web page's content can go once it has been read, for example, as long as its URL stays. [Ji, 2025](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)

For the coding agent, just-in-time loading takes two small tools. The agent lists the files that match a pattern, then reads only the lines it needs:

```python
from dataclasses import dataclass
from pathlib import Path

from pydantic_ai import ModelRetry, RunContext


@dataclass
class Workspace:
    repo: Path
    todo_file: Path


def list_files(ctx: RunContext[Workspace], pattern: str) -> list[str]:
    """List repository files that match a glob pattern, such as 'src/**/*.py'."""
    root = ctx.deps.repo.resolve()
    matches = (p.resolve() for p in root.glob(pattern))
    return sorted(str(p.relative_to(root)) for p in matches if p.is_file() and p.is_relative_to(root))[:200]


def read_file(ctx: RunContext[Workspace], path: str, start: int = 1, end: int = 200) -> str:
    """Read lines `start` to `end` of a repository file, with line numbers."""
    root = ctx.deps.repo.resolve()
    full = (root / path).resolve()
    if not full.is_relative_to(root) or not full.is_file():
        raise ModelRetry(f"{path} is not a file in the repository. Use list_files to find it.")
    lines = full.read_text().splitlines()[start - 1 : end]
    return "\n".join(f"{n}: {line}" for n, line in enumerate(lines, start))
```

Two details matter in practice. Both tools refuse paths outside the repository, because a model can produce `../` as easily as anything else. And instead of crashing the run, a bad path raises `ModelRetry`, which sends the message back to the model so it can try again with a valid path. [Pydantic AI, Advanced Tool Features](https://ai.pydantic.dev/tools-advanced/)

### Compressing what no longer needs to be there in full

Long tasks eventually fill the window no matter how carefully you select. The standard answer is compaction. When the conversation nears the limit, the model summarizes it and a new context starts from that summary.

Claude Code does this by keeping architectural decisions, unresolved bugs and implementation details, dropping redundant tool outputs, and carrying the five most recently accessed files into the new context. The hard part is deciding what to drop. Anthropic suggests tuning a compaction prompt for recall first, so nothing important is lost, and only then for precision. One of the lightest and safest forms of compaction is simply clearing old tool results that the agent no longer needs to see in full. [Rajasekaran et al., 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

In Pydantic AI, the `ProcessHistory` capability runs a function over the message history before every model request, including the requests inside a single run. [Pydantic AI, Messages and chat history](https://ai.pydantic.dev/message-history/) This function keeps the five most recent tool results and replaces older ones with a short placeholder:

```python
from dataclasses import replace

from pydantic_ai.messages import ModelMessage, ModelRequest, ToolReturnPart

KEEP_RECENT = 5


def clear_old_tool_results(messages: list[ModelMessage]) -> list[ModelMessage]:
    """Replace all but the most recent tool results with a short placeholder."""
    call_ids = [
        part.tool_call_id
        for message in messages
        if isinstance(message, ModelRequest)
        for part in message.parts
        if isinstance(part, ToolReturnPart)
    ]
    keep = set(call_ids[-KEEP_RECENT:])

    processed: list[ModelMessage] = []
    for message in messages:
        if isinstance(message, ModelRequest):
            message = replace(
                message,
                parts=[
                    replace(part, content=f"[Output cleared. Call {part.tool_name} again if you need it.]")
                    if isinstance(part, ToolReturnPart) and part.tool_call_id not in keep
                    else part
                    for part in message.parts
                ],
            )
        processed.append(message)
    return processed
```

It replaces content instead of deleting messages, so every tool call keeps a matching result. That matters because model providers reject a history in which a tool call has lost its result, and cutting a history at an arbitrary point can cause exactly that. For full summarizing compaction, Pydantic AI has built-in support described on its [Compaction](https://ai.pydantic.dev/capabilities/compaction/) page.

Clearing also has a cost that connects to the last technique in this section. Prompt caching needs an identical prefix, so changing an earlier message invalidates the cache from that message onward. That is a reason to clear in larger batches rather than one result at a time.

Compression has a cost that is easy to miss. Every summary throws something away, and you only find out later whether it mattered. This becomes a serious problem when a system compresses its own knowledge repeatedly, which is the subject of the last section.

### Writing notes outside the window

Instead of keeping everything in the context, an agent can write notes to a file and read them back when needed. Claude Code keeps a to-do list, and a custom agent might maintain a `NOTES.md` file.

Anthropic's most vivid example is Claude playing Pokémon. Across thousands of game steps, the agent kept notes on its progress (at one point, that it had spent the last 1,234 steps training a Pokémon toward a target level), maps of the areas it had explored, achievements it had unlocked, and which attacks worked against which opponents. After its context was reset, it read the notes and carried on. [Rajasekaran et al., 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

Manus uses notes for a second purpose. During a task it keeps a `todo.md` file and rewrites it as it checks items off, which keeps the current goals in the most recent part of the context. Over a task of around 50 tool calls, that stops the original plan from getting lost in the middle of a long history. The same team also recommends leaving failed actions and their error messages in the context instead of cleaning them up, because the evidence of a mistake is what lets the model avoid repeating it. [Ji, 2025](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)

In the coding agent, the to-do list is a tool. The model sends the whole list whenever it changes, the tool saves it to a file, and the tool's return value puts the current list at the end of the context:

```python
from pydantic import BaseModel


class TodoItem(BaseModel):
    task: str
    done: bool = False


def update_todo(ctx: RunContext[Workspace], items: list[TodoItem]) -> str:
    """Replace the to-do list for this task. Call it whenever you finish or add a step."""
    text = "\n".join(f"- [{'x' if item.done else ' '}] {item.task}" for item in items)
    ctx.deps.todo_file.write_text(text)
    return f"Current to-do list:\n{text}"
```

Because the list also lives in a file, it survives a context reset. A new session can pick up where the old one stopped by including the file in its first prompt.

### Isolating subtasks in their own context

Some tasks are too broad for one context. A research question might require reading dozens of sources, and putting all of them in one window would bury the actual question. The alternative is to split the work. A lead agent hands focused subtasks to sub-agents, each with a clean context. A sub-agent might use tens of thousands of tokens exploring, but it returns only a condensed summary, often 1,000 to 2,000 tokens, to the lead agent. [Rajasekaran et al., 2025](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents)

The lead agent stays focused on the overall task, and the detailed exploration never crowds its window.

In Pydantic AI, a sub-agent is simply another agent that a tool runs, a pattern the documentation calls agent delegation. [Pydantic AI, Multi-agent Applications](https://ai.pydantic.dev/multi-agent-applications/)

```python
from pydantic_ai import Agent

investigator = Agent(
    "anthropic:claude-sonnet-5-5",
    deps_type=Workspace,
    instructions=(
        "Answer one question about the repository by reading the relevant files. "
        "Reply with a summary of at most 200 words that names the files and line numbers you relied on."
    ),
    tools=[list_files, read_file],
)


async def investigate(ctx: RunContext[Workspace], question: str) -> str:
    """Hand a focused question about the code to a sub-agent and get back a short summary."""
    result = await investigator.run(question, deps=ctx.deps, usage=ctx.usage)
    return result.output
```

The investigator starts every run with an empty history, so the files it reads never enter the lead agent's context. Only its short answer does. Passing `usage=ctx.usage` counts the sub-agent's requests and tokens toward the lead agent's run, so usage limits set on the lead agent cover both.

### Keeping the prefix stable

The last technique is about cost and speed rather than quality. API providers such as OpenAI support prompt caching, which reuses the work already done for a prompt prefix seen on an earlier call. OpenAI's documentation says cache reuse requires the entire prefix to match, and recommends putting stable instructions and shared material first. [OpenAI](https://developers.openai.com/api/docs/guides/prompt-caching)

For agents the savings are large. The Manus team calls the cache hit rate the most important metric for a production agent, and at the time of their post, cached input tokens for Claude Sonnet cost $0.30 per million against $3 for uncached ones, a tenfold difference. They also list the small mistakes that break the cache. A timestamp at the start of the system prompt changes the prefix on every call. Editing earlier actions or observations instead of only appending new ones has the same effect, and so does serializing JSON with keys in an unpredictable order. For the same reason they avoid adding or removing tools in the middle of a task, since tool definitions sit near the front of the context. Instead, they restrict which tools the model may choose at each step. [Ji, 2025](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus)

Here is the coding agent with all of its parts assembled. Its instructions and tools are fixed when the agent is created, so they form the same prefix on every call. The `Caching` capability turns on prompt caching through a provider-independent setting, and has no effect on models that cache prompts automatically. [Pydantic AI, Capabilities](https://ai.pydantic.dev/capabilities/) Anything that changes per request, such as the task itself or today's date, goes into the prompt rather than the instructions.

```python
from pydantic_ai.capabilities import Caching, ProcessHistory

code_agent = Agent(
    "anthropic:claude-sonnet-5-5",
    deps_type=Workspace,
    instructions=(
        "You fix failing tests in a Python repository. "
        "Read only the files you need, using list_files and read_file. "
        "Keep the to-do list up to date with update_todo. "
        "For broad questions about the codebase, use investigate instead of reading many files yourself."
    ),
    tools=[list_files, read_file, update_todo, investigate],
    capabilities=[ProcessHistory(clear_old_tool_results), Caching()],
)

result = code_agent.run_sync(
    "Fix the failing test in tests/test_orders.py",
    deps=Workspace(repo=Path("."), todo_file=Path("TODO.md")),
)
print(result.output)
```

In practice this gives a simple layout for every call, with what never changes at the top and what changes every turn at the bottom:

```mermaid
flowchart TB
  subgraph stable["Stable prefix (cacheable)"]
    direction TB
    A["System prompt"]
    B["Tool definitions"]
    C["Examples and reference material"]
  end
  subgraph dynamic["Changes every turn"]
    direction TB
    D["Retrieved documents"] --> E["Conversation and tool results"] --> F["Notes and to-do list"] --> G["Current request"]
  end
  stable --> dynamic
```

## When the context has to learn

Everything so far is about a single task. Agents that handle many tasks face a different problem, which is carrying lessons from one task to the next.

The ACE paper, published at ICLR 2026 by researchers at Stanford, SambaNova and UC Berkeley, opens with a good example. [Zhang et al., 2026](https://arxiv.org/abs/2510.04618) An agent is asked how many playlists a user has. It writes a loop that requests ten pages from the music app's API and reports 10, but the test expected 23, because there were more pages. The fix is one rule (keep requesting pages until one comes back empty), and the agent needs somewhere to keep it so it doesn't make the same mistake on the next paginated API.

The natural approach is to let the model maintain its own instructions. It runs tasks, looks at its failures, and revises the context. The ACE authors point out two ways this goes wrong.

The first is brevity bias. Prompt optimizers tend to drift toward short, generic instructions. Gao and colleagues saw this when optimizing prompts for unit-test generation, where round after round produced nearly the same general instruction to write tests that check methods behave as expected. [Gao et al., 2025](https://arxiv.org/abs/2501.01329) The specific details that get dropped are exactly what an agent needs.

The second is context collapse, which is compression gone wrong. Some methods ask the model to rewrite its whole accumulated context at every step. The ACE authors measured this on the AppWorld agent benchmark [Trivedi et al., 2024](https://aclanthology.org/2024.acl-long.850/) with Dynamic Cheatsheet, a method that works this way. [Suzgun et al., 2025](https://arxiv.org/abs/2504.07952) After 60 steps the context had grown to 18,282 tokens and accuracy had risen from 63.7 to 66.7. At step 61, the model rewrote it into 122 tokens, and accuracy fell to 57.1, worse than not adapting at all.

ACE's answer is to never let the model rewrite the context. The context becomes a playbook of small, separate entries, each with its own ID and two counters recording how often it was judged helpful or harmful:

```text
[api-00007] helpful=3 harmful=0 :: Many APIs return results in pages. Keep requesting the next page until an empty page comes back.
```

Three roles maintain it. A Generator solves tasks with the playbook and reports which entries it used. A Reflector compares the attempt with the feedback, such as a failed test, works out what went wrong, and marks the entries it used as helpful or harmful. A Curator then proposes only new entries for what is missing. The new entries are merged into the playbook by ordinary code, and existing entries change only when their counters go up. No model ever gets the chance to summarize the playbook away.

```mermaid
flowchart LR
  T["Task"] --> G["Generator"]
  P[("Playbook")] --> G
  G -->|"answer + entries used"| F{"Feedback"}
  F --> R["Reflector"]
  R -->|"helpful / harmful"| U["Update counters<br/>(plain code)"]
  R -->|"lessons"| C["Curator"]
  C -->|"new entries"| M["Merge<br/>(plain code)"]
  U --> P
  M --> P
```

On AppWorld, with DeepSeek-V3.1 as the model, the base agent averaged 42.4 across the test splits. Optimizing its prompt with GEPA, a strong prompt optimizer, raised that to 46.4. [Agrawal et al., 2025](https://arxiv.org/abs/2507.19457) ACE reached 59.4 when it could see the correct answers during adaptation, and 57.2 offline and 59.5 online when it learned only from whether the code ran and the tests passed. The paper's ablation also isolates the central idea. On one test split, ACE averaged 70.3 with incremental updates and 56.9 when it rewrote the context instead, against 53.3 for the base agent.

The limits are just as instructive. ACE learns only as well as its feedback allows. On a financial entity-tagging task, without correct answers to compare against, online ACE scored 67.3, below the 70.7 of the model with no adaptation, and Dynamic Cheatsheet also fell below it. With no test to run on an entity label, the Reflector has nothing reliable to learn from. A self-improving context needs a trustworthy signal for what counts as a mistake.

The playbook does get long, which brings us back to the earlier sections. The paper's answer is caching. Because the playbook is the same on every call, 91.8% of ACE's input tokens were served from the cache in the authors' test with GPT-5.1, which cut the billed input-token cost by 82.6% compared with paying for every token.

## A short checklist

If you are building an LLM application or an agent, these are the questions I would ask about its context:

1. Is the system prompt at the right altitude, concrete enough to guide but not a brittle script?
2. Could a human tell which tool to use in every situation from the tool descriptions alone?
3. Is anything loaded up front that could be fetched just in time instead?
4. When the window fills up, what gets compressed, and has anyone checked what that compression loses?
5. Does the agent keep notes outside the window for anything that has to survive a long task?
6. Are stable parts at the start of the prompt, so caching works?
7. If the context changes over time, is the model allowed to rewrite it, or only to add to it?

## References

Links and publication details were checked on 1 December 2026. The code examples were tested with Pydantic AI 2.77.0.

1. Prithvi Rajasekaran, Ethan Dixon, Carly Ryan, and Jeremy Hadfield. **Effective context engineering for AI agents.** _Anthropic Engineering_, 29 September 2025. [Article](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents).

2. The LangChain Team. **Context Engineering.** _LangChain Blog_, 2 July 2025. [Article](https://www.langchain.com/blog/context-engineering-for-agents).

3. Drew Breunig. **How Long Contexts Fail.** 22 June 2025. [Article](https://www.dbreunig.com/2025/06/22/how-contexts-fail-and-how-to-fix-them.html).

4. Yichao 'Peak' Ji. **Context Engineering for AI Agents: Lessons from Building Manus.** _Manus Blog_, 18 July 2025. [Article](https://manus.im/blog/Context-Engineering-for-AI-Agents-Lessons-from-Building-Manus).

5. Kelly Hong, Anton Troynikov, and Jeff Huber. **Context Rot: How Increasing Input Tokens Impacts LLM Performance.** _Chroma Technical Report_, 14 July 2025. [Report](https://www.trychroma.com/research/context-rot).

6. Nelson F. Liu, Kevin Lin, John Hewitt, Ashwin Paranjape, Michele Bevilacqua, Fabio Petroni, and Percy Liang. **Lost in the Middle: How Language Models Use Long Contexts.** _Transactions of the Association for Computational Linguistics_, 12, 2024, pp. 157–173. [Published paper](https://aclanthology.org/2024.tacl-1.9/).

7. Patrick Lewis, Ethan Perez, Aleksandra Piktus, Fabio Petroni, Vladimir Karpukhin, Naman Goyal, Heinrich Küttler, Mike Lewis, Wen-tau Yih, Tim Rocktäschel, Sebastian Riedel, and Douwe Kiela. **Retrieval-Augmented Generation for Knowledge-Intensive NLP Tasks.** _NeurIPS_, 2020. [arXiv:2005.11401](https://arxiv.org/abs/2005.11401).

8. OpenAI. **Prompt caching.** OpenAI API documentation, accessed 1 December 2026. [Guide](https://developers.openai.com/api/docs/guides/prompt-caching).

9. Qizheng Zhang, Changran Hu, Shubhangi Upasani, Boyuan Ma, Fenglu Hong, Vamsidhar Kamanuru, Jay Rainton, Chen Wu, Mengmeng Ji, Hanchen Li, Urmish Thakker, James Zou, and Kunle Olukotun. **Agentic Context Engineering: Evolving Contexts for Self-Improving Language Models.** _International Conference on Learning Representations (ICLR)_, 2026. [Paper](https://proceedings.iclr.cc/paper_files/paper/2026/file/8a94ff6f922d995d7d3f4ebf4143e442-Paper-Conference.pdf) · [arXiv:2510.04618](https://arxiv.org/abs/2510.04618) · [Code](https://github.com/ace-agent/ace).

10. Mirac Suzgun, Mert Yuksekgonul, Federico Bianchi, Dan Jurafsky, and James Zou. **Dynamic Cheatsheet: Test-Time Learning with Adaptive Memory.** 2025. [arXiv:2504.07952](https://arxiv.org/abs/2504.07952).

11. Lakshya A Agrawal, Shangyin Tan, Dilara Soylu, Noah Ziems, Rishi Khare, Krista Opsahl-Ong, Arnav Singhvi, Herumb Shandilya, Michael J Ryan, Meng Jiang, et al. **GEPA: Reflective Prompt Evolution Can Outperform Reinforcement Learning.** _International Conference on Learning Representations (ICLR)_, 2026. [arXiv:2507.19457](https://arxiv.org/abs/2507.19457).

12. Shuzheng Gao, Chaozheng Wang, Cuiyun Gao, Xiaoqian Jiao, Chun Yong Chong, Shan Gao, and Michael Lyu. **The Prompt Alchemist: Automated LLM-Tailored Prompt Optimization for Test Case Generation.** 2025. [arXiv:2501.01329](https://arxiv.org/abs/2501.01329).

13. Harsh Trivedi, Tushar Khot, Mareike Hartmann, Ruskin Manku, Vinty Dong, Edward Li, Shashank Gupta, Ashish Sabharwal, and Niranjan Balasubramanian. **AppWorld: A Controllable World of Apps and People for Benchmarking Interactive Coding Agents.** _Proceedings of the 62nd Annual Meeting of the Association for Computational Linguistics_, 2024, pp. 16022–16076. [ACL Anthology](https://aclanthology.org/2024.acl-long.850/).

14. Pydantic. **Pydantic AI documentation** (version 2.77). Accessed 1 December 2026. [Documentation](https://ai.pydantic.dev/).
