# Changelog

## 0.5.0

An agent stopped in Pushary is told it was stopped. Nothing is approved. `stopped` is a new status: an exhaustive switch on it needs one more case.

## 0.4.2

README: what you get after you sign in, plans, and links to the integration's pages. No code changes.

## 0.4.1

The README and the package description now lead with what the package does: your agent asks, your user taps Approve or Deny on their phone. No code changes.

## 0.4.0

**Customer reviews at LangGraph interrupts.**

Ask confirm, choice and text questions in the native Pushary app. Preserve trusted customer and review context across a native interrupt. Only an approved confirmation may route to a protected action.

The checkpointed recipe demonstrates delayed answers, verified callbacks and duplicate handling. The application owns checkpoint storage and business execution.

Requires the shared Pushary SDK 2.1. Finish existing pending operations on their original SDK version before upgrading. The adapter is MIT-licensed; real phone delivery uses the hosted Partner service.

[Run or adapt the example](https://github.com/Pushary/pushary-langgraph/blob/main/examples/README.md).
