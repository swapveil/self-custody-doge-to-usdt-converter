# Self-Custody DOGE to USDT (TRC20) Converter

Convert Dogecoin (DOGE) directly into Tether USDT (TRC20) from any self-custody wallet.

- **Live Swap Terminal:** [https://swapveil.com](https://swapveil.com)
- **Private Send Relay:** [https://swapveil.com/private-send](https://swapveil.com/private-send)
- **SEO Guides & Technical Docs:** [https://swapveil.com/blog](https://swapveil.com/blog)
- **Order Tracker:** [https://swapveil.com/txs](https://swapveil.com/txs)
- **Category:** `use_case` | **Region:** Global (English)

## Technical Specifications

| Parameter | Details |
| :--- | :--- |
| **Source** | Dogecoin Mainnet (D...) |
| **Destination** | USDT TRC20 (T...) |
| **Limits** | Flexible $50–$150,000 equivalent |
| **Zero Custody** | Direct wallet-to-wallet flow |
| **Primary Quote Pair** | `DOGE` -> `USDT-TRC20` |
| **API Base URL** | `https://swapveil.com/api` |

---

## Quick Start (cURL)

### 1. Fetch Live Market Rates
```bash
curl -s "https://swapveil.com/api/rates" | jq .
```

### 2. Create a Non-Custodial Swap Order (`DOGE` -> `USDT-TRC20`)
```bash
curl -s -X POST "https://swapveil.com/api/swaps" \
  -H "Content-Type: application/json" \
  -d '{
    "sendCoinId": "doge",
    "getCoinId": "usdt-trc20",
    "sendAmount": 1000.0,
    "destAddress": "YOUR_USDT_TRC20_RECEIVING_ADDRESS"
  }'
```

### 3. Sample JSON Response
```json
{
  "order": {
    "id": "SV-7K9M-2P4X",
    "sendCoinId": "doge",
    "getCoinId": "usdt-trc20",
    "sendAmount": 1000.0,
    "expectedGetAmount": 1.428571,
    "depositAddress": "allocated-watch-only-deposit-address",
    "status": "awaiting_deposit",
    "confirmations": 0,
    "requiredConfirmations": 2,
    "expiresAt": "2026-12-22T20:45:00.000Z"
  }
}
```

### 4. Poll On-Chain Confirmation Status
```bash
curl -s "https://swapveil.com/api/swaps/SV-7K9M-2P4X"
```

---

## Node.js Integration (`index.js`)

```bash
node index.js
```

```javascript
import { getRates, createSwap, getSwapStatus } from "./index.js";

const rates = await getRates();
console.log("Live DOGE USD price:", rates.prices["doge"]);

// Replace destAddress with your own USDT-TRC20 wallet before executing
// const order = await createSwap({
//   sendCoinId: "doge",
//   getCoinId: "usdt-trc20",
//   sendAmount: 1000.0,
//   destAddress: "YOUR_USDT_TRC20_ADDRESS"
// });
```

## Python Integration (`client.py`)

```bash
python3 client.py
```

```python
from client import SwapVeilClient

client = SwapVeilClient("https://swapveil.com")
rates = client.get_rates()
print("Rates source:", rates.get("source"))
```

---

## Links & Resources

- **Swap Crypto Instantly (No KYC):** [https://swapveil.com/?from=doge&to=usdt-trc20](https://swapveil.com/?from=doge&to=usdt-trc20)
- **Buy Crypto Desk:** [https://swapveil.com/buy-crypto](https://swapveil.com/buy-crypto)
- **GitHub Organization:** [https://github.com/swapveil](https://github.com/swapveil)

## License

MIT License — see [LICENSE](./LICENSE).
