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

## Examples

- Use one fictional API throughout: `https://api.example.com`, with resources such as `/v1/orders`, `/v1/customers`
  and `/v1/products`. Use `example.com` domains for any other URL
  ([RFC 2606](https://www.rfc-editor.org/rfc/rfc2606)).
- Use ```` ```http ```` blocks for whole requests and responses, starting with the request line or the status line.
  Use ```` ```json ```` blocks for a body shown on its own.
- JSON must be valid: no comments, no trailing commas and no `...` placeholders. Explain parts of an example in the
  text below the block.
- Examples follow every other convention in this file, including camelCase property names, `/v1/` in paths and
  Problem Details error bodies.
- Use realistic but clearly fictional data. Never use real personal data, credentials or tokens.

## Standards references

When a rule depends on a standard, link to it on [rfc-editor.org](https://www.rfc-editor.org). Cite the current
version, not the one it replaced.

| Topic | Cite | Instead of |
|---|---|---|
| HTTP semantics, methods, status codes and headers | [RFC 9110](https://www.rfc-editor.org/rfc/rfc9110) | RFC 7231, RFC 2616 |
| Caching | [RFC 9111](https://www.rfc-editor.org/rfc/rfc9111) | RFC 7234 |
| Error responses | [RFC 9457](https://www.rfc-editor.org/rfc/rfc9457) | RFC 7807 |
| Date and time format | [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) | |
| URI syntax | [RFC 3986](https://www.rfc-editor.org/rfc/rfc3986) | |
| `PATCH` method | [RFC 5789](https://www.rfc-editor.org/rfc/rfc5789) | |
| JSON Patch | [RFC 6902](https://www.rfc-editor.org/rfc/rfc6902) | |
| Custom header names | [RFC 6648](https://www.rfc-editor.org/rfc/rfc6648) | |

## Language

- Use American English, for example "optimize", "behavior" and "color".
- Write short, direct sentences. Refer to "the API", "the server" and "clients" rather than "you" or "we".
- Spell out an abbreviation the first time it appears on a page. HTTP, URL, URI, API, JSON and REST need no
  explanation.

## One rule, one home

Each rule lives on exactly one page. When another page touches the same topic, it links to the rule instead of
repeating it. If two pages contain the same rule, keep it on the page where readers would look for it first, and
replace the other copy with a link.

## Technical positions

These positions apply on every page. A rule or example that contradicts one of them is a bug.

| Topic | Position |
|---|---|
| Versioning | Put the major version in the path, for example `/v1/orders`. Backward-compatible, additive changes do not change the version. Header or media type versioning can be described as an alternative, not as the default. |
| Unknown fields | Clients ignore unknown fields in responses. Servers ignore unknown fields in requests by default; rejecting them with `400 Bad Request` is an opt-in that the API documents. |
| Naming | camelCase for JSON property names and query parameters. Lowercase kebab-case plural nouns for path segments, for example `/v1/order-items`. |
| Dates and times | [RFC 3339](https://www.rfc-editor.org/rfc/rfc3339) strings in UTC with a `Z` suffix, for example `2026-12-25T14:30:00Z`. |
| Errors | Every `4xx` and `5xx` response has a [Problem Details](https://www.rfc-editor.org/rfc/rfc9457) body with the media type `application/problem+json`. |
| Headers | Use a standard header where one exists. Custom header names have no `X-` prefix ([RFC 6648](https://www.rfc-editor.org/rfc/rfc6648)). |
