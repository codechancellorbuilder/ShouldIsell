# Should I Sell My Stock Yet?

**What it is:** A one-page website that helps you decide whether to sell a stock or other asset yet. You fill in your position, work through a checklist of 106 sell factors, and get a clear verdict with suggested next steps.

**Live site:** [To add — your .tech address, once you have picked and connected the domain]

**Repo:** https://github.com/codechancellorbuilder/ShouldIsell

No app to install, no account, no sign-in, and no cost.

> This tool is general information only. It is not financial, investment, or tax advice.

## How to use it

1. **Fill in the position.** Enter what the asset is, how many units or shares you hold, what you paid, what it is worth now, when you bought it, what share of your portfolio it is, and what type of account holds it. The page works out the position value, your gain or loss, how long you have held it, and whether a sale would be treated as short-term or long-term.

2. **Work through the checklist.** Tick every factor that is true for this holding. Use the search box to filter the list — for example, type "wash" to find the wash-sale factor on its own. Each area shows how many factors you have ticked in it.

3. **Describe your situation.** Add free-text notes about why you bought it, what has changed, and anything personal the checklist does not cover. Prompt starters are provided if you are not sure where to begin.

4. **Read the verdict.** The panel at the end scores your ticks, writes a plain-language summary from your numbers, and lists suggested courses of action. If you want a fuller read, use the AI packet described below.

## How it works

The whole product is one self-contained web page. There is no server, no database, and no API key, so it can be hosted as a single file on any static host, including on a .tech domain.

Scoring is rule-based and happens entirely in your browser:

- **No ticks** — no case to sell, yet.
- **One tick** — pause, and decide deliberately rather than on impulse.
- **Several ticks in one area** — a strong sell signal in that area.
- **Ticks in three or more areas** — sell, trim, or write down exactly why not.

Suggested actions follow from the factors you ticked. Depending on your answers, they can include trimming an oversized position (with the math for how much to trim), treating a broken story as broken, harvesting a loss, donating appreciated shares instead of selling them, waiting for long-term tax treatment, and avoiding the wash-sale rule.

## The 106 factors, in six areas

Every factor keeps the number it has on the printed one-page checklist, so the website and the paper version cross-reference each other.

| Area | Factors | What it covers |
|---|---|---|
| Valuation and price action | 1–5, 27–41 | Whether the price has reached fair value, hit your target, or run too far |
| Fundamentals | 6–11, 42–61 | Whether the company and the reason you bought it still hold up |
| Management, governance, and legal | 62–73 | Leadership changes, investigations, lawsuits, and scandals |
| Industry, competition, and macro | 74–87 | Competitors, disruption, interest rates, tariffs, and market shifts |
| Portfolio and personal | 12–19, 88–97 | Position size and concentration, rebalancing, and whether your life needs the money |
| Tax and costs | 20–26, 98–106 | Long-term vs. short-term gains, the wash-sale rule, tax-loss harvesting, gifting, and timing |

The short version behind the whole list: most good sells come down to one of three things — the price reached what you thought the asset was worth, the story broke, or your life needs the money. The rest is about not letting taxes or inertia decide for you.

## The AI packet

There is no AI built into the page, by design — a live AI would need a paid API key stored in the page.

Instead, the **Copy the AI packet** button assembles everything you entered — your position, the factors you ticked grouped by area, your notes, the verdict, and the suggested actions — plus a short brief for an AI. You can view the packet on the page, copy it, or download it as a text file, then paste it into any AI chat for a fuller summary and suggested courses of action. Same result, no key and no cost.

## AI-assistance disclosure

Built with AI assistance from Muse (Meta). Human-directed: Timmay designed the product, specified every feature, tested it, and made all content and design decisions.

## Privacy and cost

- Nothing you enter is stored, sent, or tracked. Everything runs in your browser, in memory for that visit only — closing the page clears it.
- Cost: $0. The page is a single static file and uses no paid services.

## Files in this repo

- `index.html` — the whole product: the position form, the 106-factor checklist, the scoring and verdict logic, and the AI packet builder.
- `README.md` — this file.

## Status and what's next

**Status:** Built and checked on desktop and mobile. The position math, the checklist filter, the verdict at each level, and the AI packet (view, copy, and start-over) were all tested and work.

**What's next:**

1. Pick a .tech domain, deploy the single `index.html` file, and add the live address and repo link at the top of this README.
2. Test the live site on a phone in a fresh browser.
3. Submit it to the .tech No Excuses Fund as a second, materially distinct project — deadline December 15, 2026 (US Pacific time).
4. Possible improvement: remember ticks and entries between visits, so closing the page does not clear them.
