# Market Sizing Framework

A bottom-up, VC-style way to size a market before you spend money building for it. It covers TAM, SAM and SOM, but it starts with two questions most market slides skip: **who needs this urgently, and who actually pays?**

I built this after spending our savings on an agriculture drone for a market we hadn't sized. The story is here: **[article link: add before publishing]**.

## The idea in one line

Market = paying units × price per purchase × purchases per year

- **TAM:** all the money spent solving this problem today.
- **SAM:** the part your product, geography and channel can actually reach.
- **SOM:** what you can realistically win in 3–5 years, limited by your go-to-market capacity.

## Four rules

1. **Urgency before size.** Interest is not demand. Find who needs this now and why.
2. **Count payers, not users.** If farmers use it but a government scheme pays, size the scheme.
3. **Label every number** as real spend or imputed value.
4. **Cross-check.** Bottom-up and top-down should land within 2–3× of each other. If they don't, name the assumption that's probably wrong.

## What's inside

[`market-sizing-framework/SKILL.md`](market-sizing-framework/SKILL.md) has the full framework:

- **Variants** for consumer, B2B2C through partners, government and defence buyers (B2G), and dual-use products
- **16 questions** to answer in order, from defining the problem to sizing your own slice
- **A B2G playbook** that ranks Indian procurement signals: contracts, Acceptance of Necessity (AoN), tenders on GeM, RFIs, iDEX challenges and indigenisation lists
- **A hardtech overlay** for physical products: replacement cycles, recurring service revenue, certification gates, subsidy cliffs and manufacturing limits
- **Red flags** to call out in any market slide
- **Worked examples:** a defence and dual-use market (underwater ROVs) and a subsidy-driven hardware one (agri spray drones)

## How to use it

**As a checklist:** open `SKILL.md` and answer the 16 questions for your idea. Most answers take a few phone calls, not a research budget.

**As a Claude skill:** the folder follows the [Agent Skills](https://github.com/anthropics/skills) format, so Claude picks it up when you ask it to size a market.

- **Claude apps:** zip the `market-sizing-framework` folder and upload it as a skill in Claude's settings.
- **Claude Code:** copy the `market-sizing-framework` folder into `~/.claude/skills/`.

Then ask something like *"Size the market for drone spraying services in Maharashtra"* or *"Critique this market slide."*

## Contributing

Ran it on your own market? Open a pull request that adds a worked example under "Worked references" in `SKILL.md`. Real numbers with sources are most useful, and so are failed cross-checks.

## License

[CC BY 4.0](LICENSE). Use it, adapt it, share it. Please credit **Tanya Pande**.
