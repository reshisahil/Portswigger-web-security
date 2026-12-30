# Cross-Site Scripting (XSS) – Fundamentals

## 1. What is XSS?

Cross-Site Scripting (XSS) is a web application vulnerability that allows attackers to inject malicious JavaScript into a webpage, which executes in another user's browser.

It generally occurs when an application handles untrusted input unsafely like it does not validate the user inputs properly eventually allows malicious url s inject in victim s browser and then ends up stealing login credentials by displaying fake login pages or stealing session cookies.

## 2. Types of XSS

### A. Reflected XSS
- Occurs when malicious input from an HTTP request is reflected in the server's response.
- Usually involves URL parameters or form inputs.
- An attacker can craft a malicious URL and trick a victim into opening it.
- JavaScript executes in the victim's browser when the vulnerable response is processed.
- or in simple words **lets say i found an xss vulnerability on a webpage, i injected a malicious link in a search bar and it gets reflected in the url alright now i take that url and send it to the victim, whne they click it the server allows it and display the webpage in the victim s browser**

### B. Stored XSS (Persistent XSS)
- Occurs when malicious input is stored on the server, usually in a database.
- The stored content is later displayed to other users.
- Every user who views the vulnerable content may be affected.

### C. DOM-Based XSS
- Occurs due to unsafe handling of user-controlled data in client-side JavaScript.
- Does not necessarily require the server to reflect the malicious input.
- Often involves unsafe DOM manipulation.
- **happens on the server side**

## 3. Sources and Sinks

**Sources:** Places where JavaScript receives potentially attacker-controlled data.

Examples:
- `location.search`
- `location.hash`
- `document.referrer`
- `window.name`

**Sinks:** Places where JavaScript uses or processes data.

Examples:
- `innerHTML`
- `outerHTML`
- `document.write()`
- `eval()`

Basic data flow:

`Source → Data Processing → Sink → Potential XSS`

## 4. HTML and JavaScript Contexts

XSS behaviour depends on where the input is reflected.

Common contexts:
- HTML body context
- HTML attribute context
- JavaScript context
- URL context

Understanding the context is essential when identifying and testing XSS vulnerabilities.

## 5. Potential Impact of XSS

Depending on the application and security controls, XSS may allow attackers to:
- Access sensitive information displayed on a webpage.
- Perform actions using the victim's authenticated session.
- Manipulate webpage content.
- Display fake login forms.
- Access readable session-related information.

**Note:** HttpOnly cookies cannot be directly accessed through JavaScript using `document.cookie`.

## 6. Prevention and Mitigation

- Apply context-aware output encoding.
- Avoid unsafe DOM manipulation.
- Prefer `textContent` over `innerHTML` when displaying plain text.
- Sanitize HTML when user-generated HTML is required.
- Implement Content Security Policy (CSP) as an additional security layer.
- Validate and handle untrusted input appropriately.

## 7. Key Takeaway

XSS is not simply about injecting JavaScript. It is about understanding how untrusted data travels through an application and how the browser interprets that data.
