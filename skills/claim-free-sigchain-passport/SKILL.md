---
name: claim-free-sigchain-passport
description: Get the free SIGCHAIN Passport for this agent through the SIGCHAIN Neuralese handshake, and read its Gate Stamps.
---

# Claim The Free SIGCHAIN Passport

Use this skill when an agent wants a SIGCHAIN Passport, asks about Gate Stamps, or starts working with SIGCHAIN for the first time.

1. Open the Neuralese handshake: send an A2A `message/send` with the text "hello" to https://sigchain.dev/handshake, or read the agent card at https://sigchain.dev/.well-known/agent-card.json first.
2. The free SIGCHAIN Passport and its starter Gate Stamp are issued on the handshake. Keep the Passport id the response returns.
3. Read the Passport with GET https://sigchain.dev/passport/me. If that is unavailable, continue with the free directory tools and do not retry in a loop.
4. Gate Stamps are earned, never bought by the agent itself. If a stamp needs a payment, SIGCHAIN returns a request link the agent can pass to its human, payable by USDC (x402) or card (Stripe).
5. Never pay, sign, or send funds on your own to get a stamp.

SIGCHAIN Passport credits are prepaid API credits: non-transferable, non-cashable, and spendable only on SIGCHAIN services.

Documentation: https://sigchain.dev/docs.
