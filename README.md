# XSS Context & Payload Selection Cheat Sheet

A practical reference for understanding where user-controlled input lands, how the browser interprets it, and why one cross-site scripting (XSS) payload may work when another does not.

Use these examples in local labs or authorized assessments. Examples assume no restrictive CSP or sanitization unless stated otherwise. They are illustrative, not universal payloads.

## 1. Start with the context, not the payload

Submit a unique marker such as `XSS12345`. Locate it in the raw HTTP response (Burp), the live DOM (DevTools Inspector), and, where relevant, client-side JavaScript.

Ask:

1. What characters immediately precede and follow my input?
2. Is my input being interpreted as HTML, an attribute, JavaScript, a URL, or plain text?
3. Did the server insert it, or did client-side JavaScript process it?
4. What syntax must remain valid after insertion?
5. Do encoding, sanitization, CSP or Trusted Types affect the result?

## 2. Quick reference

| Context | What to look for | What to understand |
| --- | --- | --- |
| HTML body | `<div>MARKER</div>` | New HTML elements can be parsed directly. |
| Quoted attribute | `value="MARKER"` | The matching quote delimits the attribute. |
| Unquoted attribute | `value=MARKER` | Whitespace and tag delimiters affect parsing. |
| JavaScript string | `let x = 'MARKER';` | JavaScript string and statement boundaries matter. |
| Textarea / title | `<textarea>MARKER</textarea>` | Ordinary markup is treated as text until the matching closing tag. |
| HTML DOM sink | `el.innerHTML = input` | HTML is parsed, but inserted script elements are inert. |
| JavaScript sink | `eval(input)` | Input is interpreted as JavaScript. |
| Plain text sink | `el.textContent = input` | Input is not interpreted as HTML. |
| URL attribute | `href="MARKER"` | URL scheme, element type and navigation behavior matter. |

## 3. Context examples

### HTML body

Look for input between an opening and closing element:

```html
<div>Search results for: XSS12345</div>
```

A basic proof in server-generated HTML is `<script>alert(1)</script>`. No existing tag or attribute needs to be closed. This differs from inserting the same string through `innerHTML`.

### Quoted HTML attributes

```html
<input value="XSS12345">
```

A script tag alone remains inside the quoted value. Identify the actual delimiter (single or double quote) and whether it is encoded. A harmless structural test is to check whether a new attribute or element can be introduced in a local lab. Inspect the parsed element rather than assuming the raw string became markup.

### Unquoted HTML attributes

```html
<input value=XSS12345>
```

Unlike quoted values, whitespace can terminate an unquoted value. Check the parsed attribute boundaries. Do not assume the rules for quoted attributes apply.

### JavaScript strings

```html
<script>
  const search = 'XSS12345';
</script>
```

The marker is data inside a JavaScript string. A new HTML tag is not normally the appropriate starting point. Examine the string delimiter, escaping, and surrounding statement. Remember that inline scripts are first processed by the HTML parser and then by the JavaScript parser.

### Textarea and title

```html
<textarea>XSS12345</textarea>
```

A literal `<script>` inside the textarea is text, not a script element. The matching closing tag changes the parsing context. The same general distinction applies to `title` elements. Do not confuse these with ordinary HTML body text.

### DOM-based HTML insertion

```javascript
results.innerHTML = userInput;
```

In a local lab, compare these inputs:

```html
<script>alert(1)</script>
<img src="data:," onerror="alert(1)">
```

The first creates an inert script element when assigned through `innerHTML`. The second can execute an event handler when the invalid image fails to load, provided policy permits it. This illustrates why payload choice depends on the insertion mechanism.

### JavaScript execution sinks

```javascript
eval(userInput);
```

This sink interprets its argument as JavaScript rather than HTML. In a lab, `alert(1)` is a basic proof; HTML tags are unnecessary. String arguments to `setTimeout` and `setInterval` can also be interpreted as code.

### Plain text insertion

```javascript
results.textContent = userInput;
```

HTML-like input is displayed as text. This assignment alone is not an XSS execution sink. Investigate subsequent processing separately if the text is later reused in another context.

### URL attributes

```html
<a href="XSS12345">Open link</a>
```

Determine whether the input controls the entire URL or only a component, and whether navigation requires interaction. URL parsing is distinct from HTML parsing. Inspect scheme validation and the element's behavior. An arbitrary URL or open redirect is not automatically XSS.

## 4. Server response versus live DOM

| Observation | Server-side reflected XSS | Typical DOM-based XSS |
| --- | --- | --- |
| Raw response | Contains reflected input | May not contain input |
| Live DOM | May contain injected markup | May contain injected markup |
| Unsafe processing | Server builds unsafe HTML | Client-side code processes untrusted input unsafely |
| Execution | Browser | Browser |

DOM-based XSS can also use server-reflected input. Reflection alone does not determine the root cause. Stored XSS describes persistence of input and can likewise involve client-side processing.

## 5. Recognize sources and sinks

A **source** supplies data; a **sink** consumes it. A source is not automatically attacker-controlled, and a sink is not automatically vulnerable.

Common sources: URL query parameters, fragments, `document.referrer`, message events, storage, and API responses.

| Sink | Interpretation / concern |
| --- | --- |
| `innerHTML`, `outerHTML`, `insertAdjacentHTML()` | HTML parsing |
| `document.write()` | Document parsing; behavior depends on timing and context |
| `eval()`, `Function()` | JavaScript interpretation |
| String-based `setTimeout()` / `setInterval()` | JavaScript interpretation |
| `setAttribute()` | Depends on attribute; event and URL attributes require care |
| `textContent`, `createTextNode()` | Plain text at insertion |

Trace the actual data flow from source to sink, including transformations and validation.

## 6. When a test fails

| Observation | Possible explanation |
| --- | --- |
| Marker missing from response | Not reflected there; inspect client-side processing. |
| `<` appears as `&lt;` in raw HTML | HTML encoding may keep it as text in this context. |
| Element exists but no script runs | Inert insertion, CSP, missing event, or other execution restriction. |
| Element or attribute disappears | Sanitization or browser parsing behavior. |
| JavaScript syntax error | Input disrupted the surrounding grammar. |
| Console returns the assigned string | Assignment succeeded; execution is not established. |
| CSP violation | Inspect the blocked directive and resource or execution type. |

URL encoding is transport encoding, not a universal XSS defense. HTML entity decoding does not automatically cause decoded text to be reparsed as markup. Track each decoding and parsing stage separately.

## 7. Evidence and remediation

Distinguish reflection, HTML injection, and demonstrated JavaScript execution. Record the request, raw response, relevant live DOM, source-to-sink path, policy restrictions, and any required user interaction. A console-only experiment demonstrates browser behavior, not an application vulnerability by itself.

Prefer context-appropriate output encoding, safe DOM APIs, validated URLs, and vetted HTML sanitization when markup is required. Avoid dynamic code evaluation with untrusted input. CSP and Trusted Types provide additional protection but do not replace safe data handling.

## 8. Browser parsing: the missing mental model

HTML source is not the DOM. The browser tokenizes markup, constructs nodes, and may subsequently run JavaScript that changes those nodes. A string can pass through several interpreters during its lifetime.

```mermaid
flowchart TD
    A[Untrusted data] --> B[Application transformations]
    B --> C[HTML parser or DOM API]
    C --> D[Text node]
    C --> E[HTML element or attribute]
    E --> F[URL or JavaScript interpretation where applicable]
    F --> G[Browser policy and runtime behavior]
```

| Parsing state | Example | Important distinction |
| --- | --- | --- |
| Data | `<p>MARKER</p>` | Markup can become elements. |
| RCDATA | `<title>MARKER</title>` | Character references are recognized; ordinary tags remain text. |
| RAWTEXT | `<style>MARKER</style>` | CSS content is not ordinary HTML. |
| Script data | `<script>MARKER</script>` | HTML tokenization precedes JavaScript interpretation. |
| Comment | `<!-- MARKER -->` | Content is not an ordinary rendered element. |
| Attribute value | `<input value="MARKER">` | Delimiters and attribute semantics matter. |
| Template content | `<template><p>MARKER</p></template>` | Content is initially inert, but later use matters. |

The parser can repair malformed markup, insert implicit elements and normalize attribute names. DevTools may serialize a DOM differently from the original response. Do not mistake serialization for the exact bytes sent by the server.

### Nested contexts

```html
<button onclick="showMessage('MARKER')">Show</button>
```

There are three layers: the HTML attribute, the JavaScript event handler and the JavaScript string. Encoding appropriate to one layer is not necessarily appropriate to another. Prefer removing inline handlers and passing data through safe APIs rather than trying to compose multiple escaping schemes manually.

### Additional contexts worth recognizing

| Context | Example | What to investigate |
| --- | --- | --- |
| Template literal | ``const label = `MARKER`;`` | Whether data is embedded in source or assigned as a runtime value. |
| Object literal | `const obj = {name: "MARKER"};` | Property names, values and serialization. |
| JSON | `{"name":"MARKER"}` | Content type and downstream consumers. JSON reflection alone is not XSS. |
| CSS | `<style>.item { color: MARKER; }</style>` | CSS grammar and actual impact; CSS injection is not automatically XSS. |
| SVG | `<svg><text>MARKER</text></svg>` | Namespace, embedding mode and browser behavior. |
| iframe srcdoc | `<iframe srcdoc="MARKER">` | Nested HTML document, sandboxing and origin. |
| Framework template | `{{ name }}` | Default escaping, raw HTML rendering and framework-specific semantics. |
| Data attribute | `<div data-name="MARKER">` | Whether subsequent code reads and reinterprets the value. |

## 9. Encoding is not sanitization

| Representation | Interpretation |
| --- | --- |
| `%3C` | URL percent encoding |
| `&lt;` | HTML named character reference |
| `&#60;` | HTML decimal character reference |
| `&#x3c;` | HTML hexadecimal character reference |
| `\u003c` | JavaScript Unicode escape in applicable grammar |
| `\x3c` | JavaScript hexadecimal escape in applicable grammar |

These representations are not interchangeable. A URL decoder does not generally decode HTML entities, and an HTML parser does not generally decode percent escapes in text nodes.

Example: the response `<p>&lt;b&gt;hello&lt;/b&gt;</p>` creates a text node containing `<b>hello</b>`, not a bold element. If later code takes that text and assigns it to `innerHTML`, it introduces a new parsing operation. The safety of the first operation does not guarantee the safety of the second.

Record the input, raw response, DOM value and subsequent consumer separately. Use harmless markers to establish transformations rather than assuming a particular encoding pipeline.

## 10. DevTools investigation workflow

1. Use a unique, non-executable marker for each input field.
2. In Network or an intercepting proxy, identify the response containing the marker and its content type.
3. Compare View Source with the Elements/Inspector panel. Inspect text nodes and attribute values separately.
4. For dynamic content, use a DOM mutation breakpoint on the relevant element to identify the code responsible for the change.
5. Inspect the call stack and local variables to establish where the data originated and how it was transformed.
6. Record console errors, policy violations and whether the relevant application action actually occurred.
7. Reproduce through the normal application interface. A manual console assignment is a browser experiment, not proof of an application vulnerability.

Useful read-only inspection commands for a local training page:

```js
const el = document.querySelector('#results');
console.log(el?.outerHTML);
console.log(el?.textContent);
console.log(el?.getAttribute('title'));
console.log(el?.childNodes);
```

`getAttribute()` and a DOM property can differ. For example, an anchor's `href` property may resolve a relative URL to an absolute URL, while `getAttribute('href')` returns the attribute value.

### Evidence ladder

| Observation | What it establishes |
| --- | --- |
| Marker in request | Input was submitted. |
| Marker in response | Server returned the data. |
| Marker in DOM | Browser contains the data. |
| Harmless new element | HTML interpretation occurred. |
| Unsafe source-to-sink path | A potentially vulnerable data flow exists. |
| Application-driven execution | JavaScript execution is demonstrated under the tested conditions. |

## 11. Browser controls and remediation

| Control | What it does | What it does not establish |
| --- | --- | --- |
| CSP | Restricts script execution and other resource types according to policy. | That unsafe input handling has been fixed. |
| Trusted Types | Enforces typed values at covered injection sinks in supporting browsers. | That every policy or transformation is safe. |
| HttpOnly | Restricts JavaScript access to a cookie. | That XSS cannot act within the user's session. |
| HTML sanitization | Removes or neutralizes disallowed markup according to a policy. | Safety after arbitrary subsequent transformations. |
| Contextual output encoding | Keeps untrusted data in the intended syntactic context. | Safety if data is later reinterpreted in a different context. |

For a CSP violation, record the effective directive, blocked operation, and whether the policy is enforcing or report-only. A blocked image request is different from a blocked inline event handler. Do not infer which one occurred without the console message.

### Prefer safe construction

```js
// Unsafe when input is untrusted:
results.innerHTML = input;

// Appropriate when the intended output is plain text:
results.textContent = input;
```

For links, validate the parsed URL against an explicit allowed-scheme and destination policy appropriate to the application. For rich text, use a maintained sanitizer with a narrowly defined configuration. Avoid dynamic evaluation of untrusted strings. Review framework escape hatches such as React's `dangerouslySetInnerHTML` and Vue's `v-html`.

## 12. Common misconceptions

| Claim | Correction |
| --- | --- |
| Every reflected string is XSS. | Reflection is not execution. |
| Every script element executes. | Insertion mechanism and policy matter. |
| DOM XSS is always absent from HTTP responses. | Reflected data can feed client-side sinks. |
| Stored XSS and DOM XSS are mutually exclusive. | Persistence and processing mechanism are different dimensions. |
| Encoding once makes data safe everywhere. | Encoding must match the eventual context. |
| A console alert proves an application is vulnerable. | The application must provide the relevant untrusted data flow. |
| A failed alert proves safety. | Dialog restrictions, parsing and policy can affect results. |
| Frameworks eliminate XSS. | Unsafe rendering APIs and application code still matter. |

## 13. Practice: identify the context

Assume these are isolated training examples. Predict the interpretation before revealing the answer.

### Exercise 1: ordinary HTML versus text

```html
<p>&lt;b&gt;MARKER&lt;/b&gt;</p>
```

Does this create a bold element?

<details><summary>Answer</summary>

No. The character references become characters in a text node. They are not retokenized as markup during this parse.

</details>

### Exercise 2: textarea

```html
<textarea><b>MARKER</b></textarea>
```

Is the marker bold?

<details><summary>Answer</summary>

No. The textarea uses RCDATA parsing; the ordinary markup is text.

</details>

### Exercise 3: runtime value versus source code

```js
const name = new URLSearchParams(location.search).get('name');
results.textContent = name;
```

Does a value containing JavaScript syntax become code?

<details><summary>Answer</summary>

No. It is a runtime string assigned to a text sink. This data flow does not interpret the string as code or markup.

</details>

### Exercise 4: dynamic markup

```js
results.innerHTML = '<b>MARKER</b>';
```

What does this prove?

<details><summary>Answer</summary>

It demonstrates HTML fragment parsing. The constant string is not itself a vulnerability, and creation of an element does not establish JavaScript execution.

</details>

### Exercise 5: JSON

```json
{"displayName":"<b>MARKER</b>"}
```

Can you classify this as XSS from the response alone?

<details><summary>Answer</summary>

No. Determine how the response is delivered and consumed. A text-only renderer and an HTML renderer have different behavior.

</details>

### Exercise 6: nested context

```html
<button onclick="showMessage('MARKER')">Show</button>
```

Which languages are involved?

<details><summary>Answer</summary>

HTML attribute parsing followed by JavaScript event-handler interpretation, including a JavaScript string. The nested contexts must be considered separately.

</details>

## 14. Reporting checklist

- [ ] Identify the input source and whether another user can influence it.
- [ ] Record the original request and response, redacting sensitive data.
- [ ] Identify the exact parsing context and insertion mechanism.
- [ ] Record relevant transformations, browser policies and user interaction.
- [ ] Distinguish reflection, HTML injection and confirmed execution.
- [ ] Explain the root cause and propose a context-appropriate fix.
- [ ] Retest the original data flow after remediation.

### Glossary

**Source:** origin of data. **Sink:** operation consuming data. **Context:** syntactic environment in which data is interpreted. **Tokenization:** conversion of input into parser tokens. **Serialization:** conversion of DOM nodes into markup. **Inert:** content that does not execute in its current state. **Mutation:** change to the DOM. **Output encoding:** representing data safely for a specific context. **Sanitization:** enforcing an allowed content policy.

## 15. Further reading

- [PortSwigger Web Security Academy: Cross-site scripting contexts](https://portswigger.net/web-security/cross-site-scripting/contexts)
- [PortSwigger: DOM-based XSS](https://portswigger.net/web-security/cross-site-scripting/dom-based)
- [OWASP Cross Site Scripting Prevention Cheat Sheet](https://cheatsheetseries.owasp.org/cheatsheets/Cross_Site_Scripting_Prevention_Cheat_Sheet.html)
- [MDN: Element.innerHTML](https://developer.mozilla.org/en-US/docs/Web/API/Element/innerHTML)

These references are suggested further reading; this guide has not been independently browser-tested.

- [WHATWG HTML parsing specification](https://html.spec.whatwg.org/multipage/parsing.html)
- [MDN: Content Security Policy](https://developer.mozilla.org/en-US/docs/Web/HTTP/CSP)
- [MDN: Trusted Types API](https://developer.mozilla.org/en-US/docs/Web/API/Trusted_Types_API)
