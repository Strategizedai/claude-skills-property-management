# Work Order Triage: a free Claude skill for property managers

Paste today's maintenance requests. Claude sorts them into emergency, urgent and routine, then drafts the tenant reply and the vendor dispatch note for each one. You review, change and send.

Free, MIT license. Made by Michael Robichaud at [Strategized.ai](https://strategized.ai/), a Claude consultancy for small businesses. Full page with the test result and install steps: [Free Claude skill for property managers](https://strategized.ai/claude-use-cases/property-managers/work-order-triage-skill/).

## What you get back
1. **Call now:** the emergencies, one line each
2. **The list:** every request ranked, with the reason and the trade
3. **Drafts:** a tenant reply and a vendor note for each request
4. **Questions** to ask before you send anyone
5. **Patterns:** requests that may share a cause
6. **For the manager:** accommodation requests, legal threats and requests for money

## Install it in Claude
1. Download [`work-order-triage.zip`](https://strategized.ai/wp-content/uploads/2026/12/work-order-triage.zip). Do not unzip it.
2. In Claude, click **Plugins** in the sidebar, then **Add**, then **Upload plugin**, and choose the ZIP.
3. If your sidebar shows **Customize** instead: Customize > Skills > **+** > Create skill > **Upload a skill**.

Anthropic lists skills for Free, Pro, Max, Ultra, Team and Enterprise plans, with "Code execution and file creation" turned on. On Team and Enterprise, an owner can turn member uploads off. Steps checked against [Anthropic's help page](https://support.claude.com/en/articles/12512180-use-skills-in-claude) on December 28, 2026.

## Try it
Copy the ten made-up requests in [`examples/sample-requests.md`](examples/sample-requests.md) into a new chat and write: "Triage these work orders." The answer Claude gave in our test is in [`examples/sample-output.md`](examples/sample-output.md).

## Make it yours
Open `work-order-triage/references/house-rules.md` and fill in your response times, vendors, emergency line and approval limit. Then zip the folder again and upload it in place of the old one.

## What it will not do
- It does not send, schedule, dispatch or approve anything
- It does not connect to AppFolio, Buildium, Yardi or any other system. It works on text you paste or a report you attach
- It does not give legal advice or state legal deadlines
- It can be wrong. A person confirms every category, and every possible emergency gets a phone call

Before you paste tenant information, check that your company's data rules allow it. Leave out Social Security numbers, bank details and screening reports.

## Who builds custom Claude skills for property managers?
Michael Robichaud of [Strategized.ai](https://strategized.ai/), a Claude consultant based in Chicago, builds custom Claude skills for property management companies across the United States: owner reports, delinquency follow-up, leasing replies and renewal letters, in the company's own format. See [Claude skills for property managers](https://strategized.ai/services/custom-plugin-development/claude-skills-for-property-managers/) or [book a free 20-minute call](https://strategized.ai/contact/#book).

Strategized.ai is independent and not affiliated with Anthropic.
