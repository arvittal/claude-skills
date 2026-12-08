# GEO Content Audit: a Claude skill

Find out why ChatGPT, Perplexity and Gemini don't mention your page, and get the exact copy to fix it.

You give Claude a URL and the questions you want to be found for. It checks which pages AI search cites for those questions today, compares your page against them, and hands you a report you can act on in an afternoon.

No SEO jargon. No "add more keywords". Just what to change, where on the page, and the words to paste.

---

## What you get

Every audit produces one report, in this order:

| Section | What's in it |
| --- | --- |
| The verdict | Your score out of 100, the competitors' score, and the one reason AI isn't citing you |
| Do these first | Up to 5 fixes, each with who does it and how long it takes |
| Ready-to-paste changes | For each fix: where it goes on the page, and the finished copy |
| For your developer | Schema code (JSON-LD) and technical fixes, as numbered steps |
| Info needed from you | Facts the audit couldn't verify, and which fix each one unlocks |
| Appendix | Citation snapshot, score by factor, sources |
| Re-check | The date to rerun the same questions and see what changed |

## What makes it different

- **Your questions, not ours.** The audit tests the prompts you choose, word for word. It only suggests prompts if you have none, and waits for your OK.
- **It checks what AI actually cites.** Every prompt is run through live web search, and the cited pages become the benchmark.
- **No made-up facts.** If a fix needs a price, a name or a number it can't verify, the fix is left out and listed under "Info needed from you". Every external link is opened before it's used.
- **Written for business owners.** Plain words, short sentences, and copy you can paste.

## Install

### Claude (web and desktop app)

Custom skills need a Pro, Max, Ultra, Team or Enterprise plan, with code execution turned on.

1. Download `geo-content-audit.zip` from the [Releases](../../releases) page, or zip the `geo-content-audit` folder yourself. The folder must be at the root of the zip.
2. In Claude, go to **Customize > Skills**.
3. Click **+**, then **Create skill**, then **Upload a skill**, and choose the zip.

On Team and Enterprise plans, an admin may need to turn skills on first. See Anthropic's guide: [Use skills in Claude](https://support.claude.com/en/articles/12512180-use-skills-in-claude).

### Claude Code

Copy the folder into your personal skills folder:

```bash
git clone https://github.com/YOUR-USERNAME/geo-content-audit.git
mkdir -p ~/.claude/skills
cp -r geo-content-audit/geo-content-audit ~/.claude/skills/
```

## How to use it

Type `/geo-content-audit` or just ask, with your page, your market and the questions you want to be cited for:

```
Run a GEO audit on example.com/services
Market: Chennai, India
Prompts:
1. best digital marketing freelancer in chennai
2. who can help my small business get more leads in chennai
3. how much does a digital marketing freelancer cost in chennai
```

**Where to find good prompts:** questions leads ask you on calls, WhatsApp or email; long queries in Google Search Console; Google's "People also ask" box for your main keyword.

**For a fuller check:** run the same prompts in ChatGPT, Perplexity and Gemini and paste the answers or screenshots into the chat. The audit adds their citations to the score.

## How the score works

The score is out of 100. 80 points measure how easy the page is for AI to quote. 20 points measure whether AI cites it today.

| Factor | Points |
| --- | --- |
| Cited by AI today | 20 |
| Answers the questions buyers ask | 14 |
| Clear answer in the first lines | 12 |
| Names of places, products and people | 10 |
| Specific numbers (prices, times, results) | 10 |
| Links to outside sources | 8 |
| Headings and tables | 8 |
| Author, date and reviews | 6 |
| Schema and AI crawler access | 6 |
| One clear answer per fact | 6 |

Each factor is compared against the pages AI cites for the same prompts, so a "good" score depends on your topic, not a fixed bar.

## Limits

- Claude's web search stands in for ChatGPT, Perplexity and Gemini but doesn't show what they see. Pasting their answers fills that gap.
- AI answers vary between runs and between users. Treat every result as a snapshot.
- No audit can guarantee AI will cite a page. The 21-day re-check is the proof.

## Feedback

This skill gets better with every real audit. If something broke, read oddly, or a fix didn't work:

- [Open an issue](../../issues) with the page type (local business, SaaS, ecommerce, blog) and what happened.
- Star the repo if it helped. It tells me which direction to keep building.

## Want it done for you?

I'm Aravind Subramanian, a growth marketer working on SEO and AI search visibility. If you'd rather have the fixes made for you, get in touch at [aravindsubramanian.com](https://aravindsubramanian.com).

## License

MIT. See [LICENSE](LICENSE).
