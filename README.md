# Resume

Source for Chotpisit Adunsehawat's resume, live at **[resume.nacnano.dev](https://resume.nacnano.dev)**.

It is a static SvelteKit site. On the web you can tap any line to hide or show it, then print or save a PDF with only the items you picked.

## Editing the content

All resume content lives in [`src/data`](src/data):

- `intro.ts`: name, contacts, objective
- `educations.ts`: education
- `experiences.ts`: work experience
- `technologies.ts`: technologies and languages
- `projects.ts`: projects
- `achievements.ts`: achievements
- `others.ts`: other

Set `hide: true` on an item to leave it out of the printed resume by default. It still appears faded on the web, so it can be toggled back on.

## Development

Requires Node.js 24.

```bash
yarn install
yarn dev        # start the dev server
yarn build      # build the static site
yarn preview    # preview the build
```

## Checks

```bash
yarn lint       # prettier + eslint
yarn check      # svelte-check
yarn test       # playwright + vitest
```

## Deployment

The site is deployed on Vercel with `@sveltejs/adapter-static`.
