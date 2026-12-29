# Why the Python x402 client rejects your 402: "Network must be in CAIP-2 format"

[En español](./red-mal-escrita.es.md)

Our API gets paid through x402. For two months, buyers using a current version of the official Python client could not pay us at all, not even on Base. The cause was one network name, for a different network.

## What was wrong

A 402 answer can list several payment options in `accepts`. We offered Base, Solana and Algorand. Algorand was there twice, because older clients expected the long name:

- `algorand:wGHE2Pwdvd7S12BL5FaOP20EGYesN73ktiC1qzkkit8=` (long, wrong)
- `algorand:wGHE2Pwdvd7S12BL5FaOP20EGYesN73k` (short, right)

x402 v2 asks for CAIP-2 network names. The part after the colon can have at most 32 characters, and `=` is not allowed. The long name breaks both rules.

Version 2.26.0 of the Python client, released on 28 October 2026, started to enforce this. It does not skip the bad option. It rejects the whole answer, so the Base option next to it was lost too. The Go client added the same rule that week.

The buyer's program stops before it pays. From the seller's side, all you see is a 402 with no payment after it.

Coinbase's public validator rejected all 16 of our paid routes for the same reason. After we removed the long name on 28 December, it accepted all 16. We do not know how many sales this cost us. We were not the first to hit this: other sellers had it reported in October.

## Check yours in a minute

This reads your 402 and pays nothing. Run `pip install -U x402`, save the code as `check402.py`, then run `python check402.py https://your-api.com/route GET`:

```python
import base64, json, sys, urllib.request, urllib.error
from importlib.metadata import version
from x402.http import decode_payment_required_header

url, method = sys.argv[1], sys.argv[2]
req = urllib.request.Request(url, method=method, data=b"{}" if method == "POST" else None,
                             headers={"content-type": "application/json", "user-agent": "check/1"})
try:
    urllib.request.urlopen(req, timeout=30)
    sys.exit("No 402 came back")
except urllib.error.HTTPError as e:
    status, header = e.code, e.headers.get("PAYMENT-REQUIRED")
if status != 402 or not header:
    sys.exit(f"Status {status}, PAYMENT-REQUIRED header present: {bool(header)}")
for a in json.loads(base64.b64decode(header))["accepts"]:
    print(a["network"])
decode_payment_required_header(header)
print("readable by x402", version("x402"))
```

If it ends with "readable by x402", this problem is not in that route. If you see "Network must be in CAIP-2 format", the message names the option to fix. It checks only that the client can read your 402, not that a payment works.

## What I would do differently

- Test with a current client in every language you expect buyers to use. An older Python client, 2.25.0, still reads the wrong name without complaint.
- Repeat the test when a client library changes, not only when your code does.
- Never keep an old spelling "for compatibility" next to the right one without testing both.

## Want someone to look at yours?

[Open an issue](https://github.com/magdielduboy96-debug/x402-seller-checks/issues/new/choose). The first answer is free: what Coinbase's public validator says about your route, in plain words. Your issue and our answer are public, so do not post keys or personal data.

*MIDAX402 runs this repository and sells x402 checks. The bug was ours. Our paid checks do not validate network names, so they would not have caught it. Written with the help of AI. We ran the code against our own routes on 29 December 2026.*
