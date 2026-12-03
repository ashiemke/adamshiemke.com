---
name: blog-publishing
description: Draft, revise, preview, illustrate, or publish posts for the adamshiemke.com Astro blog. Use for editorial and release requests in this repo, including edits to the personal README page.
---

# Blog publishing

Work from the blog repository root. Use the [repo README](../../../README.md) for the post format, components, and local commands. Use the [principles essay](../../../src/content/blog/durable-principles-for-agentic-engineering.mdx) as a worked MDX example. The personal README has a separate source at `src/content/readme.mdx`.

## Draft or revise

- Start from the supplied outline, copy, or existing post. Preserve the author's wording unless asked to edit it. Keep published slugs and section links stable when revising.
- Use Markdown for ordinary posts and MDX when the post needs site components. Set `title`, `description`, and `pubDate` for a new post. Keep the original publication date on revisions and use `updatedDate` when appropriate.
- Keep unpublished drafts local or on a working branch. Every post under `src/content/blog/` is included in the production build. The `status` field is a visible label, and a future `pubDate` still produces a public page when deployed.
- When the request calls for art, use the [illustration guide](../../../src/assets/drolleries/README.md) for references, the image brief, export settings, and placement. Use `Drollery` for standalone marginalia and `PrincipleLead` to align art with a section's opening paragraph.

## Prepare for review

- Check the rendered title, slug, dates, links, citations, and any new assets. Run `npm run build` and preview the affected route. For visual changes, check desktop and phone widths in light and dark mode, including art placement and horizontal overflow.
- Hand back the preview and flag any editorial decisions still open. Draft and review requests stay unpublished.

## Publish

- An explicit request to publish or push authorizes the release within the requested scope. Review the diff, include the approved copy and assets, and run the build if the exact changes have yet to be checked.
- The primary destination is `ashiemke/adamshiemke.com` on `main`, which deploys to [adamshiemke.com](https://adamshiemke.com/). The mirror is `ashiemke/ashiemke.github.io` on `main`, which deploys to [ashiemke.github.io](https://ashiemke.github.io/). Verify the configured push URLs before pushing. Since `origin` can fan out to both repos, push directly to the authorized repository when only one is in scope. Both destinations should receive the same commit when the user authorizes both.
- Once pushed, check the live route and confirm it serves the new version and assets. For a new post, also check the home page and `/rss.xml`. Verify each authorized deployment independently and report the commit and live links. If a deploy fails or takes too long, report what pushed and what remains pending.
