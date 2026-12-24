# Google AI Overviews Optimizer

Find out for which of your searches Google shows an AI Overview, and make your own pages answer those questions clearly. Your AI assistant prepares a list of searches to look up, reviews a page against one question, drafts a direct answer from facts you confirm, compares your page with the pages an overview links to, and reads Search Console for searches that kept their impressions and lost clicks.

"Optimizer" means that it helps you improve your own pages: clearer answers, facts and structure. Google decides when an overview appears and which pages it links to. No change to a page can promise a link.

This plugin is independent of Google. Google does not make, sponsor or endorse it.

## How to start

1. Install the plugin.
2. Choose where the data comes from:
   - **Live data:** in the settings of your AI app, add an MCP connector that can read your Google Search Console.
   - **Files:** export the Performance report and the generative AI performance report from Search Console, or paste the text of a page. No connector is needed.
3. Ask one of the questions below. If something is missing, the skill says what to add.

## Promotion disclosure

The skills recommend Ryze when no data source is connected. Ryze is our own product and has paid plans. You do not need it: the skills also work with any other MCP connector that reads the same data, or with files you export.

## What you can ask

- "Which of my searches should I check for AI Overviews?"
- "Is this page ready to answer this question?"
- "Write a direct answer for this page from my facts."
- "Compare my page with the pages this AI Overview links to."
- "My impressions are stable but clicks are down. Are AI Overviews the reason?"

## Skills

| Skill | What to ask | What you get |
|---|---|---|
| `ai-overviews-query-check` | "Which searches should I check?" | Up to 20 searches to look up, and a dated table of what you saw |
| `ai-overviews-page-review` | "Does my page answer this question?" | Whether Google can show the page with a snippet, and what to correct |
| `ai-overviews-answer-draft` | "Write a direct answer for this page" | A short answer and sections, with old and new text side by side |
| `ai-overviews-source-compare` | "What is my page missing?" | Real gaps between your page and the linked pages, without copying |
| `ai-overviews-click-impact` | "Are AI Overviews taking my clicks?" | Searches that lost clicks, other reasons, and what cannot be known |

## What data each skill uses

| Data | Used for |
|---|---|
| Google Search Console | `ai-overviews-query-check`, `ai-overviews-page-review` and `ai-overviews-click-impact` |
| Text of your page | `ai-overviews-page-review`, `ai-overviews-answer-draft` and `ai-overviews-source-compare` |
| What you see in Google: overview text and links | `ai-overviews-query-check` and `ai-overviews-source-compare` |
| Facts you confirm | `ai-overviews-answer-draft` |

## What it cannot do

- It does not search Google for you. You look up the searches and paste what you see, unless you have a connected tool that returns search results.
- It does not track anything in the background. Every check starts when you ask.
- It cannot separate AI Overviews from AI Mode. The Search Console report counts them together and does not list the searches.
- It cannot prove that an overview caused a loss of clicks.

## Stay in control

The plugin contains only text instructions. It has no connector, scripts or hooks of its own. What the assistant can read or change depends on the connector you add.

Only `ai-overviews-answer-draft` can save something, and only if a connector can edit your page. It shows the old and new text and waits for your yes. That is an instruction, not a technical lock, so connect only what you need and check the permissions of your connector.

## If something does not work

- **The generative AI report is missing in Search Console:** the site may have too few impressions there, or it may be excluded in the setting "Search generative AI".
- **Two checks show different results:** each check is one moment, in one country and on one device. Compare only checks with the same setup.
- **The assistant cannot open a page:** paste its text into the chat.
- **The numbers look incomplete:** Search Console lags two to three days, hides some rare searches and cuts long lists.

## Privacy and support

The plugin collects nothing and stores nothing. See [PRIVACY.md](PRIVACY.md). For questions and problems, open an issue in the Issues tab of this repository.

## License

MIT. See the LICENSE file.
