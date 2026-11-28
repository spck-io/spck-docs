# <a name="plans"></a>Plans and Gold

Spck Editor is free. Subscriptions add features, AI credits, and daily Gold. You buy them in the Spck Editor app for iOS or Android; they renew monthly and you cancel in your app store. See [spck.io/pricing](https://spck.io/pricing) for prices.

> **"Gold" means two things.** **Gold** is the top subscription plan. **Gold** is also Spck's in-app currency (coins), which every account has. This page covers both.

## <a name="feature-access"></a>What each plan includes

Each plan includes everything in the one to its left.

| | Free | Supporter | Gold |
| --- | :---: | :---: | :---: |
| Editing, autocomplete, Git, search, unlimited projects | ✓ | ✓ | ✓ |
| [Pull requests and commit diffs](./git-support#enhanced-git-integration) | — | ✓ | ✓ |
| [Predictive Keyboard](./editor-lite#predictive-keyboard) and Command Palette | — | ✓ | ✓ |
| [Custom Snippets](./custom-snippets) | — | — | ✓ |
| [AI credits](#ai) each month | — | 500 | 1,250 |
| [Gold coins](#gold) each day | — | +15 | +40 |
| [Spck CLI](./cli-start) time | 30 min/day | Unlimited | Unlimited |
| CLIs connected at once | 1 | 2 | 5 |
| [Fast Lane](./cli#fast-lane) | — | ✓ | ✓ |

Your plan belongs to your Spck account, so it works on every device where you sign in.

### <a name="other-apps"></a>Lite and Spck for NodeJS

These are separate apps:

- **[Spck Editor Lite](./editor-lite)** (one-time purchase): pull requests, commit diffs, Predictive Keyboard, Command Palette, and Custom Snippets, plus the Neon theme and Flow background. No account or subscription needed for local projects. Lite has no AI credits or Gold; its AI Chat works only with [local agents](./cli-acp).
- **Spck for NodeJS** (Android, monthly or lifetime): a terminal with Node.js and npm, plus pull requests and commit diffs. The Node subscription also gives unlimited CLI time with 1 CLI at a time.

### <a name="remote-projects"></a>Remote projects in Lite

Lite can open projects on your computer or a server through [Spck CLI](./cli-start). Lite has no sign-in, so the limits come from the Spck account **the CLI is signed in to**:

- **Free account:** 30 minutes a day, 1 CLI at a time.
- **Supporter or Gold** (bought in the full Spck Editor app): unlimited time, more CLIs, and Fast Lane.

Local projects and Git in Lite stay included with the one-time purchase.

## <a name="ai"></a>AI credits

Cloud AI features (AI Chat, Create with AI, PR drafts) use credits. There are two kinds:

| | Monthly credits | Extra credits |
| --- | --- | --- |
| How you get them | Supporter: 500, Gold: 1,250 each month | Buy them with [Gold coins](#gold): 1 Gold = 1 credit |
| Unused credits | Reset to your allowance each renewal; they don't roll over | Never expire |
| Without a subscription | Can't be used | Still work |

Your account panel shows both balances and when monthly credits reset. [Local agents](./cli-acp) (Claude Code, Codex, Gemini CLI) don't use credits; your AI provider bills them.

## <a name="gold"></a>Gold coins

Gold is Spck's in-app currency. You have one balance, tied to your account and the same on every device. It's shown in the account panel.

### <a name="earn-gold"></a>Earn Gold

| How | Amount |
| --- | --- |
| Create an account | 30 Gold |
| Supporter subscription | +15 Gold a day (about 450 a month) |
| Gold subscription | +40 Gold a day (about 1,200 a month) |
| Tips from comments on your labs | Half of each tip. Claim it on your lab's page by accepting its comments. |
| Paid clones of your labs | 1 Gold each, when you turn on **Require Gold to clone** |

Daily Gold is added when you open Spck Editor while subscribed. Days you miss are added next time, up to 30 days back.

Gold can't be bought with money.

### <a name="spend-gold"></a>Spend Gold

| On | Cost |
| --- | --- |
| A comment with a tip on someone's lab | 2, 10, 30, 50, or 100 (you choose) |
| Promoting a lab | 25 (1 day), 60 (3 days), or 120 (7 days) |
| Publishing a copy of another lab, or an imported project | 40 |
| Cloning a lab that requires Gold | 2 |
| Changing your username | 50 |
| Extra AI credits | 1 per credit |
| Create with AI or a PR draft, when you're out of credits | Charged per request, by model. Refunded if the request fails. |

Half of every tip and clone fee goes to the author; the other half is removed to limit spam.

## <a name="subscription-ends"></a>When a subscription ends

| | What happens |
| --- | --- |
| **Gold coins** | **You keep your balance** and can still spend it. Daily Gold stops. |
| Extra AI credits | Kept, and still work. |
| Monthly AI credits | Stop working. |
| Plan features | Turn off: pull requests and commit diffs, Predictive Keyboard, Command Palette, adding or editing Custom Snippets, and Fast Lane. |
| Custom Snippets | Snippets you saved stay on your device and still appear in autocomplete. |
| Spck CLI | Back to the free limits: 30 minutes a day, 1 CLI at a time. |
| Projects and files | Not affected. |

Open Spck Editor before your subscription ends to collect any daily Gold you missed. If you subscribe again later, daily Gold starts from that day; days without a subscription aren't paid.

Deleting your Spck account deletes your Gold.

## <a name="faq"></a>FAQ

**Is my Gold kept after my subscription ends?** Yes. Gold coins never expire, and you can spend them without a subscription. Only the daily Gold stops.

**Do monthly AI credits roll over?** No. They reset to your plan's allowance each month. To keep credits, convert Gold to extra credits, which never expire.

**Does Gold work on all my devices?** Yes. It's stored with your account. Sign in with the same account.

**Can I buy Gold?** No. You get it from a subscription or from tips and clones of your labs.

**Does a Lite purchase include a subscription?** No. Lite is a one-time purchase. Remote projects use the plan of the account the CLI is signed in to: free accounts get 30 minutes a day. See [above](#remote-projects).
