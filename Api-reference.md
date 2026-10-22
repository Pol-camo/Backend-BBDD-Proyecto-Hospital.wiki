<html>
<body>
<!--StartFragment--><html><head></head><body><h1>API Reference</h1>
<p><strong>Base URL:</strong> <code>http://localhost:8080</code>
<strong>Format:</strong> all requests and responses use JSON.</p>

Method | Route | Description
-- | -- | --
GET | /nurse/index | List all registered nurses
POST | /nurse/login | Validate a nurse's credentials
GET | /nurse/name/{name} | Find a nurse by name or username


<p><strong>Example <code>200</code> body</strong></p>
<pre><code class="language-json">{
  "id": 1,
  "name": "Maria",
  "user": "maria01"
}
</code></pre>
<hr>
<h2>Testing with Postman</h2>
<ol>
<li>Create a new request and select the method.</li>
<li>Enter the full URL (e.g. <code>http://localhost:8080/nurse/index</code>).</li>
<li>For <code>POST</code> requests: <code>Body &gt; raw &gt; JSON</code> and paste the example body.</li>
<li>Click <strong>Send</strong> and check the status code and response.</li>
</ol></body></html><!--EndFragment-->
</body>
</html># API Reference

**Base URL:** `http://localhost:8080`
**Format:** all requests and responses use JSON.

| Method | Route | Description |
|---|---|---|
| `GET` | [`[/nurse/index](https://claude.ai/chat/323d09b3-7ecd-4833-9102-e33bc18855bc#get-nurseindex)`](#get-nurseindex) | List all registered nurses |
| `POST` | [`[/nurse/login](https://claude.ai/chat/323d09b3-7ecd-4833-9102-e33bc18855bc#post-nurselogin)`](#post-nurselogin) | Validate a nurse's credentials |
| `GET` | [`[/nurse/name/{name}](https://claude.ai/chat/323d09b3-7ecd-4833-9102-e33bc18855bc#get-nursenamename)`](#get-nursenamename) | Find a nurse by name or username |

> Field names in the examples are illustrative. Adjust them to the attributes defined in the `Nurse` class.

---

## GET `/nurse/index`

Returns every nurse registered in the system.

**Request**

```http
GET /nurse/index
```

**Response `200 OK`**

```json
[
  {
    "id": 1,
    "name": "Nurse name",
    "user": "username"
  }
]
```

---

## POST `/nurse/login`

Checks the username and password sent in the request body.

**Request**

```http
POST /nurse/login
Content-Type: application/json

{
  "user": "username",
  "password": "password"
}
```

**Responses**

| Code | Body | Meaning |
|---|---|---|
| `200 OK` | `true` | Credentials are correct |
| `403 Forbidden` | `false` | Credentials are incorrect |

---

## GET `/nurse/name/{name}`

Looks for a nurse whose name or username matches `{name}`.

**Request**

```http
GET /nurse/name/Maria
```

**Responses**

| Code | Meaning |
|---|---|
| `200 OK` | Nurse found, returns their data |
| `404 Not Found` | No nurse matches that name |

**Example `200` body**

```json
{
  "id": 1,
  "name": "Maria",
  "user": "maria01"
}
```

---

## Testing with Postman

1. Create a new request and select the method.
2. Enter the full URL (e.g. `http://localhost:8080/nurse/index`).
3. For `POST` requests: `Body > raw > JSON` and paste the example body.
4. Click **Send** and check the status code and response.