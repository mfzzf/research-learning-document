---
name: research-learning-document
description: Create production-quality Chinese research learning documents from papers, docs, source files, transcripts, or broad technical topics. Use this skill whenever the user asks for a deep study report, learning document, beginner-friendly explanation, literature review, paper-based tutorial, "从零讲解", "小白能看懂", "研究学习报告", "详解某技术", "把资料整理成 Markdown", or wants a document with the same quality as the Transformer/Attention learning document. This skill emphasizes source-grounded research, first-use term explanations, smooth learning flow, LaTeX formulas, local figures/references, repeated review, and removal of all process/AI/instruction residue.
---

# Research Learning Document

Use this skill to turn a topic or a set of source materials into a polished, self-contained Chinese learning document. The expected output is not a quick summary. It is a production-quality study artifact that a motivated beginner can read from top to bottom without needing hidden context.

The guiding standard is:

> A reader with little background should be able to follow the document because every concept is introduced in the right order, every important term is explained on first use, formulas are tied to intuition, and sources are traceable.

## Core Principles

1. **Start from the learner's first object, not from expert vocabulary.**
   - For Transformer, the first object was raw text becoming tokens and vectors.
   - For another field, find the equivalent first object: a molecule, a request, a transaction, a pixel, a theorem, a dataset row, a code path, or a user action.

2. **Build a reading path before writing details.**
   - Begin with a reading map.
   - Move from concrete examples to abstractions.
   - Only introduce advanced variants after the base mechanism is stable.

3. **Explain every important term at first appearance.**
   - Define acronyms immediately: "KV cache is Key/Value cache..."
   - Explain symbols before relying on formulas.
   - Do not use "obvious", "as everyone knows", or unexplained jargon.

4. **Use source-grounded claims.**
   - Prefer original papers, official docs, standard textbooks, and primary project docs.
   - Download referenced papers when the task is paper-based and keep a local index.
   - Avoid unsupported claims for numbers, benchmarks, dates, or system behavior.

5. **Make formulas teachable.**
   - Give the formula.
   - Define each symbol.
   - Explain the intuition.
   - Show a tiny numerical example when it helps.
   - Connect the formula to time/space complexity or implementation if relevant.

6. **Separate concept, math, engineering, and optimization.**
   - Concept: what problem is being solved?
   - Math: what exact operation is performed?
   - Engineering: how is it executed in real systems?
   - Optimization: which bottleneck is being reduced?

7. **Remove all process residue.**
   - The final document must read like a learning document, not an agent transcript.
   - Remove references to AI, prompts, user instructions, DFS, "this draft", "I will", "as requested", "本文/本次" when they are meta-process rather than content.

## Standard Workflow

### Phase 1: Clarify the Artifact

Identify:

- Final file path and format, usually Markdown.
- Target reader background.
- Required depth: overview, course note, paper review, implementation guide, or production study report.
- Required sources: local PDFs, TeX, docs, websites, code, transcripts, datasets.
- Required assets: figures, diagrams, tables, formulas, citations, local references.

When the user gives a target file, edit that file. If a previous file is explicitly retired, do not recreate or maintain it.

### Phase 2: Gather and Parse Sources

For paper-based work:

1. Download the core paper PDFs and all cited papers that matter for the requested scope.
2. Store PDFs under a local `references/pdfs/` directory when appropriate.
3. Extract text to `references/text/` when useful.
4. Keep an index such as `references/notes/downloaded_papers_index.md`.
5. Extract or recreate important figures into an `assets/` directory.
6. Parse source TeX or appendices when available, especially for formulas, figure captions, and original terminology.

For web/doc-based work:

1. Use official docs or primary sources first.
2. Record URLs or local reference paths.
3. Distinguish stable facts from version-sensitive facts.

For code-based work:

1. Read the existing code structure first.
2. Trace the real data flow.
3. Explain code only after understanding the product or workflow it supports.

### Phase 3: Design the Learning Arc

Before drafting, write an internal chapter arc. A strong arc usually follows this shape:

1. **Reading map**: how the document is organized.
2. **Zero chapter**: the smallest concrete object and how it becomes computable.
3. **Core problem**: what the field/model/system is trying to solve.
4. **Base architecture or mechanism**: the canonical version.
5. **Math and formulas**: exact operations with intuition.
6. **Worked examples**: small enough to compute by hand.
7. **Complexity and limits**: time, space, stability, failure modes.
8. **Optimization variants**: grouped by bottleneck, not by name list.
9. **Training/operation/deployment**: how it runs in practice.
10. **Visualizations or case studies**: figures from sources or generated diagrams.
11. **Summary table**: compare methods and tradeoffs.
12. **Review and deeper appendix**: shapes, masks, losses, parameters, algorithms, routes, etc.
13. **References**: local and external sources.

The chapter order should reduce cognitive load. Do not introduce five acronyms in the reading map before defining the plain-language category they belong to.

### Phase 4: Write the Document

Use Markdown with LaTeX formulas.

Recommended top-level shape:

```markdown
# [Topic] 学习文档

## 阅读地图

## 0. [从最小输入到模型/系统入口]

## 1. [核心问题]

## 2. [原始/基础结构]

## 3. [关键公式与直觉]

...

## 参考资料
```

Use Chinese prose that is precise and calm. Avoid marketing language. Use tables when they clarify relationships, not as decoration.

### First-Use Term Rule

At the first meaningful appearance of a term, include:

- English full name if it is an acronym.
- Chinese translation.
- Plain-language role.
- Why it matters.

Example:

```markdown
**KV cache** 是 Key/Value cache，中文可译为键值缓存。它在推理阶段保存历史 token 已经算好的 key 和 value，避免每生成一个新 token 都重新计算整段历史。
```

### Formula Rule

For every important formula:

1. Put it in LaTeX.
2. Define tensor shapes or dimensions.
3. Explain the operation in words.
4. Explain why the formula has that form.
5. Add complexity if the formula implies a bottleneck.

Example sequence:

```markdown
$$
\operatorname{Attention}(Q,K,V)=
\operatorname{softmax}\left(\frac{QK^\top}{\sqrt{d_k}}\right)V.
$$

这里 $K^\top$ 表示转置，$d_k$ 是 query/key 的维度。...
```

### Optimization Variant Rule

Never list variants as isolated names. Group them by bottleneck:

- Reduces memory?
- Reduces bandwidth?
- Reduces quadratic sequence cost?
- Improves numerical stability?
- Improves training stability?
- Improves serving throughput?
- Adds parameter capacity without proportional compute?

For each variant, include:

- What bottleneck it targets.
- What it changes.
- What it does not change.
- Time/space impact.
- Tradeoff and failure risk.
- When to use it.

### Beginner Flow Rule

When a section feels dense, insert a bridge paragraph:

```markdown
到这一步，已经有了 [A]。接下来还缺 [B]，所以需要 [C]。
```

This keeps the document from becoming a pile of facts.

## Review Passes

After drafting, run these review passes before finalizing.

### Pass 1: Structure

Check:

- Does the document start from the smallest concrete object?
- Does each chapter depend only on concepts already introduced?
- Are advanced methods grouped by bottleneck?
- Are repeated sections consolidated?
- Is the final review chapter an organized appendix rather than random leftovers?

### Pass 2: First-Use Terms

Search for acronyms and technical terms. For each important one, confirm it is defined on first appearance.

Common examples:

- AI, ML, LLM, API, GPU, CPU
- embedding, token, tokenizer, logits, softmax
- cache, latency, throughput, bandwidth
- prefill, decode, batch, kernel, FLOPs
- loss, gradient, optimizer, schedule

Keep definitions short but concrete.

### Pass 3: Math and Shapes

Check:

- Integer IDs are not written as real-valued vectors.
- Embeddings and hidden states are real-valued tensors.
- Matrix multiplication shapes are valid.
- Symbols are defined close to first use.
- Time/space complexity matches the described operation.
- Units such as bytes, MiB, GiB, FP16 are explained when needed.

### Pass 4: Source and Asset Integrity

Validate:

- Every citation key has a definition.
- Every local reference path exists.
- Every image path exists.
- Important claims with numbers have a source.
- Figures are explained in surrounding text.

Useful local checks:

```bash
rg -n "^#|^##|^###" document.md
rg -n "TODO|FIXME|草稿|待补|DFS|提示词|指令|用户|本文|本次|这份文档" document.md
```

For Markdown integrity, verify code fences and formula fences are balanced.

### Pass 5: Remove Process Residue

The final document must not contain:

- AI-generation process language.
- User-instruction language.
- "DFS", "思考停顿", "我会", "用户要求", "这份文档", "本文/本次" when used as meta narration.
- Unresolved notes such as TODO, 待补, draft, placeholder.
- Raw citation artifacts that are not part of the final style.

Keep content language, not workflow language.

### Pass 6: Production Read

Read the introduction, first two chapters, one middle optimization chapter, and the final review chapter as a learner.

Ask:

- Would a beginner know what object is being discussed?
- Does each paragraph answer why the next concept is needed?
- Are examples concrete enough?
- Are tables doing real explanatory work?
- Are there abrupt jumps from concept to implementation?
- Does the document sound like a finished learning guide?

Revise until the answer is yes.

## Deliverable Expectations

At completion, report:

- File path of the final document.
- Major structural improvements.
- What was verified.
- Any remaining limitation, only if real.

Do not over-explain internal process in the final response. The artifact should carry the value.

