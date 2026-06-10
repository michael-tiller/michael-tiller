# Michael Tiller

**Principal Engineer building at the junction of Unity and AI.** 16+ years shipping real-time games and systems; the last two putting LLMs *inside* the engine and building the tooling that makes AI-driven engineering trustworthy.

I automate the parts of engineering where correctness is declarative (SemVer, changelogs, release gates, schema validation) and verify the machine's output against ground truth, so the human keeps the part that is actually judgment.

🌐 [metagrue.com](https://metagrue.com) &nbsp;·&nbsp; 💼 [linkedin.com/in/metagrue](https://linkedin.com/in/metagrue) &nbsp;·&nbsp; ✍️ [AI Test Harness: How Claude Runs QA](https://metagrue.com/2026/05/25/ai-test-harness/)

### Unity + AI, in the engine

- **LAIRD**: ASCII roguelike running **12 specialized LLM agents in a live game loop** behind a deterministic event bus (every agent's output passes validation and fail-closed fallback before it can change game state). Three generate C# headlessly. Produced game, playable on [itch.io](https://llamabrain.itch.io/laird); more on [metagrue.com](https://metagrue.com).
- **[LlamaBrain](https://github.com/LlamaBrain/LlamaBrain)**: deterministic control plane for untrusted LLMs. Validation gates, byte-stable prompt contracts, hybrid RAG, JSON-schema structured output, deterministic A/B testing. 1,800+ tests, model-agnostic (llama.cpp/GGUF).

### AI dev tooling (Captain SDLC)

An AI-driven SDLC pipeline of independent OSS tools that share contracts, not code. The tools own correctness; the human owns taste.

- **[ai-test-harness](https://github.com/LlamaBrain/ai-test-harness)**: MCP-driven harness that boots a running Unity game and asserts real loaded state after save/load, instead of trusting AI-written mocks. Host-agnostic.
- **[claude-release](https://github.com/LlamaBrain/claude-release)**: Conventional Commits to SemVer to Keep-a-Changelog, with manifest-verified output and mechanical release gates.
- **[claude-interrogate](https://github.com/michael-tiller/claude-interrogate-src)**: Socratic, adversarial design-doc interrogation. MCP runtime and Claude Code plugin.
- **[parallel-burn](https://github.com/LlamaBrain/parallel-burn)**: measures multi-agent work by compression ratio, cache discipline, and subsidy multiplier. 225 tests, 100% core coverage.

### Unity systems

- **[MToolKit](https://github.com/michael-tiller/MToolKit)**: DI-first Unity runtime (VContainer / MessagePipe / R3), plugin dependency graph with cycle detection, ~2k tests.

### Where it started

- **[lostmud](https://github.com/michael-tiller/lostmud)**: the C89 MUD I have run since childhood. Still online roughly 30 years later.
