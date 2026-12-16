# Changelog

## 0.7.1

README: if your customer misses the push, Pushary can call them and take a spoken yes or no, with the call minutes each Partner tier includes. The package description says so too. No code changes.

## 0.7.0

``fallback`` option: also ask a backup person (one end user or a team role or member) if the end user has not answered after ``afterSeconds``. Whoever answers first decides. Off unless set; a rule's fallback still applies without it. Requires pushary 2.17.0.

## 0.6.1

Callbacks are verified once. `resolve_timestamped_pushary_callback` now comes from `pushary.adapters` instead of a copy here, and it parses the body after the `Pushary-Signature` check instead of checking the signature a second time, so a callback signed close to the 300 second limit is no longer refused. `raw_body` is typed `Union[str, bytes]`. Same name, same result. Requires `pushary` 2.10.

## 0.6.0

Callbacks can be verified with replay protection. `resolve_timestamped_pushary_callback(raw_body, signature, secret)` reads the `Pushary-Signature` header (`TIMESTAMPED_SIGNATURE_HEADER`) and refuses a body-only signature or a timestamp more than 300 seconds from now, so a captured callback cannot be replayed. `resolve_pushary_callback` is unchanged: switch your callback route to the new function and header. Requires `pushary` 2.8.

## 0.5.0

An agent stopped in Pushary is told it was stopped. Nothing is approved. `stopped` is a new status: an exhaustive switch on it needs one more case.

## 0.4.2

README: what you get after you sign in, plans, and links to the integration's pages. No code changes.

## 0.4.1

The README and the package description now lead with what the package does: your agent asks, your user taps Approve or Deny on their phone. No code changes.

## 0.4.0

**Native customer reviews for Python LangGraph.**

Preserve confirm, choice and text answers across checkpointed LangGraph interruptions. Verify callback payloads and keep customer, thread and native interrupt identities bound to the saved operation.

Only an explicit confirmation approves the protected action. Applications own persistent checkpoints and idempotent business effects.

Requires the shared Pushary SDK 2.1. Finish existing pending operations on their original SDK version before upgrading. The adapter is MIT-licensed; real phone delivery uses the hosted Partner service.

[Run or adapt the example](https://github.com/Pushary/pushary-langgraph/blob/main/python/README.md).
