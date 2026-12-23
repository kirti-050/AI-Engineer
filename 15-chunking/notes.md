# Day 15: Chunking

## 1. Why Chunking?

Our knowledge base so far was tiny (6 lines, one embedding per line). Real documents are much bigger: a 700-page novel has about 7 lakh words, 20K lines and 1000 paragraphs, or a large code file.

Options like "one RAG entry for the whole novel", "one per page" or "one per two pages" are random guesses. We need a proper method for splitting a large knowledge base so every part gets its own embedding.

**Chunking = breaking a large document into smaller pieces (chunks), and each chunk gets its own vector.**

The different ways of doing it are called **chunking strategies**.

## 2. Chunking Strategies

### 2.1 Fixed-Size Chunking

Cut the text every N words/characters (e.g. every 50 words) and embed each piece.

**Problem: it is too strict and destroys meaning.**

Sentence: "The man who did the crime was John."

- Chunk 1: "The man who did the crime was"
- Chunk 2: "John."

Query: "Who did the crime?" -> Chunk 1 matches best, but it doesn't contain the answer. Chunk 2 has no similarity to the query, so it is never retrieved. The LLM can't answer.

Size problems:

- **Too small:** sentences lose their meaning.
- **Too big:** too many concepts in one chunk, so it's hard to find the meaningful part.

### 2.2 Separator-Based Chunking (Paragraph-Based)

1 paragraph = 1 chunk. This keeps meaning better.

**Problem:** paragraph lengths vary a lot. One author writes a 20-line paragraph, the next is 2000 lines.

- Chunk 1 = 20 lines (too small)
- Chunk 2 = 2000 lines (too big)

Same too small / too big problem.

### 2.3 Recursive Chunking

Uses a **list of separators** in priority order instead of just one.

1. First try the paragraph (end-line) separator.
2. If a chunk is still too big, split it with the next separator, like a full stop (.).
3. If it's still too big, go to the next separator, and so on.

This repeated splitting is **recursive splitting**.

Works for code too: split by functions/modules instead of paragraphs.

**Overlap:** consecutive chunks share some text so a broken sentence doesn't lose its meaning.

Sentence: "The man who did the crime was John."

Without overlap:

- Chunk 1: "The man who did the"
- Chunk 2: "crime was John."

With an overlap of 3 words:

- Chunk 1: "The man who did the"
- Chunk 2: "who did the crime was John."

Even when recursive splitting breaks a sentence, overlap saves most of the meaning.

### 2.4 Semantic Chunking

Split where the **meaning/topic changes**. No fixed size, no paragraphs, no overlap.

"We launched iPhone 18 today. It has a 200MP camera. Apple's revenue went up by 18%."

- Chunk 1: "We launched iPhone 18 today. It has a 200MP camera." (about the product)
- Chunk 2: "Apple's revenue went up by 18%." (about finance)

## 3. Summary Table

| Strategy | Splits by | Main problem |
|----------|-----------|--------------|
| Fixed-size | N characters/words | Breaks sentences, loses meaning |
| Separator-based | One separator (paragraph) | Chunks too small or too big |
| Recursive | List of separators + overlap | Still depends on size settings |
| Semantic | Change in meaning | More complex to set up |

## 4. Key Points to Remember

- There is **no single best** chunking strategy. It depends on your knowledge base and use case.
- You can even decide **not to chunk** if chunking would harm your data.
- Chunking quality affects RAG accuracy. We measure that with **evals** (coming later).
- Interview answer to "What is the best chunking strategy?": there isn't one, it depends on the use case. **Never name a specific strategy as "the best".**

## 5. Code (langchain-text-splitters)

Install: `pip install langchain-text-splitters`

- `CharacterTextSplitter`: used for fixed-size and paragraph-based chunking.
- `RecursiveCharacterTextSplitter`: used for recursive chunking. It already knows the separators for normal text, but not for code.

| Splitter | Settings | What it does |
|----------|----------|--------------|
| Fixed | `separator = ""`, `chunk_size = 100`, `chunk_overlap = 0` | cuts every 100 characters |
| Paragraph | `separator = "\n\n"`, `chunk_size = 100`, `chunk_overlap = 0` | splits at blank lines |
| Recursive | `chunk_size = 100`, `chunk_overlap = 20` | tries paragraph, then line, then sentence/word, with 20 characters of overlap |

Loop used to inspect each strategy:

```python
for i, chunk in enumerate(splitter.split_text(text), 1):
    print(f"\nChunk {i}:")
    print(chunk)
```

## 6. Things to Check in the Code

- **Section headers are copy-pasted.** All three say "1. FIXED-SIZE CHUNKING". The second should be "2. PARAGRAPH (SEPARATOR-BASED) CHUNKING" and the third "3. RECURSIVE CHUNKING".
- **`chunk_size` is in characters, not words or lines** (the default length function counts characters).
- **The paragraph splitter will warn** that some chunks are longer than 100. Each paragraph in your text is longer than 100 characters, and `CharacterTextSplitter` can't split further on `"\n\n"`. This is the "too big" problem in action.
- **Semantic chunking is not in `langchain-text-splitters`.** It needs an embedding model to detect topic changes (e.g. `SemanticChunker` in `langchain_experimental`), so it isn't part of this code.
