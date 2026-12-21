# Contributing

These guidelines are written to be adopted as a team's REST API standard. Each rule tells the reader what to do and
why. Where practice is genuinely split, the rule states the recommended option and notes the alternative, instead of
listing options without choosing one.

This file describes how the rules are written, so that every page reads the same way.

## Keyword levels

Every rule heading starts with one of five keywords. Each keyword maps to a requirement level from
[RFC 2119](https://www.rfc-editor.org/rfc/rfc2119).

| Keyword | Level | Use it when |
|---|---|---|
| **Always** | MUST | Breaking the rule causes incorrect behavior, interoperability problems or a security risk. |
| **Never** | MUST NOT | Doing the thing causes incorrect behavior, interoperability problems or a security risk. |
| **Prefer** | SHOULD | The rule is the right default, but there are valid reasons to depart from it in specific cases. |
| **Avoid** | SHOULD NOT | The thing is wrong by default, but there are valid reasons to do it in specific cases. |
| **Consider** | MAY | The rule is optional and helps in some situations. |

Pick the weakest level that is still true. **Always** and **Never** are only for rules that hold for every API
without exception. A practice that is good advice but not essential is **Prefer** or **Consider**.

Do not start rule headings with other verbs, such as "Use", "Ensure", "Implement" or "Do not", and do not phrase them
with "should". Rewrite them with one of the five keywords.
