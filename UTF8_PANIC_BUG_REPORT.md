# Bug Report: UTF-8 Panic When Processing Chinese Characters

## Issue Information for GitHub

Use this information when filing the bug report at:
https://github.com/anthropics/claude-code/issues/new?template=bug_report.yml

---

### Title
```
[BUG] Panic at byte boundary when processing Chinese characters (UTF-8)
```

### What's Wrong?

Claude Code crashes with a fatal runtime panic when processing text containing Chinese (or other multi-byte UTF-8) characters. The error occurs when the application attempts to slice a string at a byte index that falls in the middle of a multi-byte character.

**Error message:**
```
thread '' (4654) panicked at /rustc/ed61e7d7e242494fb7057f2657300d9e77bb4fcb/library/core/src/str/mod.rs:833:21:
byte index 135 is not a char boundary; it is inside '释' (bytes 133..136) of 解的概念。相反，"是建设社会主义的锐利武器"作为概念依存元素，其完整意义依赖于对"总路线"的阐释——
note: run with RUST_BACKTRACE=1 environment variable to display a backtrace
fatal runtime error: failed to initiate panic, error 5, aborting
```

The application terminates immediately with no graceful error handling.

### What Should Happen?

Claude Code should handle UTF-8 text correctly, ensuring that any string truncation or slicing operations respect character boundaries. When limiting text length, the application should:

1. Use character-aware truncation instead of byte-based slicing
2. Find the nearest valid UTF-8 character boundary before the target index
3. Handle multi-byte characters (Chinese, Japanese, Korean, emojis, etc.) without crashing

### Error Messages/Logs

```
thread '' (4654) panicked at /rustc/ed61e7d7e242494fb7057f2657300d9e77bb4fcb/library/core/src/str/mod.rs:833:21:
byte index 135 is not a char boundary; it is inside '释' (bytes 133..136) of 解的概念。相反，"是建设社会主义的锐利武器"作为概念依存元素，其完整意义依赖于对"总路线"的阐释——
note: run with RUST_BACKTRACE=1 environment variable to display a backtrace
fatal runtime error: failed to initiate panic, error 5, aborting
```

**Panic location:** Rust stdlib `/library/core/src/str/mod.rs:833:21`
**Character:** '释' (Chinese character, 3 bytes in UTF-8: bytes 133-136)
**Attempted slice index:** 135 (falls inside the multi-byte character)

### Steps to Reproduce

1. Use Claude Code with the code-review plugin enabled
2. Process a pull request or code file that contains Chinese text (or other multi-byte UTF-8 characters)
3. Trigger functionality that creates inline comments with suggestions (e.g., code review with the `/code-review` command)
4. The text being processed likely exceeds ~135 bytes and contains Chinese characters near that boundary
5. Claude Code will panic and crash with the above error

**Note:** This issue is likely triggered by:
- The inline comments feature in the code-review plugin (added in recent commits)
- Text truncation logic that limits suggestion body text
- Any code path that performs byte-based string slicing without UTF-8 boundary validation

**Minimal reproduction context:**
```
Text containing Chinese characters like:
"解的概念。相反，"是建设社会主义的锐利武器"作为概念依存元素，其完整意义依赖于对"总路线"的阐释"

When this text is processed and truncated at byte index 135, it splits the character '释' and causes a panic.
```

### Claude Model
Not sure / Multiple models (the issue is in string handling, not model-specific)

### Is this a regression?
Possibly yes - this appears related to recent changes in the code-review plugin (commits from Dec 17, 2025):
- Commit 2a61cb3: "Add inline comments with suggestions to code-review plugin"
- Commit 1ed82e6: "Refine inline comment formatting: no Bug prefix, summary first, limit suggestion size"
- Commit 5fe6120: "Allow committable suggestions up to 5 lines"

### Last Working Version
Unknown (requires testing with versions before the inline comments feature)

### Claude Code Version
(You should run `claude --version` and fill this in)

### Platform
(Select your platform: Anthropic API / AWS Bedrock / Google Vertex AI)

### Operating System
(Select your OS)

### Terminal/Shell
(Select your terminal)

---

## Technical Analysis

### Root Cause

The panic occurs in Claude Code's Rust binary when it attempts to slice a string using byte indices without validating UTF-8 character boundaries.

**Problematic code pattern (likely in the binary):**
```rust
// ❌ WRONG - causes panic on multi-byte characters
let truncated = &text[..135];
```

In UTF-8 encoding:
- ASCII characters = 1 byte each
- Chinese/Japanese/Korean characters = typically 3-4 bytes each
- Emojis and special characters = 2-4 bytes each

When slicing at byte position 135, if that position falls in the middle of a multi-byte character (e.g., inside '释' at bytes 133-136), Rust's string slicing will panic because it's not a valid character boundary.

### Suggested Fix

The Claude Code binary needs to update its string truncation logic to respect UTF-8 boundaries:

```rust
// ✅ CORRECT - respects UTF-8 character boundaries

// Option 1: Find the last valid character boundary before the limit
fn safe_truncate(text: &str, max_bytes: usize) -> &str {
    if text.len() <= max_bytes {
        return text;
    }

    // Find the last character boundary before max_bytes
    let mut idx = max_bytes;
    while idx > 0 && !text.is_char_boundary(idx) {
        idx -= 1;
    }
    &text[..idx]
}

// Option 2: Use character indices instead of byte indices
fn truncate_by_chars(text: &str, max_chars: usize) -> String {
    text.chars().take(max_chars).collect()
}

// Option 3: Use char_indices for precise control
fn truncate_before_byte_limit(text: &str, byte_limit: usize) -> &str {
    text.char_indices()
        .take_while(|(idx, _)| *idx < byte_limit)
        .last()
        .map(|(idx, ch)| &text[..idx + ch.len_utf8()])
        .unwrap_or(text)
}
```

### Related Code

The issue appears to be in the Claude Code binary's implementation of inline comment creation, specifically when:
- Formatting suggestion bodies for GitHub API
- Limiting text output to fit API constraints
- Truncating strings for display purposes

**Recent relevant commits in the plugin repository:**
- [2a61cb3](https://github.com/anthropics/claude-code/commit/2a61cb3): Add inline comments with suggestions
- [1ed82e6](https://github.com/anthropics/claude-code/commit/1ed82e6): Refine inline comment formatting, limit suggestion size
- [5fe6120](https://github.com/anthropics/claude-code/commit/5fe6120): Allow committable suggestions up to 5 lines

### Impact

**Severity:** HIGH - Causes application crash with no recovery

**Affected users:**
- Anyone using Claude Code with non-ASCII text (Chinese, Japanese, Korean, emoji, etc.)
- Code review workflows with the inline comments feature
- Any feature that processes and truncates text containing multi-byte UTF-8 characters

### Additional Context

Similar UTF-8 handling issues were addressed in earlier versions:
- CHANGELOG v2.0.68 mentions fixes for "IME support for languages like Chinese, Japanese, and Korean"
- Previous fixes for "word navigation treating entire CJK text sequences as a single word"

This suggests the codebase has been actively working on UTF-8 support, but this string slicing issue was missed.

---

## Files to Investigate (For Anthropic Developers)

The fix should be in the Claude Code Rust binary source (not in the plugin repository). Locations to check:

1. **Inline comment creation code** - where GitHub API requests are built
2. **Text formatting/truncation utilities** - any string slicing for length limits
3. **Suggestion body generation** - code that creates the `body` parameter for inline comments
4. **Output limiting** - any code that truncates logs, error messages, or display text

---

**Repository:** https://github.com/anthropics/claude-code
**Report Date:** 2025-12-18
**Reported By:** (Your name/handle)
