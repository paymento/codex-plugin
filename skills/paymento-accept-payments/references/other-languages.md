# Python, PHP and C# snippets

The building blocks for stacks other than Node.js. Structure the integration exactly like [nodejs.md](nodejs.md): an API client that checks `success`, an IPN route that checks the signature, stores the callback and answers `2xx`, a processor that verifies and updates the order under a lock, and a retry job.

Each snippet receives the store's API key and secret key from the app's own server-side configuration (`config` below), loaded the way the app already loads its other secrets. The merchant fills in those values; never hardcode them.

## Python

```python
import hashlib, hmac
import requests

# config: {"api_base": "https://api.paymento.io", "api_key": ..., "ipn_secret": ...} from the app's settings
def _headers(config: dict) -> dict:
    return {"Api-Key": config["api_key"], "Accept": "application/json"}

def is_valid_ipn_signature(raw_body: bytes, signature: str | None, ipn_secret: str) -> bool:
    if not signature:
        return False
    expected = hmac.new(ipn_secret.encode(), raw_body, hashlib.sha256).hexdigest().upper()
    return hmac.compare_digest(expected, signature.strip().upper())

def create_payment(config: dict, order_id: str, amount: str, currency: str, return_url: str) -> str:
    r = requests.post(f"{config['api_base']}/v1/payment/request", headers=_headers(config), timeout=30, json={
        "fiatAmount": amount, "fiatCurrency": currency, "returnUrl": return_url, "orderId": order_id})
    r.raise_for_status()
    res = r.json()
    if not res["success"] or not (res["body"] or "").strip():  # refusals are HTTP 200
        raise RuntimeError(f"PAYMENTO_REQUEST_FAILED: {res['message']}")
    return res["body"].strip()

def verify(config: dict, token: str) -> dict:
    r = requests.post(f"{config['api_base']}/v1/payment/verify", headers=_headers(config), timeout=30, json={"token": token})
    r.raise_for_status()
    res = r.json()
    if not res["body"]["token"]:  # "Invalid Token"; success=false alone is normal
        raise RuntimeError(f"PAYMENTO_VERIFY_FAILED: {res['message']}")
    return res["body"]  # branch on body["orderStatus"]
```

Raw body: Django `request.body`, Flask `request.get_data()`, FastAPI `await request.body()`. Header: `request.headers.get("X-HMAC-SHA256-Signature")`.

## PHP

Port the Python block above; the structure and rules are identical. PHP specifics:

- **HTTP calls**: use the client the app already has (Guzzle, Laravel's `Http` facade, WordPress `wp_remote_post`). Send the `Api-Key` and `Accept: application/json` headers and a JSON body.
- **Refusals are HTTP 200**: after a payment request, check `success` and a non-empty `body` before using the token. After verify, a missing `body.token` means "Invalid Token"; `success` false alone is normal.
- **Signature**: `strtoupper(hash_hmac('sha256', rawBody, ipnSecret))`, compared to the uppercased, trimmed `X-HMAC-SHA256-Signature` header with `hash_equals`. Reject a missing or empty header.
- **Raw body**: Laravel `request()->getContent()`; in plain PHP read the raw input stream before anything parses it. Never rebuild the body from decoded JSON.
- **Route**: answer `401` on a bad signature, store a new inbox row for the callback's `Token`, answer `200` once stored, then verify and update the order under a lock (see [nodejs.md](nodejs.md)).

## C# (.NET)

```csharp
using System.Net.Http.Json;
using System.Security.Cryptography;
using System.Text;
using System.Text.Json;

public sealed class PaymentoClient(HttpClient http)  // BaseAddress https://api.paymento.io, header Api-Key set at registration
{
    public static bool IsValidIpnSignature(byte[] rawBody, string? signature, string secret)
    {
        if (string.IsNullOrWhiteSpace(signature)) return false;
        using var hmac = new HMACSHA256(Encoding.UTF8.GetBytes(secret));
        var expected = Convert.ToHexString(hmac.ComputeHash(rawBody));  // uppercase
        return CryptographicOperations.FixedTimeEquals(
            Encoding.ASCII.GetBytes(expected), Encoding.ASCII.GetBytes(signature.Trim().ToUpperInvariant()));
    }

    public async Task<string> CreatePaymentAsync(string orderId, string amount, string currency, string returnUrl)
    {
        var res = await PostAsync("/v1/payment/request", new { fiatAmount = amount, fiatCurrency = currency, returnUrl, orderId });
        var token = res.GetProperty("body").GetString()?.Trim();
        if (!res.GetProperty("success").GetBoolean() || string.IsNullOrEmpty(token))  // refusals are HTTP 200
            throw new InvalidOperationException("PAYMENTO_REQUEST_FAILED: " + res.GetProperty("message").GetString());
        return token;
    }

    public async Task<JsonElement> VerifyAsync(string token)
    {
        var res = await PostAsync("/v1/payment/verify", new { token });
        var body = res.GetProperty("body");
        if (string.IsNullOrEmpty(body.GetProperty("token").GetString()))  // "Invalid Token"; success=false alone is normal
            throw new InvalidOperationException("PAYMENTO_VERIFY_FAILED: " + res.GetProperty("message").GetString());
        return body;  // branch on body.GetProperty("orderStatus").GetInt32()
    }

    private async Task<JsonElement> PostAsync(string path, object body)
    {
        using var response = await http.PostAsJsonAsync(path, body);
        response.EnsureSuccessStatusCode();
        return await response.Content.ReadFromJsonAsync<JsonElement>();
    }
}
```

ASP.NET Core IPN route: call `Request.EnableBuffering()`, copy `Request.Body` to a byte array before any model binding, check the signature, then deserialize. Map both `MapPost` and `MapPut` unless the store's `ipN_Method` is `1`.
