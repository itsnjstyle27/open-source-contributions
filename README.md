# Open-source contributions

My work on other people's projects, in one place. Each pull request and issue below lives on the
original project, so the links stay valid even though I no longer keep the forks.

| Project | Contribution | Status |
|---|---|---|
| [mozilla/web-ext](https://github.com/mozilla/web-ext) (3.1k stars) | [PR #3808](https://github.com/mozilla/web-ext/pull/3808): stop `web-ext sign` failing on AMO gateway timeouts | Closed after maintainer review |
| [opencollective/opencollective](https://github.com/opencollective/opencollective) (2.3k stars) | [PR #8903](https://github.com/opencollective/opencollective/pull/8903): close the profile menu when opening Preview Features | Closed |
| [digithings-ai/digithings](https://github.com/digithings-ai/digithings) | [PR #2458](https://github.com/digithings-ai/digithings/pull/2458): React hydration error on the home pages | Closed after maintainer review |
| [JaganParida/GradeFlow](https://github.com/JaganParida/GradeFlow) | [Issue #1](https://github.com/JaganParida/GradeFlow/issues/1): missing `.gitattributes` causes a 25,000-line phantom diff on Windows | Open |
| [mdn/content](https://github.com/mdn/content) (11.1k stars) | [PR #46231](https://github.com/mdn/content/pull/46231): fix the VRAM budget advice and canvas sizing guidance on the WebGL best practices page | Open |
| [nuxt/ui](https://github.com/nuxt/ui) (7k stars) | [PR #7261](https://github.com/nuxt/ui/pull/7261): keep `USelect` corners rounded in a `UFieldGroup` when it has a `name` | Merged |
| [QwikDev/qwik](https://github.com/QwikDev/qwik) (22.1k stars) | [PR #9270](https://github.com/QwikDev/qwik/pull/9270): explain controlled and uncontrolled inputs in the React cheat sheet | Open |

## mozilla/web-ext: AMO timeouts during source upload

**Problem.** `web-ext sign` crashed CI pipelines with `Uploading source failed` whenever addons.mozilla.org
answered the source-code upload with a 502, 503 or 504, even though AMO often finished processing the
upload in the background ([#3807](https://github.com/mozilla/web-ext/issues/3807)).

**What I did.** Changed `submit-addon.js` to log a warning instead of throwing on those gateway errors,
with unit tests (+53 / −2 across 4 files).

**Outcome.** The maintainers discussed it and decided web-ext shouldn't assume an upload succeeded
after a 5xx response. They suggested relaxing the check in the CI job instead.

## opencollective: Preview Features modal and the profile menu

**Problem.** Opening **Preview Features** from the profile menu left the menu open behind the modal,
unlike every other entry in that menu ([#7143](https://github.com/opencollective/opencollective/issues/7143)).

**What I did.** The modal was rendered inside the menu's content, so closing the menu unmounted the
modal too. I moved the modal outside the menu and closed the menu on click. I submitted the fix as a
patch to the issue-tracking repository.

**Outcome.** Closed by a maintainer.

## digithings: hydration error on the home pages

**Problem.** The digithings.ai and digiquant.io home pages hit an intermittent React hydration error
(#418) ([#2244](https://github.com/digithings-ai/digithings/issues/2244)).

**What I did.** Changed the `useMotionSafe` hook in the motion primitives (+3 / −1).

**Outcome.** The maintainer reviewed it in detail and explained that the change hid the mismatch
instead of fixing its cause. They said they're happy to reopen a reworked approach that targets the
real mismatch.

## GradeFlow: phantom diff on Windows clones

**Problem.** Cloning the repository on Windows shows all 50 source files as modified
(25,129 lines changed with no real content change), because the repo stores LF line endings and has no
`.gitattributes` to keep them consistent.

**What I did.** Reported it with a reproduction and the impact on reviews, and offered a fix as a
pull request.

## mdn/content: WebGL best practices page

**Problem.** Parts of the WebGL best practices page were outdated or didn't hold up. It said mobile
devices have smaller screens, though many phones have as many device pixels as a laptop. Its
depth/stencil memory note had no practical takeaway. Its canvas sizing example also made apps wait on a
promise instead of using the usual `ResizeObserver` pattern
([#26597](https://github.com/mdn/content/issues/26597)).

**What I did.** Fixed the VRAM budget advice and explained how the depth/stencil note feeds into a VRAM
estimate. I also made `ResizeObserver` with `device-pixel-content-box` the main recommendation for
high-DPI canvases, and replaced the example with one that sizes the canvas in the observer callback,
with a fallback for Safari (+36 / −22). I left the issue's texStorage point alone because I couldn't
confirm it was still true.

**Outcome.** Open, waiting for review.

## nuxt/ui: Select corners in a FieldGroup

**Problem.** A `USelect` with a `name` inside a form lost its rounded end corners in a `UFieldGroup`
([#5110](https://github.com/nuxt/ui/issues/5110)). `USelectMenu` had the same bug.

**What I did.** Found that Reka UI renders a hidden native `<select>` (or `<input>`) right after the
trigger, so the trigger was never the group's `:last-child`. I changed the Select theme to skip those
hidden elements when looking for the last item, and added FieldGroup snapshot tests (+109 / −3 across
5 files).

**Outcome.** Merged on 22 October 2026. The lead maintainer approved it, confirmed the fix in the
REPL, and said the issue had been bugging him for a long time.

## Qwik: controlled and uncontrolled inputs

**Problem.** The docs didn't explain how controlled and uncontrolled inputs work in Qwik, which is
confusing for people coming from React ([#6336](https://github.com/QwikDev/qwik/issues/6336)).

**What I did.** Added two sections to the React cheat sheet. One covers native inputs (`checked`,
`onChange$` and `bind:checked`). The other shows a reusable `Toggle` component that uses `open`,
`bind:open` and `onChange$` the same way native inputs do (+138 lines).

**Outcome.** Open, waiting for review.
