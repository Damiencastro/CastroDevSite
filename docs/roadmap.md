# Roadmap

Planned work for the site, grouped into phases and listed in the order I intend to do them.

This document describes what is planned, not what exists. For the current state, see [architecture.md](architecture.md) and [operations.md](operations.md). A phase is removed from here once it is finished and the other documents have been updated to match.

## Goals

The site exists to present my work to recruiters and other developers, and I am actively looking for a job. That sets two priorities: what is public should look finished, and the repository itself should hold up to inspection.

There is no fixed date, but the job search means sooner is better. Three pieces of content have to be written or gathered before the pages that show them can be finished: the about text, a profile photo, and a resume PDF. None of them needs code, so they can be prepared while phase 1 is under way.

## Phase 1: Secure the pipeline

Close the findings in [security-audit.md](security-audit.md) on a `security_fix` branch, before adding features that depend on Firestore.

- **Workflow hardening:** protect `main` with a ruleset, pin actions to commit SHAs, declare token permissions on the merge workflow, and serialize deploys (findings 1, 2, 5, 13).
- **Checks in CI:** run the tests before the build, and turn on Dependabot alerts and updates (finding 6).
- **Firestore rules in the repository:** add `firestore.rules`, deployed with the site, allowing public reads on the content collections and no writes (finding 4).
- **Credential review:** check the deploy service account's roles and restrict the web API key (findings 3, 10). These need the Google Cloud console.
- **Billing guard:** add a budget alert on the Google Cloud project. This is not in the audit.
- **Simpler config:** commit the Firebase web config and delete the generation step, once the rules and key restrictions are in place (findings 9, 11, 14).
- **Response headers:** add the basic security headers in `firebase.json` (finding 7).
- **Documentation catch-up:** record the custom domain and the items still listed as unverified in `operations.md`.

The audit already sets the order.

## Phase 2: Finish the static pages

Replace or remove everything unfinished that needs no backend. This is the fastest way to make the public site look complete.

Ready to build now:

- **Contact page:** remove the disabled form. The page keeps the email and LinkedIn links, which are already live.
- **Palette:** `midnight` is final. Delete the `slate`, `forest`, and `plum` palettes and the development switcher, and record the change in [decisions.md](decisions.md) as a follow-up to decision 10.
- **Page titles:** give each route its own browser title.
- **Not found page:** show one for unknown URLs instead of redirecting to home.

Waiting on content:

- **About page:** needs the about text.
- **Home page:** needs a profile photo to replace the initials.
- **Resume:** needs a PDF to enable the download button.

The portfolio and blog placeholders stay until phase 3. Writing real entries into the pages first would put content live sooner, but the work would be repeated when it moved to Firestore.

## Phase 3: Portfolio and blog content from Firestore

Make the portfolio and blog pages read real content, as planned in decision 11 of [decisions.md](decisions.md).

Content is written as Markdown files in the repository and uploaded by a script. Nothing is edited in the Firebase console, and the site has no admin page or sign-in.

- **Data model:** add a `slug` to both models, plus the fields the pages already display, such as tech stack, tags, excerpt, and reading time. A blog post body is Markdown.
- **Content files:** choose a folder and a file format for projects and posts, with the fields above as front matter.
- **Upload script:** read the content files and write them to Firestore. The script runs on my machine with administrator credentials, so the Firestore rules still deny every write from the browser.
- **Images:** store project screenshots in Firebase Storage, uploaded by the same script. Add `storage.rules` to the repository, allowing public reads and no writes.
- **Service:** look items up by slug, and add a method for a single project.
- **Markdown rendering:** add a renderer to the app for post bodies, with its output sanitised.
- **Pages:** build the portfolio and blog list and detail pages against the service, with loading, empty, and error states.
- **Home page:** read featured projects and recent posts from Firestore instead of placeholder arrays.
- **Local development:** make Firestore-backed pages work under `ng serve`.
- **Authoring guide:** document how to add a project or post.
- **Tests:** cover the service, the upload script, and the new pages.
- **Launch content:** MIDAS and MobiNav, each with screenshots.

Check before starting on images: Firebase Storage may require the paid Blaze plan, which the project is not on. If it does, either accept the plan with the phase 1 budget alert in place, or commit the screenshots under `public/` instead.

## Phase 4: Discoverability and polish

Search visibility and link previews both matter, so prerendering stays in the plan.

- **Rendering:** prerender pages at build time so that search engines and link previews see the content. This revisits decision 3. Prerendered portfolio and blog pages take their content from Firestore during the build, so uploading new content will also need to trigger a build.
- **Sharing metadata:** descriptions and preview images for links shared on LinkedIn and elsewhere.
- **Sitemap and robots file.**
- **Analytics:** add a privacy-friendly service that sets no cookies, so the site needs no consent banner. The service is still to be chosen.
- **Performance:** load the Firebase SDK only on pages that use it.
- **Accessibility review** of every page.

## Not planned yet

Ideas worth keeping, with no commitment:

- Replace the deploy key with Workload Identity Federation (audit finding 3).
- Firebase App Check (audit finding 10).
- A separate Firebase project for pull request previews (audit finding 8). This becomes necessary only if the app ever writes data.
- A working contact form, through a third-party form service.
- Search or tag filtering on the blog.
- A light and dark mode toggle for visitors.
