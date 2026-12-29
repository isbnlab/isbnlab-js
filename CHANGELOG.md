# Changelog

Releases of `isbnlab` (npm). Each version supports the ISBNLab API version given; the API's own changes are listed in its [documentation](https://www.isbnlab.com/api-information).

## 0.8.0 (2026-12-29, API 2.3.0)

Generated with OpenAPI Generator 7.29.0 (before: 7.14.0).

- **Changed:** a field the API sends as `null` is now `null`; it used to become `undefined`. The types already allowed both. Check for an empty field with `== null`, `?.` or `??`, not `=== undefined`.
- Each method has a `...RequestOpts()` variant that builds the request without sending it.

## 0.7.0 (2026-12-28, API 2.3.0)

- Needs Node.js 20 or later: Node.js 18 is past its end of life. The client's code has not changed.
- Development tools updated (vitest 5, vite 8, tsup 9, TypeScript 6), which clears their security advisories. The package still has no runtime dependencies.

## 0.6.0 (2026-12-28, API 2.3.0)

Additions only, nothing renamed or removed.

- Each entry in a book's `series.otherSeries` has `previousBook` and `nextBook`: the `SeriesBook` before and after this one in that series, `undefined` when there is none.

## 0.5.0 (2026-12-08, API 2.2.0)

Additions only, nothing renamed or removed.

- `Author`, `Publisher`, `Subject` and `Genre` have an integer `id`, so a `find...()` result can be followed to the `get...()` method of its type.
- `getPublishersByPrefix()` takes a registrant prefix with or without hyphens (`978-0-7653`, `97807653`) or a whole ISBN; each publisher in the result carries the prefix that matched.

## 0.4.0 (2026-12-07, API 2.1.0)

- `searchBooks()` returns up to 10 books a page as short records (id, ISBNs, work ID, title, authors, covers, link; other fields `undefined`); get full books with `getBookByIsbn()` or `getBooksByIsbns()`.
- The client no longer refuses a `limit` above 10 locally: the server applies the plan's cap.

## 0.3.1 (2026-12-03)

- No code changes: the first release published with npm trusted publishing.

## 0.3.0 (2026-11-25)

- `getBooksByIsbns()`: several books by ISBN in one request (up to 25 ISBNs on Standard, 100 on Pro, 500 on Business).

## 0.2.0 (2026-11-16)

- Books carry `otherEditionsCount`, and covers carry `sizes`.
- Helpers for the plan headers that name fields left out on a lower plan: `restrictedFields()` and `upgradeUrl()`.

## 0.1.0 (2026-11-11)

- First release.
