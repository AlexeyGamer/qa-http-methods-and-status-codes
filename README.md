# qa-http-methods-and-status-codes
Learning HTTP: an overview of methods (OPTIONS, HEAD) and status codes, tested in Postman with screenshots
# HTTP Methods and Status Codes: Learning Project

A learning repository covering HTTP beyond the basic CRUD methods:
**OPTIONS**, **HEAD**, the structure of **status codes** and the
**JSON** format. Requests are sent in Postman against the public
fake API JSONPlaceholder, results are captured in screenshots.

## What JSON Is

**JSON** (JavaScript Object Notation) is a text format for exchanging
data. It stores data as key–value pairs: strings in double quotes,
numbers, booleans, null, objects and arrays.

    {
      "id": 1,
      "title": "updated post title",
      "userId": 1
    }

Key points:

- All strings use double quotes — single quotes don't work.
- No trailing comma after the last pair and no comments — the two
  most common reasons for invalid JSON.
- JSON is not an object: it is text. An object appears after parsing
  (serialization works the other way around).
- In APIs, JSON is the standard format for request and response
  bodies: what Postman sends and what the server returns is JSON.

## Overview of Other Methods

The basic CRUD methods (GET, POST, PUT, PATCH, DELETE) are covered
in separate repositories. This project adds two more:

### OPTIONS

Asks the server which methods and communication options are allowed
for a given resource.

    OPTIONS https://jsonplaceholder.typicode.com/posts/1

Result: **204 No Content** — no body at all, only headers, including
`Allow`, which lists the methods the endpoint supports. The value of
this request is in the headers, not the body.

### HEAD

Same as GET, but the server returns only the response headers,
without the body.

    HEAD https://jsonplaceholder.typicode.com/posts/1

Result: **200 OK** with an empty body. Status and headers are
identical to GET — a cheap way to check that a resource exists
without downloading it.

## Status Codes

Every response carries a status code — a three-digit number showing
the result of the request.

| Range | Meaning | Example |
|-------|---------|---------|
| 2xx | Success | `200 OK`, `204 No Content` |
| 3xx | Redirection | `301 Moved Permanently` |
| 4xx | Client error | `404 Not Found`, `400 Bad Request` |
| 5xx | Server error | `500 Internal Server Error` |

Two success codes are easy to confuse:

- **200 OK** — the request succeeded and the response contains a
  body (for example, a JSON resource).
- **204 No Content** — the request succeeded, but there is nothing
  to send in the body. Not an error, and not "200 without a body" —
  a separate code with its own meaning.

Practical rule for an API tester: **2xx** — the request succeeded,
**4xx** — the problem is on the client side (bad input, missing
resource), **5xx** — the problem is on the server side.

## Observations

- **OPTIONS returns 204 with no body, only headers.** The `Allow`
  header shows which methods the endpoint supports — useful for
  exploring an API without documentation.
- **HEAD returns 200 with an empty body.** Same status as GET, but
  without content: the resource exists, and its headers (size, type)
  are already known.
- **204 and 200 with an empty body are different things.** 204 is
  an explicit "no content" contract; 200 without a body is what this
  fake API does for DELETE — a detail worth remembering when
  asserting responses.

## Screenshots

- <img width="3440" height="1440" alt="screenshotshead-request png" src="https://github.com/user-attachments/assets/84385209-f111-4d13-a89b-6c3cffc9ab07" />

- <img width="3440" height="1440" alt="screenshotsoptions-request png" src="https://github.com/user-attachments/assets/7c6f2765-c4d8-433f-b693-7d272b775b93" />

-<img width="881" height="354" alt="screenshotsstatus-code-200 png" src="https://github.com/user-attachments/assets/aa76aae2-7689-4782-995f-7e98bbc7d30c" />



## License

MIT
