# Open-source contributions

My work on other people's projects, in one place. Each pull request and issue below lives on the
original project, so the links stay valid even though I no longer keep the forks.

| Project | Contribution | Status |
|---|---|---|
| [mozilla/web-ext](https://github.com/mozilla/web-ext) ![stars](https://img.shields.io/github/stars/mozilla/web-ext?style=flat-square&label=%E2%98%85) | [PR #3808](https://github.com/mozilla/web-ext/pull/3808): stop `web-ext sign` failing on AMO gateway timeouts | Closed after maintainer review |
| [opencollective/opencollective](https://github.com/opencollective/opencollective) ![stars](https://img.shields.io/github/stars/opencollective/opencollective?style=flat-square&label=%E2%98%85) | [PR #8903](https://github.com/opencollective/opencollective/pull/8903): close the profile menu when opening Preview Features | Closed |
| [digithings-ai/digithings](https://github.com/digithings-ai/digithings) | [PR #2458](https://github.com/digithings-ai/digithings/pull/2458): React hydration error on the home pages | Closed after maintainer review |
| [JaganParida/GradeFlow](https://github.com/JaganParida/GradeFlow) | [Issue #1](https://github.com/JaganParida/GradeFlow/issues/1): missing `.gitattributes` causes a 25,000-line phantom diff on Windows | Open |

---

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
