# Contributing to Startup Funding

Thank you for wanting to help. Startup Funding is a free, independent guide to financial services, government and startup funding, starting a nonprofit or small business, organizing money, and building financial security. Contributions of every size are welcome, and you do not need to be a developer.

Please keep this project focused on money and financial footing. Help with food, shelter, health care, jobs, legal aid, veterans assistance and other local services belongs in the [state resource guides](https://github.com/coreymcdaniel/resource-guides).

## What help is needed

- A more fitting, user-friendly UX/UI front end that works well on phones and computers.
- The 41 states that are not covered yet, until all 50 states are included. Covered today: Arizona, California, Texas, Florida, Wisconsin, Kentucky, Nevada, New Mexico and Iowa.
- After the states, city-level funding and small business information.
- Plain-language basics on budgeting, organizing money, financial security, and the basics of the stock market and investing. Keep this educational, not personal financial advice.
- Ideas for anything else that would help people get on their feet financially.

## Ways to contribute

**Share an idea or a correction.** Open an [issue](https://github.com/coreymcdaniel/government-funding-pathways/issues). Tell us the state (and city, if it applies), what you suggest, and a link to the official source if you have one. Ideas, design suggestions and corrections are all welcome.

**Add or fix information without code.** Open an issue with the details below, and I will add it. You can also suggest edits to the README.

**Send a pull request.**

1. Fork this repository and create a branch.
2. Make your change. State information lives in the `const states = {...}` object in `index.html`. To add a state, add it there and to the `<select>` in `index.html`.
3. Run `node scripts/build.mjs` to regenerate the state guide pages, `sitemap.xml`, `llms.txt` and the state links.
4. Run `npm install && npm test` (the browser checks use Google Chrome; set `CHROME_PATH` if needed).
5. Update the documentation that your change affects, such as the README coverage list.
6. Open a pull request that explains what changed and lists your sources.

## Please document everything well

Every listing, fee, step or program should include:

- **Official source:** a link to the official government, agency or program page
- **Eligibility:** who qualifies, in plain language, when the source says so
- **Contact details:** the official website, and phone or email if the official source lists them
- **State and city:** which state, and which city if the information is local
- **Last verified date:** the date you checked the information on the official source
- **Documentation updates:** update the README or other docs in the same change whenever coverage or behavior changes

Please do not add guessed fees, unofficial links, or personal financial, legal or tax advice. Write in plain language that someone under stress can read and understand.

## Design contributions

If you want to improve the front end, please open an issue first with your idea, a sketch or a screenshot, so we can agree on the direction. Keep it readable, accessible (good contrast, keyboard use, clear labels) and friendly on small screens.

## Contributors and recognition

Everyone who helps will be credited. If you open a pull request and it is merged, you will be listed by name or GitHub handle in [CONTRIBUTORS.md](CONTRIBUTORS.md), and a merged pull request counts toward GitHub's Pull Shark achievement. You can open the pull request yourself from your own fork.

You do not need to write code to be recognized. If you suggest a state, a program, a correction or a design idea in an issue, and it is used, I will credit you by name or GitHub handle on the contributors list as well.

## Thank you

Thank you to everyone who helps and does their part to make a difference. Some things may seem easy to us, but when someone is trying to figure it out, and they are in one of the worst places they never thought they would be, a little simple information that is easy to read and understand can save someone's life.

## License

By contributing, you agree that your contribution is shared under the [MIT License](LICENSE).
