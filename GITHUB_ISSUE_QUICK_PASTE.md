# Quick Paste for GitHub Issue

Go to: https://github.com/anthropics/claude-code/issues/new?template=bug_report.yml

Copy and paste the content below into each field:

---

## Title
```
[BUG] Panic at byte boundary when processing Chinese characters (UTF-8)
```

---

## What's Wrong?

Claude Code crashes with a fatal runtime panic when processing text containing Chinese (or other multi-byte UTF-8) characters. The error occurs when the application attempts to slice a string at a byte index that falls in the middle of a multi-byte character.

Error message:
```
thread '' (4654) panicked at /rustc/ed61e7d7e242494fb7057f2657300d9e77bb4fcb/library/core/src/str/mod.rs:833:21:
byte index 135 is not a char boundary; it is inside '释' (bytes 133..136) of 解的概念。相反，"是建设社会主义的锐利武器"作为概念依存元素，其完整意义依赖于对"总路线"的阐释——
```

The application terminates immediately with no graceful error handling.

---

## What Should Happen?

Claude Code should handle UTF-8 text correctly, ensuring that any string truncation or slicing operations respect character boundaries. When limiting text length, the application should:

1. Use character-aware truncation instead of byte-based slicing
2. Find the nearest valid UTF-8 character boundary before the target index
3. Handle multi-byte characters (Chinese, Japanese, Korean, emojis, etc.) without crashing

---

## Error Messages/Logs

```
thread '' (4654) panicked at /rustc/ed61e7d7e242494fb7057f2657300d9e77bb4fcb/library/core/src/str/mod.rs:833:21:
byte index 135 is not a char boundary; it is inside '释' (bytes 133..136) of 解的概念。相反，"是建设社会主义的锐利武器"作为概念依存元素，其完整意义依赖于对"总路线"的阐释——
note: run with RUST_BACKTRACE=1 environment variable to display a backtrace
fatal runtime error: failed to initiate panic, error 5, aborting
```

---

## Steps to Reproduce

1. Use Claude Code with the code-review plugin enabled
2. Process a pull request or code file that contains Chinese text (or other multi-byte UTF-8 characters)
3. Trigger functionality that creates inline comments with suggestions (e.g., using `/code-review` command)
4. The text being processed should exceed ~135 bytes and contain Chinese characters near that boundary
5. Claude Code will panic and crash with the above error

**Context:** This appears related to the inline comments feature in the code-review plugin (added in recent commits from Dec 17, 2025). The issue is triggered by text truncation logic that limits suggestion body text using byte indices instead of respecting UTF-8 character boundaries.

**Example text that triggers the issue:**
```
解的概念。相反，"是建设社会主义的锐利武器"作为概念依存元素，其完整意义依赖于对"总路线"的阐释
```

When this text is processed and truncated at byte index 135, it splits the character '释' and causes a panic.

---

## Claude Model
☐ Not sure / Multiple models

*Note: The issue is in string handling code, not model-specific*

---

## Is this a regression?
☐ Yes, this worked in a previous version

*Possibly related to recent code-review plugin updates (commits 2a61cb3, 1ed82e6, 5fe6120 from Dec 17, 2025)*

---

## Last Working Version
Unknown - requires testing with versions before the inline comments feature was added

---

## Claude Code Version
*Run `claude --version` and paste here*

---

## Platform
☐ (Select your platform)

---

## Operating System
☐ (Select your OS)

---

## Terminal/Shell
☐ (Select your terminal)

---

## Additional Information

### Technical Analysis

**Root Cause:** The panic occurs in Claude Code's Rust binary when it attempts to slice a string using byte indices without validating UTF-8 character boundaries.

**In UTF-8 encoding:**
- ASCII characters = 1 byte each
- Chinese/Japanese/Korean characters = typically 3-4 bytes each
- Emojis and special characters = 2-4 bytes each

When slicing at byte position 135, if that position falls in the middle of a multi-byte character (e.g., inside '释' at bytes 133-136), Rust's string slicing will panic.

**Suggested Fix:**

The binary needs to update string truncation logic to respect UTF-8 boundaries:

```rust
// ❌ WRONG - causes panic on multi-byte characters
let truncated = &text[..135];

// ✅ CORRECT - respects UTF-8 character boundaries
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
```

**Impact:**
- Severity: HIGH - Causes application crash with no recovery
- Affected users: Anyone using Claude Code with non-ASCII text (Chinese, Japanese, Korean, emoji, etc.)
- Affects: Code review workflows, inline comments feature, any text truncation operations

**Recent commits that may be related:**
- [2a61cb3](https://github.com/anthropics/claude-code/commit/2a61cb3) - Add inline comments with suggestions
- [1ed82e6](https://github.com/anthropics/claude-code/commit/1ed82e6) - Refine inline comment formatting, limit suggestion size
- [5fe6120](https://github.com/anthropics/claude-code/commit/5fe6120) - Allow committable suggestions up to 5 lines

The issue likely occurs in the Claude Code binary's implementation of inline comment creation when formatting/truncating suggestion bodies for the GitHub API.
