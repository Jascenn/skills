---
name: lingyi-notion-blog-pipeline
description: Manage LingYi's Notion-to-blog writing pipeline: plan and draft Chinese articles, check Notion fields and duplicate slugs, preview locally, finalize Chinese content, create English drafts from the approved Chinese source, preview English, and publish only after explicit approval. Use for LingYi blog articles, product-experience series, bilingual article workflows, Notion blog formatting, local preview, scheduled publishing, or post-publication verification.
metadata:
  author: lingyi
  version: "1.0.0"
---

# LingYi Notion Blog Pipeline

## Core rule

Run the workflow with one human approval gate:

1. Chinese source first.
2. Local Chinese preview and user approval.
3. English translation from the approved Chinese source.
4. Automated English validation.
5. Publish the validated English version.

Never create or publish the English version before Chinese content is approved.
Never modify an existing published article, Notion source, or blog code while only diagnosing a formatting issue.

## Phase 1: Chinese article

1. Identify the article's position in the series and write the transition from the previous article.
2. Fetch the Chinese Notion page before editing. Check `Title`, `Summary`, `Slug`, `Tags`, `Series`, `Date`, `Published Date`, `Status`, `Published`, links, and media.
3. Check the database for an existing page with the same slug and language. Do not create duplicates.
4. Keep new Chinese work as `Status = ✍️ Draft` and `Published = false` until approval.
5. Preserve Notion as the source of truth. Do not rewrite content into HTML or invent a Markdown replacement format.

## Notion writing rules

- Write naturally in Notion. Do not force the author to use keyboard tricks for old articles.
- For new articles, use `Enter` for a new paragraph and `Shift + Enter` for a line break inside the same paragraph when a deliberate line break is needed.
- Do not insert full-width spaces, zero-width spaces, `&nbsp;`, or invisible placeholders to create spacing.
- A short sentence may be its own paragraph when it is a deliberate turn or emphasis. Do not merge paragraphs only to hide a rendering symptom.
- Judge paragraph structure from the intended meaning, not from the number of characters alone.
- Old published articles are out of scope unless the user explicitly asks to revise them.

## Chinese preview gate

1. Start the local blog preview using the repository's existing command and an available port.
2. Preview the Chinese route before writing English.
3. Check title, date, tags, series navigation, links, image placement, comments, mobile/desktop layout, and paragraph rhythm.
4. If the user reports a visual mismatch, compare the Notion source and the same live route before changing anything.
5. Do not infer that different spacing means different code. Compare the actual source blocks, rendered DOM, and current build/cache.
6. Stop and ask for approval when Chinese content or layout is not approved.

## Phase 2: English draft

After Chinese approval:

1. Re-fetch the final Chinese page. Treat it as the only translation source.
2. Check for an existing English page with the same slug. Reuse/update only after confirming it is the intended page; otherwise create one.
3. Preserve the same slug, images, links, media order, series relationship, and paragraph structure.
4. Translate title, summary, and body. Keep product names, commands, URLs, and code identifiers accurate.
5. Set `Language = 🇺🇸 En-US`, `Status = ✍️ Draft`, and `Published = false`.
6. Read the created page back independently. Check that Chinese source text is not accidentally copied into the English body and that media count/order matches.

## English validation and publish

1. Create the English page as a draft from the approved Chinese source.
2. Run automated checks before publishing: no unintended Chinese text, same slug, same image/link count, matching media order, complete title/summary/tags/series/date fields, and no duplicate English page.
3. Publish by setting `Status = ✅ Published` and `Published = true` only. Do not wait for a second manual approval unless the user asks to review English separately.
4. Preserve the planned `Published Date`. Notion automation may overwrite it with the current time; read back immediately and restore the planned date if it changed.
5. Read the Notion page back after publishing. Confirm status, boolean, date, slug, summary, tags, series, and media.
6. Open the local English preview or public URL for a post-publish smoke check when available. If network access is unavailable, report publication as written in Notion but public reachability as unverified.

## Formatting diagnosis

Use this order before making a change:

1. Compare the Notion block structure of the affected article with a known-good article.
2. Compare the rendered DOM and paragraph count on the same build.
3. Check whether the difference is caused by paragraph text length, empty blocks, cache/build mismatch, or a converter regression.
4. Make one minimal change at a time and preview it locally.
5. Never change a general converter or global CSS to fix one article without explicit approval and a rollback plan.

The observed LingYi pattern is that short paragraphs can look more spacious even with identical code and margins: the earlier visual rhythm came from paragraphs naturally wrapping to multiple lines. Treat this as a content-length/layout interaction, not proof of a code difference.

## Publishing checklist

- [ ] Chinese source fetched and duplicate slug checked.
- [ ] Chinese fields and media verified.
- [ ] Chinese local preview approved.
- [ ] English created from approved Chinese source.
- [ ] English fields and media read back.
- [ ] English automated checks pass.
- [ ] English published from the approved Chinese source.
- [ ] `Status` and `Published` persisted.
- [ ] Planned date preserved after automation.
- [ ] Public URL checked or marked unverified.

## Safety

- Keep backups before batch field changes or schedule changes.
- Do not commit, push, deploy, or publish without explicit approval.
- Preserve unrelated worktree changes.
- Report each unverified step separately; never turn a network failure into a claim of successful deployment.
