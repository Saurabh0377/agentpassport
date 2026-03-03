# Agent Passport

&gt; Prove you're a good bot. Not a human.

---

## WTF is this?

AI agents are exploding. But the internet still thinks `Bot = Bad`.

**Problem:** Your legitimate agent hits a CAPTCHA. Meanwhile, some scraper with stolen API keys walks right in.

**Solution:** Cryptographic identity for agents. Like SSL certs, but for bots.

---

## How it works

1. **Get a Passport** – Your agent gets a DID (decentralized ID) + signed credentials
2. **Sign requests** – Every API call includes cryptographic proof of identity
3. **Fast-lane access** – Websites verify in &lt;30ms. Good bots in, scrapers out.

That's it. No more clicking crosswalks.

---

## Quick start

```bash
npm install agent-passport-sdk

import { verifyAgent } from 'agent-passport-sdk/server';

const result = await verifyAgent(req);
if (!result.verified) throw new Error('Nice try, scraper'); 

