# @pushary/langgraph

Phone approvals for LangGraph and LangChain agents. Your agent asks, your user taps Approve or Deny.

Let your users approve your LangGraph or LangChain agent's next step from their phone. They tap Approve or Deny on a push titled with your product name, and the graph goes on to the protected step only after a yes.

Works with LangGraph and LangChain in TypeScript (`@pushary/langgraph`) and Python (`pushary-langgraph`, in [`python/`](python/)).

<p align="center">
  <img src="https://pushary.com/press/readme/builder-approval-light.png" alt="An AI finance agent asks its user on their phone to approve sending $300 to a vendor, with Approve, Deny and Deny with note" width="720" />
</p>

[Try an approval in your browser, no account needed](https://pushary.com/try?utm_source=github&utm_medium=readme&utm_campaign=readme_aeo_dec3&utm_content=pushary-langgraph) · [LangGraph docs](https://pushary.com/docs/agents/build/langgraph?utm_source=github&utm_medium=readme&utm_campaign=readme_aeo_dec3&utm_content=pushary-langgraph)

## Questions this answers

- **How do I add a human approval step to a LangGraph graph?** Use the enforced review in [Optional ask tool vs enforced graph review](#optional-ask-tool-vs-enforced-graph-review). The graph routes to the protected step only on a confirm `'yes'`.
- **Do my users need a Pushary account?** No. They install the free Pushary app and open your connect link once. They never sign up or pay.
- **What happens if the user doesn't answer?** A decline, an expired question or no answer at all never reaches the protected step.
- **Can Pushary call my user if they miss the push?** Yes, with a full-access key, once you turn on calls and they opt in. Pushary phones them, reads the approval and records their spoken yes or no. See [What your customer gets](#what-your-customer-gets).
- **Can I try it before signing up?** Yes. The [browser demo](https://pushary.com/try?utm_source=github&utm_medium=readme&utm_campaign=readme_aeo_dec3&utm_content=pushary-langgraph) needs no account, and the [local example](#try-it-before-signing-up) runs with simulated answers. Real phone delivery needs a Pushary Partner plan, from $99 a month.

[Integration guide](https://pushary.com/human-in-the-loop-langgraph?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=guide) · [Connect your customer’s phone](https://pushary.com/sign-up?from=agent&plan=partner&utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=partner-start) · [Report a problem](https://github.com/Pushary/pushary-langgraph/issues)

Listed in the [LangChain JavaScript tools directory](https://docs.langchain.com/oss/javascript/integrations/tools/index) and [provider directory](https://docs.langchain.com/oss/javascript/integrations/providers/all_providers).

[![CI](https://github.com/Pushary/pushary-langgraph/actions/workflows/ci.yml/badge.svg)](https://github.com/Pushary/pushary-langgraph/actions/workflows/ci.yml)
[![npm](https://img.shields.io/npm/v/@pushary/langgraph)](https://www.npmjs.com/package/@pushary/langgraph)
[![license](https://img.shields.io/badge/license-MIT-blue.svg)](LICENSE)

## What you need

- A Pushary Partner plan, from $99 a month. [Start the trial](https://pushary.com/sign-up?from=agent&plan=partner&utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=partner-start).
- An API key from [Partner onboarding](https://pushary.com/onboarding/partner?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=partner-start), set as `PUSHARY_API_KEY`.
- Your users install the free Pushary app ([iPhone](https://apps.apple.com/us/app/pushary/id6785677563), [Android](https://play.google.com/store/apps/details?id=com.pushary.app)). They never sign up or pay.
- No phone at hand? Test with a [sandbox key](https://pushary.com/docs/agents/embed-testing?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=guide#api-sandbox) in place of the live one. Any plan or trial can make one. A simulator answers right away, with yes or the first option, and nobody gets a notification. Leave out the `connect` call: a sandbox key can't connect a customer. Signed callbacks need a live key.

## What your customer gets

1. They open your connect link once. It shows your product's name and logo and connects their phone.
2. When the graph reaches your approval node, a push notification titled with your product name arrives, such as **Acme needs your approval**.
3. They approve or decline, pick an option or type an answer. The graph routes to the protected step only on a confirm `'yes'`. A decline, an expired question or no answer at all never reaches it.

**Miss the push and Pushary calls them.** With a full-access key, turn on calls and confirm your brand name in your Pushary dashboard under **Calls**. A yes-or-no approval your customer leaves unanswered then rings their phone: "Hi Sam, this is Pushary calling for Acme." They answer out loud, and your code gets the answer as if they had tapped it. They opt in first: they turn calls on in the Pushary app and confirm their number on a free test call. A key bound to one customer never places a call. The call rings 2 minutes after the decision opens unless you set another delay. Outside the customer's calling hours (8 to 21 by default) it waits for the next window if the decision is still open then, and past their daily call limit it does not ring. With about 20 seconds of ringing and up to 3 minutes of talk, the decision must stay open, and your code must still take the answer, for at least 6 minutes after it opens. The [durable interrupt](#durable-native-interrupt) waits that long. Partner Launch, Growth and Scale include 30, 300 and 1,000 call minutes a month, metered past that up to a monthly spend cap you set. Calls start once your Partner plan is paid. [How calls work](https://github.com/Pushary/pushary-server#ring-the-end-user-when-nobody-answers)

Pushary hosts the phone delivery, the decision record and the [audit log](https://pushary.com/docs/agents/audit-log?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=readme). LangGraph keeps the checkpoint in your checkpointer. Your app keeps its own sign-in, the callback handling and the protected write.

## Quick start

```bash
npm i @pushary/langgraph @langchain/langgraph @langchain/core @langchain/openai zod
```

```ts
import { ChatOpenAI } from '@langchain/openai'
import { createReactAgent } from '@langchain/langgraph/prebuilt'
import { connect, createAskHumanTool } from '@pushary/langgraph'

const config = { apiKey: process.env.PUSHARY_API_KEY! }
const { universalLink } = await connect(config, customer.id)
// Once per user: show universalLink as a button or QR code.

const agent = createReactAgent({
  llm: new ChatOpenAI({ model: 'gpt-4o' }),
  tools: [createAskHumanTool(config, { externalId: customer.id })],
})
await agent.invoke({ messages: [{ role: 'user', content: 'Refund $40 if the customer approves.' }] })
```

Deliver this link to that authenticated customer. Native enrollment requires the app
and notification permission; after installation reopen the invitation. The customer
needs no Pushary account, key or paid plan; the developer needs Partner access.
`externalId` must come from trusted application ownership, never model-generated input.

Use **confirm** for permission, **select** for a choice and **input** for missing
details.
On iPhone, confirm notifications have lock-screen actions; choices and free text open the app.
The older browser/PWA decision surface remains a compatibility path.

## Try it before signing up

**Tutorial: [Pause an order workflow, get customer approval on a phone, then resume](examples/README.md).**
Use the runnable refund example to gate a $40 refund for order DEMO-123.

[Open the no-signup browser demo](https://pushary.com/try?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=demo).
It demonstrates a human approval with an open phone page and temporary state;
it does **not** demonstrate push delivery or durable production storage.

For a local example using the real LangGraph conditional routing:

```bash
git clone https://github.com/Pushary/pushary-langgraph.git
cd pushary-langgraph
npm install
npm run build
node examples/refund.mjs
```

Use Node.js 22. No account, card, API key, or model provider is needed for this simulation.
It checks all three outcomes:

```text
yes: executed (simulated refund)
no: blocked (simulated refund)
unanswered: blocked (simulated refund)
```

[Read the example and try a real phone approval](examples/README.md).
The integration code is MIT-licensed; real phone delivery uses the hosted Pushary service and requires Partner access.

[Get help or contribute an example](CONTRIBUTING.md).

## Optional ask tool vs enforced graph review

`createAskHumanTool(config, { externalId })` offers a model a blocking question tool.
It does not enforce approval before other tools. Enforce review through graph topology:
put the interrupt before the protected action and route to that action only when the
**confirm** result equals `'yes'`. A select/input answer is data, even when its text
happens to be `'yes'`; it is not authorization to run another tool.

The blocking path has a bounded local wait. `pusharyInterrupt` returns `null` when
unanswered, expired, cancelled or refused because the agent was stopped; timeout does not cancel the remote decision. Use
the interrupt path for a customer who might answer after the worker exits. With a
`callbackUrl`, a stopped agent makes the node throw instead, so the checkpoint keeps its
pending interrupt and the same resume works after the stop is lifted.

## Durable native interrupt

```ts
import { pusharyInterrupt } from '@pushary/langgraph'

async function reviewOrder(state: OrderState) {
  const answer = await pusharyInterrupt(
    { apiKey: process.env.PUSHARY_API_KEY },
    {
      externalId: state.customerId,
      idempotencyKey: state.reviewOperationId,
      node: 'submit-order',
      question: `Submit order ${state.orderId}, revision ${state.revision}?`,
      type: 'confirm',
      toolTarget: state.orderId,
      parameters: { revision: state.revision, amount: state.amountMinor },
      presentation: {
        label: 'Submit sales order',
        effect: 'Creates this reviewed revision in your ERP.',
        changes: [{ parameter: 'amount', label: 'Total', format: { kind: 'currency', currency: 'EUR' } }],
      },
      callbackUrl: process.env.PUSHARY_CALLBACK_URL,
    },
  )
  return { approved: answer === 'yes' }
}
```

`OrderState` above is your validated business state. Store an immutable revision and
check it again at the protected write. Define graph edges so rejection/null cannot
reach that write. For a choice use `type:'select', options:['A','B']`; for text use
`type:'input'`. Presentation and subject fields use the existing server SDK contract.

Compile with a persistent LangGraph checkpointer and supply a stable, customer-scoped
`configurable.thread_id`. `MemorySaver` is not restart durability. The whole node
executes again on resume, so code before the interrupt must be idempotent. The adapter
fingerprints the supplied operation key, recipient and request contents; same request
retries reuse a decision, while changed recipients/arguments/presentation get a new
identity. Keep the request stable across replay and use a fresh operation key for a
new action. Fingerprinting does not verify ownership or make an ERP write idempotent.

The interrupt payload contains `decisionId`, `correlationId`, `operationKey`, `type`,
`question`, `options` and `externalId`. The native LangGraph interrupt also has its
own `id`; keep both IDs. The SDK's created decision is not thrown away.

## Callback integration contract

The adapter does not install an HTTP route or callback inbox. Your application must:

1. Verify the raw request using
   `resolveTimestampedPusharyCallback(raw, request.headers.get('pushary-signature'), webhookSecret)`,
   which refuses a body-only signature and a timestamp more than 300 seconds from now,
   and persist the verified callback before acknowledging it. Select the secret and
   tenant from trusted endpoint configuration, not callback text.
2. Persist the association between tenant/customer, operation, thread ID, interrupt
   ID and Pushary correlation ID after the checkpoint is ready. An early callback
   stays queued until this association exists; do not discard it as an unknown ID.
3. Serialize processing per thread using your existing job/transaction mechanism,
   reload its current checkpoint, and match the exact pending interrupt. If a retry
   finds that interrupt already completed, acknowledge it without resuming another.
4. Resume by native interrupt ID with the **correlated object**:

```ts
import { Command } from '@langchain/langgraph'

await graph.invoke(new Command({
  resume: {
    [pendingInterrupt.id]: {
      correlationId: verifiedCallback.correlationId,
      answer: verifiedCallback.answer,
    },
  },
}), { configurable: { thread_id: trustedThreadId } })
```

This is a worker fragment after the checks above, not a complete webhook handler.
Resume data is schema-validated: wrong correlation, arbitrary objects, invalid select
options and non-yes/no confirm answers throw instead of permitting execution. A trusted
expiry/cancellation reconciler may resume `{ correlationId, status:'expired', answer:null }`
(or `'cancelled'`); never fabricate an approval to release a waiting graph. Don't use
`verifiedCallback.approved` to authorize a select/input operation.

Persist processing outcomes, reconcile remote decision status if a webhook is missed,
and handle a crash between graph resume and callback acknowledgement. Notifications
and callbacks may repeat. Review/checkpoint persistence does not guarantee exactly-once
external effects; use the ERP's operation key and reconcile uncertain writes.

## Upgrade from 0.3

0.4 requires server SDK 2.1 and rejects bare string/boolean durable resumes. Send the
correlation envelope above. Existing suspended 0.3 runs must finish under their old
adapter version; do not change adapter code/fingerprints underneath parked checkpoints.
The function still returns `string | null` and validates that string for its question
type. Keep `answer === 'yes'` only on a confirm permission branch.

## Run the persistence checks

```bash
npm install
npm test
npm run typecheck
npm run build
```

[The restart test](src/interrupt.test.ts) uses real LangGraph and its official SQLite
checkpointer, closes/reopens the database and rebuilds the graph before resuming.
HTTP is simulated; no model, phone notification, callback server or ERP is contacted.
It also checks action identity and rejected resume payloads. Tested here with
LangGraph JS 1.4.10 and SQLite checkpointer 1.0.4; the wider peer range is not a claim
that every version was exercised. SQLite is a development dependency, not a new
Pushary runtime. The application chooses its production checkpointer.

[LangGraph interrupt semantics](https://docs.langchain.com/oss/javascript/langgraph/interrupts)
cover node replay, persistence and interrupt-ID addressing.

## Python

The matching package is `pushary-langgraph`; see [python/README.md](python/README.md)
in the published repository. Both languages use native interrupts and the existing
Pushary decision service. Neither the optional ask tool nor an LLM instruction is an
enforced action gate.

## Links

- [Human in the loop for LangGraph](https://pushary.com/human-in-the-loop-langgraph?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=readme) and [for LangChain](https://pushary.com/human-in-the-loop-langchain?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=readme): what your customer sees, with the full example.
- [LangGraph guide](https://pushary.com/docs/agents/build/langgraph?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=readme) in the Pushary docs.
- [Partner plan](https://pushary.com/partners?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=readme), from $99 a month. All plans are on the [pricing page](https://pushary.com/pricing?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=readme).
- [Browser demo](https://pushary.com/try?utm_source=github&utm_medium=oss-adapter&utm_campaign=pushary-langgraph&utm_content=readme) of one approval.
- Other adapters: [Vercel AI SDK](https://github.com/Pushary/pushary-ai-sdk), [Mastra](https://github.com/Pushary/pushary-mastra), [OpenAI Agents SDK](https://github.com/Pushary/pushary-openai-agents).

## License

[MIT](LICENSE) © Pushary
