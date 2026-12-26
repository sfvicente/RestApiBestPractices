# REST API Best Practices

This project is a collection of best practices and guidelines for REST API design and development.

## How to read these guidelines
Each rule starts with a keyword that says how strictly it applies:

| Keyword | Meaning |
|---|---|
| **Always** / **Never** | Required. Breaking the rule causes incorrect behavior, interoperability problems or a security risk. |
| **Prefer** / **Avoid** | The recommended default. Depart from it only for a specific, documented reason. |
| **Consider** | Optional. Useful in some situations. |

The keywords map to the MUST, SHOULD and MAY levels of [RFC 2119](https://www.rfc-editor.org/rfc/rfc2119). See [CONTRIBUTING.md](CONTRIBUTING.md) for how the rules are written and the positions they share.

## Fundamentals
- [Introduction to REST](Docs/Fundamentals/IntroductionREST.md)
- [REST APIs](Docs/Fundamentals/RESTAPIs.md)
- [Resources](Docs/Fundamentals/Resources.md)
- [HTTP Status Codes](Docs/Fundamentals/HTTPStatusCodes.md)
- [Idempotence](Docs/Fundamentals/Idempotence.md)

## Guidelines
- [Design Principles](Docs/DesignPrinciples.md)
- [Naming Conventions](Docs/NamingConventions.md)
- [Resources](Docs/Resources.md)
- [Operations](Docs/Operations.md)
- [HTTP Communication](Docs/HTTPCommunication.md)
- [HTTP Status Codes](Docs/HTTPStatusCodes.md)
- [Message Content](Docs/MessageContent.md)
- [Error Handling](Docs/ErrorHandling.md)
- [Search & Filtering](Docs/SearchAndFiltering.md)
- [Sorting](Docs/Sorting.md)
- [Pagination](Docs/Pagination.md)
- [Data Formats](Docs/DataFormats.md)
- [HTTP Headers](Docs/HTTPHeaders.md)
- [Compatibility and Versioning](Docs/CompatibilityAndVersioning.md)
- [Caching](Docs/Caching.md)
- [Performance](Docs/Performance.md)
- [Rate Limiting](Docs/RateLimiting.md)
- [Hypermedia](Docs/Hypermedia.md)
- [Security](Docs/Security.md)