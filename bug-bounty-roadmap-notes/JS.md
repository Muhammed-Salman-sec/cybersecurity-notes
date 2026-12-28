# JavaScript Basics for Bug Bounty

Study notes on the JavaScript I need to read and understand web applications.

> Only test systems you own or are explicitly authorized to test (lab environments or in-scope bug bounty targets).

## Contents

1. [Variables, Conditions, Loops, Functions](#1-variables-conditions-loops-functions)
2. [Objects, Arrays and JSON](#2-objects-arrays-and-json)
3. [DOM Access and Manipulation](#3-dom-access-and-manipulation)
4. [Events](#4-events)
5. [HTTP Requests with fetch](#5-http-requests-with-fetch)
6. [Cookies and localStorage](#6-cookies-and-localstorage)

## 1. Variables, Conditions, Loops, Functions

```javascript
const apiPath = "/api/v1";
let role = "user";

function checkPermission(user) {
  if (user.admin == true) {
    return "admin";
  }
  return role;
}

const roles = ["guest", "user", "editor"];
for (const r of roles) {
  console.log(`${apiPath}/${r}`);
}
```

- `const` creates a variable that cannot be reassigned. The contents of a `const` object or array can still change.
- `let` creates a variable that can be reassigned.
- `function` defines reusable code. `user` is the input passed to it.
- `if` runs its block only when the condition is true. `==` converts types before comparing (`1 == true` is true), while `===` does not.
- `return` ends the function and sends a value back.
- `for...of` visits each item in an array.
- `console.log` prints to the browser console (F12).
- Backticks create template literals. The loop prints `/api/v1/guest`, `/api/v1/user` and `/api/v1/editor`.

**Why it matters:** client-side code often reveals API paths and role names. Client-side permission checks can be bypassed, so authorization must be enforced on the server.

## 2. Objects, Arrays and JSON

```javascript
const response = {
  user: { id: 105, role: "user" },
  paths: ["/api/profile", "/api/internal-debug"]
};

const data = JSON.parse('{"debug":false}');
if (data.debug) {
  console.log(response.paths);
}
```

- `{ }` is an object: a group of named values. Objects can be nested.
- `[ ]` is an array: an ordered list.
- `JSON.parse` turns a JSON string into a JavaScript value.
- `response.paths` accesses a property. The block above does not run because `debug` is `false`.

**Why it matters:** responses and scripts may expose hidden endpoints or debug flags.

## 3. DOM Access and Manipulation

This is the core of DOM-based XSS.

```javascript
const source = decodeURIComponent(location.hash.slice(1));
document.getElementById("result").innerHTML = source;   // unsafe
document.getElementById("result").textContent = source; // safe
```

- `location.hash` is the part of the URL starting at `#`.
- `.slice(1)` removes the `#` character.
- `decodeURIComponent` decodes URL encoding such as `%20` or `%3C`.
- `document.getElementById` finds the element with the given `id`.
- `innerHTML` parses the string as HTML. A `<script>` tag inserted this way does not run, but `<img src=x onerror=alert(1)>` does.
- `textContent` treats the string as plain text.

**Why it matters:** look for user-controlled input (a *source*, e.g. `location.hash`) reaching a dangerous function (a *sink*, e.g. `innerHTML`).

## 4. Events

```javascript
const image = document.createElement("img");
image.src = "/broken-image.png";
image.onerror = () => {
  console.log("Fallback triggered");
};
```

- `document.createElement` creates a new element that is not yet on the page.
- Setting `src` starts loading the image, even before it is added to the page.
- `onerror` runs if loading fails. `() => {}` is an arrow function.

**Why it matters:** in XSS testing, a broken `src` combined with an `onerror` attribute is a classic way to trigger code execution.

## 5. HTTP Requests with fetch

```javascript
fetch("/api/my-account", {
  method: "GET",
  credentials: "include"
})
  .then(res => res.json())
  .then(data => console.log(data));
```

- `fetch` sends a request in the background without reloading the page.
- `GET` asks for data. `POST` is commonly used to send data.
- `credentials: "include"` sends cookies, including on cross-origin requests (subject to CORS and cookie rules).
- `.then` handles the result once it arrives. `res.json()` parses the body as JSON.

`XMLHttpRequest` is the older way to do the same thing and still appears in many applications.

## 6. Cookies and localStorage

```javascript
localStorage.setItem("session_example", "secret_value");
console.log(localStorage.getItem("session_example"));
console.log(document.cookie);
```

- `localStorage.setItem` stores data that persists after the tab is closed.
- `localStorage.getItem` reads it back.
- `document.cookie` returns the cookies visible to JavaScript. Cookies marked `HttpOnly` are not included.

**Why it matters:** if a site has XSS, anything in `localStorage` and any non-`HttpOnly` cookie can be read by the injected script.
