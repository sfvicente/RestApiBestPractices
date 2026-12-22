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

## Page structure

- `#` is the page title, followed by a short paragraph on what the page covers.
- `##` is a group of related rules, for example `## Custom headers guidelines`.
- `###` is a single rule.
- `####` is a sub-heading inside a rule, such as a named example. Use it sparingly.

Headings use sentence case. HTTP methods, status codes, header names and other literal values are formatted as code,
for example `PATCH`, `404 Not Found` and `Cache-Control`.

## Rule template

Every rule follows the same shape:

````markdown
### Always <state the rule in one sentence>
One or two short paragraphs: what the rule requires and why it matters. If the rule has an exception, state it here.

**Example**
```http
GET /v1/orders/1234 HTTP/1.1
Host: api.example.com
```

**Recommendations**
- Practical points that go beyond the rule itself.

**See also**: links to related rules on other pages.
````

- **Heading**: one sentence that starts with a keyword and states the rule. No full stop at the end.
- **Explanation**: required. Keep it short; the heading already says what to do, so focus on why.
- **Example**: required. Show the correct form. Where it helps, also show the wrong form under a separate
  **Avoid** label.
- **Recommendations**: optional. Do not restate the rule.
- **See also**: optional.

Do not add `Tags:` lines, `<br>` spacers or other labels such as "Key Points" or "Guideline". Separate rules with a
single blank line.
