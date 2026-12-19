# Reading HTML for Bug Bounty

---

## Table of Contents

1. [Basic Page Skeleton and Text Tags](#1-basic-page-skeleton-and-text-tags)
2. [HTML Attributes](#2-html-attributes)
3. [Links and File Downloads](#3-links-and-file-downloads)
4. [Forms and Input Elements](#4-forms-and-input-elements)
5. [Security-Relevant Structures You Must Recognize](#5-security-relevant-structures-you-must-recognize)
6. [Other Elements Worth Reading](#6-other-elements-worth-reading)
7. [Quick Vulnerability Reading Table](#7-quick-vulnerability-reading-table)
8. [Key Takeaways](#8-key-takeaways)
9. [Quick Review Checklist](#9-quick-review-checklist)

---

## 1. Basic Page Skeleton and Text Tags

| Tag | Purpose |
|---|---|
| `<!DOCTYPE html>` | Tells the browser the page is written in HTML5 (enables standards mode). Placed at the very top of the file. |
| `<html>...</html>` | The outer container of the whole page. Can carry language info, e.g. `lang="en"` or `lang="tr"`. |
| `<head>...</head>` | Holds settings that are not displayed directly but are needed by the browser and search engines. Typically contains `<title>...</title>` (tab name) and `<meta charset="utf-8">` (prevents character corruption). |
| `<body>...</body>` | Contains the visible content the user sees on screen. |
| `<h1>`–`<h6>` | Headings (`h1` is the largest, `h6` the smallest). |
| `<p>...</p>` | Paragraph. |
| `<br>` (or `<br/>`) | Line break inside the same paragraph. |

---

## 2. HTML Attributes

Attributes are extra pieces of information placed inside a tag that define its behavior or identity.

| Attribute | Purpose |
|---|---|
| `id` | A unique identifier for a single element on the page, e.g. `<body id="top">`. |
| `class` | Applies shared styling (CSS) to multiple elements. |
| `style` | Writes CSS directly inside the tag, e.g. `style="color:red"`. |
| `title` | Shows a small tooltip when the mouse hovers over the element. |
| `data-*` | Custom attributes (e.g. `data-user-id="1337"`). Frequently used by JavaScript and often expose IDs, roles, or internal state. |

---

## 3. Links and File Downloads

- `<a href="...">...</a>`: Turns text, an image, or a file into a clickable link.
- `#`: An empty/placeholder link. `#top` scrolls to the element with `id="top"` on the same page.
- **Relative paths**: Values like `./download/logo.gif` or `./download/software.pdf` point to a file in a subdirectory relative to the current folder.
- `<a href="..." download>`: Forces the browser to download the target instead of navigating to it.

---

## 4. Forms and Input Elements

Forms are the structures used to collect user data and send it to the server.

### 4.1 The form container

```html
<form name="..." action="..." method="get|post">
```

- `name`: the name of the form.
- `action`: the target page/script that receives the data.
- `method`: the submission method (`GET` or `POST`).
- `GET` puts parameters in the URL, so they can leak through browser history, server logs, and the `Referer` header. Sensitive data should never travel via `GET`.

### 4.2 Input types

| Element | Description |
|---|---|
| `<input type="text">` | Single-line text box. |
| `<input type="email">`, `<input type="url">` | Boxes that expect an email address or URL format. This validation runs only in the browser and can be bypassed. |
| `<input type="password">` | Masked text input. Check the `autocomplete` attribute and whether the value is sent over `GET`. |
| `<input type="submit">`, `<input type="reset">` | Buttons that submit or clear the form. |
| `<textarea rows="3" cols="50">...</textarea>` | Multi-line text area (comments, feedback, etc.). |
| `<input type="checkbox">` | Checkbox that allows multiple selections. Checkboxes in the same group *may share the same* `name`; the server then receives multiple values (`name=a&name=b`). It is **radio buttons** that must share a `name` to be grouped. |
| `<input type="radio">` | Single-choice option; radios in one group share the same `name`. |
| `<select>` and `<option>` | Drop-down list. `selected` marks the default option. |
| `<input type="image" src="...">` | Submits the form using an image instead of a standard button. The click coordinates (`x`, `y`) are also submitted. |
| `<input type="file">` | File picker, see [File upload forms](#53-file-upload-forms). |
| `<table>`, `<tr>`, `<td>` | Legacy layout technique for arranging form elements into rows/columns. |

### 4.3 Client-side form attributes (not security controls) The following only affect the browser UI. An attacker can remove or ignore all of them by editing the request in a proxy:

| Attribute | Behavior |
|---|---|
| `required` | Browser refuses to submit an empty field. |
| `maxlength` | Limits typed characters in the UI. |
| `readonly` | Field cannot be edited, **but is still submitted** with the form. |
| `disabled` | Field cannot be edited and **is not submitted** by the browser, but an attacker can still add the parameter manually in the request. |
| `pattern`, `min`, `max`, `accept` | Browser-side validation only. |
| `formaction` | Overrides the form's `action` on a button. Worth checking when injecting markup. |

---

## 5. Security-Relevant Structures You Must Recognize

### 5.1 HTML comments (`<!-- ... -->`)

```html
<!-- TODO: remove /api/v1/debug-token before release -->
```

Developers often forget hidden paths, old forms, credentials, or hints inside comments.

### 5.2 Hidden and locked inputs (`hidden`, `readonly`, `disabled`)

```html
<input type="hidden" name="role" value="user">
<input type="text" name="discount" value="10" readonly>
```

A field being invisible or locked does **not** mean the server validates it. Try changing values like `role`, `price`, `discount`, or `user_id` (IDOR, business logic flaws, privilege escalation).

### 5.3 File upload forms

```html
<form action="/upload" method="POST" enctype="multipart/form-data">
  <input type="file" name="avatar" accept=".png,.jpg">
</form>
```

Use these to locate upload endpoints and to check whether the `accept` filter exists **only in the UI**. Test the server side: extension, MIME type, content, file size, and storage location.

### 5.4 Event handlers and embedding tags (XSS / HTML injection context)

```html
<img src="x" onerror="...">
<svg onload="..."></svg>
<a href="javascript:...">click</a>
```

Reading where your input lands (tag body, attribute value, `src`/`href`, inside a script block) determines which payload will work.

### 5.5 Frame, redirect, and base tags

```html
<iframe src="https://..."></iframe>
<meta http-equiv="refresh" content="0;url=https://...">
<base href="https://...">
```

These reveal external embeds, open redirect opportunities, and where relative links (`./...`) resolve to. If you can inject a `<base>` tag, relative script/link URLs can be hijacked to your own server.

### 5.6 Link security attributes (`rel`, `target`)

```html
<a href="https://..." target="_blank" rel="noopener noreferrer">...</a>
```

- `target="_blank"` opens the link in a new tab. Without `noopener`, the new page could access `window.opener` and redirect the original tab (**reverse tabnabbing**). Modern browsers apply `noopener` by default for `target="_blank"`, but older browsers and pages that explicitly set `rel="opener"` can still be affected.
- `noreferrer` also removes the `Referer` header, which matters when URLs contain tokens or sensitive parameters.

### 5.7 Client-side security header hint (`meta` CSP)

```html
<meta http-equiv="Content-Security-Policy" content="...">
```

Roughly shows which scripts and resources are allowed to run. The authoritative control is the **HTTP response headers**. Some directives (such as `frame-ancestors`) do not work in a `<meta>` CSP, so a missing header can still mean missing protection (e.g. clickjacking).

---

## 6. Other Elements Worth Reading

```html
<script src="/static/app.js"></script>
<script>var apiKey = "...";</script>
<script src="https://cdn.example.com/lib.js" integrity="sha384-..."></script>
<iframe src="..." sandbox="allow-scripts"></iframe>
<iframe srcdoc="..."></iframe>
<link rel="stylesheet" href="...">
<object data="..."></object> <embed src="...">
```

- **`<script src>` and inline `<script>`**: JavaScript files often leak API endpoints, keys, hidden parameters, and client-side logic. Always read them.
- **`integrity` (Subresource Integrity)**: if a third-party script has no `integrity` attribute, a compromised CDN could inject code.
- **`<iframe sandbox>`**: restricts what framed content can do; a loose or missing sandbox is worth noting. `srcdoc` embeds HTML directly and can be an injection sink.
- **`<form enctype="text/plain">`**: unusual enctype values can be relevant for CSRF testing.
- **HTML entity encoding**: check whether your input is HTML-encoded (`&lt;`), and in which context. The same input can be safe in one context and exploitable in another.

---

## 7. Quick Vulnerability Reading Table

| What You See in HTML | First Suspicion / Check |
|---|---|
| `<!-- ... -->` | Information leak, forgotten endpoint, or debug note |
| `<input type="hidden">` / `readonly` / `disabled` | Privilege/price/ID manipulation (IDOR, Business Logic) |
| `href=` / `action=` / `url=` parameter | Open Redirect or SSRF / path check |
| Input reflected inside a tag, attribute, or `src` / `href` | Reflected / Stored / DOM XSS context analysis |
| No token in an identity/transaction form | Possible CSRF (evaluate together with `SameSite` cookies and header protections) |
| `<form action="http://...">` | Plaintext transmission / downgrade risk |
| `<input type="file">` | Unrestricted file upload (server-side extension/MIME/content checks) |
| `<script src>` without `integrity`, or inline secrets | Third-party script risk, leaked keys/endpoints |
| `target="_blank"` without `rel` | Reverse tabnabbing (mostly mitigated in modern browsers) |
| `<iframe>` / missing framing protection | Clickjacking (confirm with `X-Frame-Options` / CSP `frame-ancestors` headers) |

---

## 8. Key Takeaways

**Where to look first in HTML:**

- `form` (`action`, `method`)
- `input` / `textarea` / `select` (`name`, `value`, `type`)
- `a` / `iframe` / `meta` targets
- `<!-- -->` comments

**Golden rule:** `required`, `maxlength`, `disabled`, and hidden fields are **not a security wall**. Always test for real by comparing:

1. **View Source** (raw HTML as sent by the server)
2. **DevTools Elements** (the processed, live DOM)
3. **Proxy traffic** (the actual requests and responses)

---

## 9. Quick Review Checklist

- [ ] **Page structure:** `<!DOCTYPE html>`, `<html>`, `<head>` (`<title>`, `<meta charset="utf-8">`), `<body>`
- [ ] **Content and links:** `<h1>`–`<h6>`, `<p>`, `<br>`, `<a href="...">`, relative paths (`./`)
- [ ] **Forms:** `<form action="..." method="get|post">`, `<input>`, `<textarea>`, `<select>`, `name`, `value`, `required`, `disabled`, `maxlength`
- [ ] **Attack surface:** `<!-- ... -->` comments, `type="hidden"` / `readonly` fields, `enctype="multipart/form-data"`, `iframe` / `meta` / `base`, and wherever your input is reflected
- [ ] Inline and external `<script>` files, `data-*` attributes, `rel`/`target` on links, `integrity` on third-party scripts
