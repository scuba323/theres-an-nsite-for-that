# Contributing to There's an nsite for That

Thanks for helping grow this list of nsites!

## How to Add an nsite

This repository is maintained primarily on Nostr via [NIP-34](https://nips.nostr.com/34) (Git over Nostr), with mirrors on Gitea and GitHub.

### Option 1: NIP-34 (Recommended)

Send a patch or pull request event using [`nak git`](https://github.com/fiatjaf/nak) or [`ngit`](https://github.com/DanConwayDev/ngit-cli):

1. Clone the repository and create a branch for your addition:

   ```bash
   git clone nostr://npub1lqulkec5tx98yv7snk759tuzejtcr5865468fuvyrtuskhynpyush5qaf3/git.scuba323.com/theres-an-nsite-for-that
   ```

   Or browse it on [GitWorkshop](https://gitworkshop.dev/npub1lqulkec5tx98yv7snk759tuzejtcr5865468fuvyrtuskhynpyush5qaf3/git.scuba323.com/theres-an-nsite-for-that).
2. Add your entry to the matching category in `README.md` in **alphabetical order** by site name.
3. Commit your change and submit it with `ngit send` or `nak git patch` (one site per PR is preferred).

### Option 2: Gitea or GitHub Mirror

1. Fork either the [Gitea](https://git.vanderwarker.family/stephen/theres-an-nsite-for-that) or [GitHub](https://github.com/scuba323/theres-an-nsite-for-that) mirror and create a branch for your addition.
2. Add your entry to the matching category in `README.md` in **alphabetical order** by site name.
3. Open a pull request (one site per PR is preferred).

Note: Changes merged via NIP-34 are mirrored to Gitea and GitHub. If you submit a PR on a mirror, it will be reviewed and merged back into the main NIP-34 branch.

## Entry Format

Each entry should include:

- **Name**: The title of the nsite.
- **Link / `naddr`**: A working URL (e.g., an nsite gateway URL or custom domain) or NIP-19 `naddr`.
- **Author `npub`**: The publisher's Nostr public key (`npub1...`).
- **Short description**: One concise sentence describing what the site is.
- **Category**: Place it under the single best-fitting section in `README.md`.

Use this Markdown format:

```markdown
- [Site Name](https://example.nsite.run) - Short description of the site. (by `npub1...`)
```

If linking directly by `naddr` without a gateway URL:

```markdown
- **Site Name** (`naddr1...`) - Short description of the site. (by `npub1...`)
```

## Guidelines

- The site must be a live, working nsite published via NIP-5A.
- Keep descriptions factual and brief (one sentence, no promotional fluff).
- Place each entry in alphabetical order within its category.
- Do not submit spam, malware, phishing pages, or illegal content.
- If a category doesn't fit your site, note it in your pull request and we can consider adding one.
- Check spelling, Markdown formatting, and links before submitting.
