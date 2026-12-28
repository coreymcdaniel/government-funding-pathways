# Government Funding Pathways Starting A Non-Profit or For-Profit Company

A free, independent planner and step by step process to start a business with two paths.  Multi State Rules & Options:

- **Nonprofit:** form a nonprofit and get ready for grants (11 steps: mission, board, registered agent, state filing, EIN, bylaws, 501(c)(3), SAM.gov and Grants.gov, grant search, state compliance, other funding).
- **Small business:** finance a for-profit business (10 steps: entity, EIN and banking, documents, SBA eligibility, SBDC counseling, lenders, application, underwriting, closing, repayment).

It covers **9 states**: Arizona, California, Texas, Florida, Wisconsin, Kentucky, Nevada, New Mexico and Iowa. Each state adds its filing office, fees, rules and official links, and has its own guide page.

**Live:** https://startup-funding.coreymcdaniel.com/ (https://funding.coreymcdaniel.com redirects here)

> Independent educational tool by Corey McDaniel. Not affiliated with, endorsed by, or operated by any government agency. Not legal, financial, tax or investment advice. Information was rechecked as of the end of December 2026; fees and rules change, so always confirm on the official sites that I also list and share links to.

## What this project is for

Startup Funding is about **money and financial footing**. It is here to help people:

- find financial services and financial systems that can help them get on their feet
- understand government and startup funding, grants and small business loans
- start a nonprofit or a for-profit business, step by step, in their state
- organize their money and become more financially secure
- learn the basics of the stock market and investing (planned, and always educational, never personalized advice)

It is **not** a directory of local help such as food, shelter, health care or veterans services. That belongs in the state resource guides (see below), so each project stays clear and easy to use.

## Help wanted

I am looking for help from developers, designers, nonprofit and small business folks, and anyone who has used programs like these. You do not need to be a developer to help.

1. **A more fitting, user-friendly UX/UI front end.** I would love a cleaner, friendlier design that makes it easy for someone who is stressed or new to this to find their state, pick a path, and follow the steps on a phone or a computer.
2. **The other states.** Today the planner covers 9 states: Arizona, California, Texas, Florida, Wisconsin, Kentucky, Nevada, New Mexico and Iowa. Please help add the other 41 until all 50 states are covered.
3. **Cities, after the states.** Once the states are covered, the next step is city-level information, such as local filing, licensing and small business help in each city.
4. **Money basics.** Clear, plain-language basics on organizing money, budgeting, building financial security, and the basics of the stock market and investing, written as education and not as personal advice.
5. **Ideas.** What else could this offer to help people get on their feet financially? Please share your thoughts in an issue.

How to help is explained in [CONTRIBUTING.md](CONTRIBUTING.md). You can also reply in the [help wanted issue](https://github.com/coreymcdaniel/government-funding-pathways/issues/3).

## Current coverage

| Covered now (9 states) | Not yet covered (41 states) |
|---|---|
| Arizona, California, Texas, Florida, Wisconsin, Kentucky, Nevada, New Mexico, Iowa | Alabama, Alaska, Arkansas, Colorado, Connecticut, Delaware, Georgia, Hawaii, Idaho, Illinois, Indiana, Kansas, Louisiana, Maine, Maryland, Massachusetts, Michigan, Minnesota, Mississippi, Missouri, Montana, Nebraska, New Hampshire, New Jersey, New York, North Carolina, North Dakota, Ohio, Oklahoma, Oregon, Pennsylvania, Rhode Island, South Carolina, South Dakota, Tennessee, Utah, Vermont, Virginia, Washington, West Virginia, Wyoming |

City-level information is not included yet.

## State resource guides (a separate project)

For help with everyday needs and local services, please use the state resource guides. They cover assistance and outreach for people in need, organized by state and city, such as food, shelter, health care, jobs, legal help and veterans assistance.

- [Resource Guides repository](https://github.com/coreymcdaniel/resource-guides)
- [Arizona Resource Guide](https://coreymcdaniel.com/az-resource-guide/) (Phoenix, Tempe and the Valley)
- [California Resources Guide](https://coreymcdaniel.com/california-resources-guide/) (Los Angeles and LA County)
- [Nevada Resources Guide](https://coreymcdaniel.com/nevada-resources-guide/) (Las Vegas and Clark County)
- [Colorado Resources Guide](https://coreymcdaniel.com/colorado-resources-guide/) (Denver and Colorado Springs)
- [New York Resources Guide](https://coreymcdaniel.com/new-york-resources-guide/) (New York City, all 5 boroughs)
- [New Mexico Resources Guide](https://coreymcdaniel.com/new-mexico-resources-guide/) (Albuquerque and Santa Fe)
- [CMD Resource Hub Arizona](https://azhub.coreymcdaniel.com/) ([repo](https://github.com/coreymcdaniel/CMD-Resource-Hub-Arizona)): Arizona assistance programs

If you would rather help with food, housing, health, veterans or other local services, the resource guides are the right place, and help there is just as welcome.

## Features

- State picker and two pathways, with ideas and examples for each
- "Key barriers" notes on credit, bankruptcy or IRS debt, criminal history, income and education
- Checklist progress saved only in your browser (nothing is uploaded, no account)
- Dark and light themes for accesability
- One guide page per state (`/arizona/`, `/kentucky/`, ...) with a link that opens the planner on that state (`/?state=ky`)

## How it is built

I used good ol' plain HTML, some CSS, and a little JavaScript. No framework, no build step for the planner itself.  Simple and editable if you want to edit it or extend anything further. If you do add to this or extend it in any way, I ask that you share the work with me and we make it better together, so give it a fork and lets increase the capability of this.

The state data lives in one place: the `const states = {...}` object in `index.html`. `scripts/build.mjs` reads it and writes the state guide pages, `sitemap.xml`, `llms.txt` and the state links on the planner.

```sh
node scripts/build.mjs          # regenerate after editing the states object
npm install && npm test         # build check + static and browser checks (uses Google Chrome; set CHROME_PATH)
```

To add a state: add it to `states` and to the `<select>` in `index.html`, then run the build.

## Deploy

Cloudflare Pages, project `funding-pathways`. The site is served at `startup-funding.coreymcdaniel.com`, and `funding.coreymcdaniel.com` redirects to it. Deploy the static files (no build command):

```sh
npx wrangler pages deploy . --project-name=funding-pathways --branch=main
```

`.wrangler`, `node_modules` and dotfiles other than `.well-known` are not part of the site.

IndexNow: the ownership file at the site root is `61cc4a7a2b827c7b2de1f9988d5a95a9.txt` (public by design; it only proves the site owns the domain for IndexNow).

## Contributors and recognition

Everyone who helps will be credited. If you open a pull request and it is merged, you will be listed by name or GitHub handle in [CONTRIBUTORS.md](CONTRIBUTORS.md), and a merged pull request counts toward GitHub's Pull Shark achievement. You can open the pull request yourself from your own fork.

You do not need to write code to be recognized. If you suggest a state, a program, a correction or a design idea in an issue, and it is used, I will credit you by name or GitHub handle on the contributors list as well.

## Thank you

Thank you to everyone who helps and does their part to make a difference. Some things may seem easy to us, but when someone is trying to figure it out, and they are in one of the worst places they never thought they would be, a little simple information that is easy to read and understand can save someone's life. Thank you for helping make that information clear.

## Related

- [Corey McDaniel](https://coreymcdaniel.com/)
- [Resource Guides](https://github.com/coreymcdaniel/resource-guides): state and city assistance for people in need
- [CMD Resource Hub Arizona](https://azhub.coreymcdaniel.com/) ([repo](https://github.com/coreymcdaniel/CMD-Resource-Hub-Arizona)): Arizona assistance programs

## License

MIT, see [LICENSE](LICENSE).
