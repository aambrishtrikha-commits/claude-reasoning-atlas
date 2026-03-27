# Claude Reasoning Atlas

A research-driven map of Claude's reasoning capabilities — where it excels, where it struggles, what triggers different thinking modes, and how to route tasks accordingly.

> This is not a benchmark. It's a field guide built from thousands of real interactions.

## The Map

### Tier 1: Claude Excels (>90% quality, first attempt)

| Domain | Specifics | Why It Works |
|--------|-----------|-------------|
| Code generation | Python, TypeScript, SQL, React | Massive training data, clear success criteria |
| Document analysis | Summarization, extraction, comparison | Strong reading comprehension + long context |
| Structured output | JSON, XML, tables, formatted documents | Pattern matching + format compliance |
| Explanation | Complex topics → simple language | Built-in teaching ability |
| Translation | Between languages, between formats | Strong multilingual + format understanding |
| Editing | Grammar, style, tone adjustment | Clear before/after comparison |

### Tier 2: Claude is Good (70-90%, may need refinement)

| Domain | Specifics | Common Failure Mode | Fix |
|--------|-----------|-------------------|-----|
| Strategic analysis | Business, market, competitive | Generates plausible but generic insights | Add specific constraints + data |
| Creative writing | Stories, scripts, marketing copy | "AI voice" — generic, predictable | Provide examples of desired voice |
| Math reasoning | Multi-step problems | Arithmetic errors in long chains | Ask to verify + show work |
| System design | Architecture, schema, API design | Over-engineers, adds unnecessary complexity | Constrain: "simplest solution that works" |
| Debugging | Finding bugs in provided code | Misses context-dependent bugs | Provide full context + error output |

### Tier 3: Claude Struggles (<70%, requires significant steering)

| Domain | Specifics | Why It Fails | Workaround |
|--------|-----------|-------------|-----------|
| Precise counting | "How many words/chars/items?" | Tokenization ≠ word boundaries | Use code execution instead |
| Spatial reasoning | Grid puzzles, physical layout | No visual/spatial model | Describe positions explicitly |
| Self-knowledge | "What can you do?" | Training data mismatch with current capabilities | Provide capability list in context |
| Temporal reasoning | Complex date math, scheduling | Calendar logic is hard for LLMs | Use tools for date calculations |
| Adversarial inputs | Trick questions, logical traps | Pattern-matches to similar (wrong) patterns | Add: "Watch for trick questions" |

## Thinking Mode Triggers

Claude operates in distinct reasoning modes. The right trigger activates the right mode.

| Trigger Phrase | Mode Activated | Best For |
|---------------|---------------|----------|
| "Think step by step" | Analytical | Math, logic, debugging |
| "Think deeply about this" | Extended reasoning | Complex strategy, architecture |
| "Be concise" | Compression | Summaries, quick answers |
| "Consider multiple perspectives" | Divergent | Strategy, risk analysis |
| "What could go wrong?" | Adversarial/critical | Testing, security review |
| "Explain like I'm a beginner" | Pedagogical | Documentation, tutorials |
| No explicit trigger | Default conversational | General Q&A |

## Failure Pattern Catalog

### Pattern: The Confident Wrong Answer
- **Symptom**: Claude states incorrect information with high confidence
- **Trigger**: Obscure factual question within training data gaps
- **Fix**: Add `S-hal` gene: "If uncertain, say so. Never guess at facts."

### Pattern: The Over-Helper
- **Symptom**: Claude adds unrequested features, over-explains, over-engineers
- **Trigger**: Vague prompts with no constraints
- **Fix**: Add `C-len` + explicit scope: "Only do X. Nothing else."

### Pattern: The Format Drift
- **Symptom**: Output starts in requested format, then gradually deviates
- **Trigger**: Long outputs (>1000 words) without format reinforcement
- **Fix**: Repeat format requirements mid-prompt or use XML structure

### Pattern: The Sycophant
- **Symptom**: Claude agrees with user even when user is wrong
- **Trigger**: User states incorrect information confidently
- **Fix**: Add: "Correct me if my assumptions are wrong"

### Pattern: The Context Amnesia
- **Symptom**: Claude forgets instructions from early in a long conversation
- **Trigger**: 50+ turn conversations, important rules only stated once
- **Fix**: Repeat critical rules periodically, or use system prompt

## Research Methodology

Each mapping in this atlas is based on:
- Minimum 50 test cases per domain
- Controlled variations (same task, different prompting strategies)
- Quality scored on 1-5 scale by human evaluator
- Failure modes documented with reproducible examples

## Topics

`claude` `research` `reasoning` `ai` `anthropic` `capabilities` `llm` `benchmark` `analysis`

## License

MIT

## Author

Research by [Ankit Ambrish Trikha](https://github.com/aambrishtrikha-commits) — mapping AI cognition through systematic observation.
