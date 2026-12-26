# Open-source contributions

My work on other people's projects, in one place: **60 merged pull requests across 15 repositories**, as of
26 December 2026. Each one was reviewed by the project's maintainers. GitHub has the
[current list](https://github.com/search?q=author%3Aitsnjstyle27+is%3Apr+is%3Amerged+-user%3Aitsnjstyle27+-user%3ASK8-infi+-user%3Asinghsrijan46&type=pullrequests).

| Project | Merged | What it is |
|---|---|---|
| [Kubescape](https://github.com/search?q=org%3Akubescape+author%3Aitsnjstyle27+is%3Apr+is%3Amerged&type=pullrequests) | 26 | Kubernetes security scanner (12k stars), its rules, its admission policies and a Git link parser |
| [SageMath](https://github.com/sagemath/sage/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | 11 | Mathematics software |
| [PipeCD](https://github.com/pipe-cd/pipecd/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | 7 | Continuous delivery |
| [OpenMRS](https://github.com/search?q=org%3Aopenmrs+author%3Aitsnjstyle27+is%3Apr+is%3Amerged&type=pullrequests) | 5 | Medical records platform: the cohort builder and the patient chart |
| [Headlamp](https://github.com/kubernetes-sigs/headlamp/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | 2 | Kubernetes SIG UI (7.8k stars) |
| [Qwik](https://github.com/QwikDev/qwik/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | 2 | Web framework (22k stars) |
| [MDN Web Docs](https://github.com/mdn/content/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | 2 | Web reference by Mozilla (11k stars) |
| [Music Blocks](https://github.com/sugarlabs/musicblocks/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | 2 | Visual music programming by Sugar Labs |
| [Nuxt UI](https://github.com/nuxt/ui/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | 1 | Vue component library (7k stars) |
| [BabyNest](https://github.com/AOSSIE-Org/BabyNest/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | 1 | Pregnancy companion app by AOSSIE |
| [IndexedDB Import Export](https://github.com/AOSSIE-Org/IndexedDB-Import-Export/pulls?q=is%3Apr+author%3Aitsnjstyle27+is%3Amerged) | 1 | Browser database backups by AOSSIE |

<details>
<summary><b>All 60 merged pull requests</b></summary>

**kubescape/kubescape**

- [#7300](https://github.com/kubescape/kubescape/pull/7300) fix(terraform): keep scanning when one manifest is not a Kubernetes object (24 Dec 2026)
- [#7284](https://github.com/kubescape/kubescape/pull/7284) fix(scan): don't print the credentials of a repository link (24 Dec 2026)
- [#7233](https://github.com/kubescape/kubescape/pull/7233) fix(scan): scan only the folder or file a repository link names (23 Dec 2026)
- [#7250](https://github.com/kubescape/kubescape/pull/7250) Scan Terraform resources that use yamldecode and yamlencode (23 Dec 2026)
- [#7228](https://github.com/kubescape/kubescape/pull/7228) fix(scan): clone the tag named by an Azure DevOps ?version=GT link (23 Dec 2026)
- [#7181](https://github.com/kubescape/kubescape/pull/7181) fix(terraform): give each projected volume source its own entry (22 Dec 2026)
- [#7169](https://github.com/kubescape/kubescape/pull/7169) fix(terraform): scan kubernetes_replication_controller resources (22 Dec 2026)
- [#7087](https://github.com/kubescape/kubescape/pull/7087) fix(lsp): keep code action data on resolve and tell a new exceptions file from a dangling symlink (19 Dec 2026)
- [#6472](https://github.com/kubescape/kubescape/pull/6472) fix(watch): identify objects that a control builds from related objects (10 Dec 2026)
- [#6476](https://github.com/kubescape/kubescape/pull/6476) fix(watch): list changed and renamed findings under a heading, with how many more (10 Dec 2026)
- [#6422](https://github.com/kubescape/kubescape/pull/6422) docs: keep the master key for decrypt and qualify output limits (10 Dec 2026)
- [#6299](https://github.com/kubescape/kubescape/pull/6299) fix(rules): count deletecollection on nodes in steal-privileged-pods-v1 (7 Dec 2026)
- [#6335](https://github.com/kubescape/kubescape/pull/6335) fix(rules): ignore escalate on clusterroles granted through a RoleBinding (7 Dec 2026)
- [#4675](https://github.com/kubescape/kubescape/pull/4675) fix(rules): scope impersonation grants made through RoleBindings (9 Nov 2026)
- [#4638](https://github.com/kubescape/kubescape/pull/4638) fix(rules): report get on pods/exec in weak-namespace-pod-rce-v1 (7 Nov 2026)
- [#4515](https://github.com/kubescape/kubescape/pull/4515) fix(scan): keep the source of a single JSON or Terraform file (2 Nov 2026)
- [#4474](https://github.com/kubescape/kubescape/pull/4474) fix(config): trim whitespace around keys in config view and delete (30 Oct 2026)
- [#4354](https://github.com/kubescape/kubescape/pull/4354) fix(scan): reject a whitespace-only --format (26 Oct 2026)
- [#4297](https://github.com/kubescape/kubescape/pull/4297) fix(imagescan): clear GCP session before validating a new login (23 Oct 2026)

**kubescape/regolibrary**

- [#1134](https://github.com/kubescape/regolibrary/pull/1134) fix(C-0042): report SSH servers that a Service reaches by port name (23 Dec 2026)
- [#1109](https://github.com/kubescape/regolibrary/pull/1109) fix(C-0291): pass kube-proxy's default metrics address and fail non-loopback ones (16 Dec 2026)
- [#1108](https://github.com/kubescape/regolibrary/pull/1108) fix(C-0075): don't flag digest-pinned images tagged latest (15 Dec 2026)
- [#1099](https://github.com/kubescape/regolibrary/pull/1099) fix(C-0090): detect Grafana OSS, Enterprise and digest-pinned images (14 Dec 2026)
- [#1098](https://github.com/kubescape/regolibrary/pull/1098) fix(C-0087): read containerd versions that carry a distribution suffix (14 Dec 2026)

**kubescape/go-git-url**

- [#40](https://github.com/kubescape/go-git-url/pull/40) fix(github): read the branch from raw and refs/heads links (23 Dec 2026)

**kubescape/cel-admission-library**

- [#232](https://github.com/kubescape/cel-admission-library/pull/232) fix(C-0075): allow digest-pinned images tagged latest (16 Dec 2026)

**sagemath/sage**

- [#43423](https://github.com/sagemath/sage/pull/43423) Fix crash of Sage when drawing from an empty GeneralDiscreteDistribution (25 Dec 2026)
- [#43416](https://github.com/sagemath/sage/pull/43416) Fix rank and unrank of integer vectors of sum 0 or length 0 (25 Dec 2026)
- [#43387](https://github.com/sagemath/sage/pull/43387) Fix plane partitions in boxes with a side of length 0 (25 Dec 2026)
- [#43349](https://github.com/sagemath/sage/pull/43349) Fix the membership test of Tuples and UnorderedTuples (25 Dec 2026)
- [#43346](https://github.com/sagemath/sage/pull/43346) Fix membership test for Combinations of a multiset (25 Dec 2026)
- [#43341](https://github.com/sagemath/sage/pull/43341) Fix the count of Lyndon words of length 0 and of an all-zero evaluation (25 Dec 2026)
- [#43099](https://github.com/sagemath/sage/pull/43099) Return 1 from multinomial() with no arguments (25 Nov 2026)
- [#43114](https://github.com/sagemath/sage/pull/43114) Make the empty graph vertex transitive and ignore empty partition cells in is_vertex_transitive (14 Nov 2026)
- [#43093](https://github.com/sagemath/sage/pull/43093) Link the titles in the PDF reference index to the PDF files (8 Nov 2026)
- [#43036](https://github.com/sagemath/sage/pull/43036) Allow multiplying an ideal of an order by a number field element on the left (8 Nov 2026)
- [#43052](https://github.com/sagemath/sage/pull/43052) Raise ValueError instead of asserting in ModulesWithBasis coefficient (28 Oct 2026)

**pipe-cd/pipecd**

- [#7788](https://github.com/pipe-cd/pipecd/pull/7788) Show the error text in the Kubernetes plugins' apply logs (24 Dec 2026)
- [#7861](https://github.com/pipe-cd/pipecd/pull/7861) Pull variant images with the variant's copy of image pull Secrets (24 Dec 2026)
- [#7868](https://github.com/pipe-cd/pipecd/pull/7868) Show why Terraform failed in plan previews and drift detection (24 Dec 2026)
- [#7834](https://github.com/pipe-cd/pipecd/pull/7834) Keep Terraform data source lines whole in the sync state details (20 Dec 2026)
- [#7768](https://github.com/pipe-cd/pipecd/pull/7768) Set Content-Type on webhook notifications (13 Dec 2026)
- [#7537](https://github.com/pipe-cd/pipecd/pull/7537) Check every RBAC policy in the role dialog (14 Nov 2026)
- [#7523](https://github.com/pipe-cd/pipecd/pull/7523) Fix how the log viewer reads ANSI escape codes (26 Oct 2026)

**openmrs/openmrs-esm-cohortbuilder-app**

- [#791](https://github.com/openmrs/openmrs-esm-cohortbuilder-app/pull/791) (fix) Keep the downloaded search results in valid columns (12 Nov 2026)
- [#790](https://github.com/openmrs/openmrs-esm-cohortbuilder-app/pull/790) (fix) Fix the wording of the drug order search description (12 Nov 2026)
- [#776](https://github.com/openmrs/openmrs-esm-cohortbuilder-app/pull/776) (fix) O3-6184: Show the first page of new search results (2 Nov 2026)
- [#777](https://github.com/openmrs/openmrs-esm-cohortbuilder-app/pull/777) (fix) Keep the value 0 in a numeric concept search (2 Nov 2026)

**openmrs/openmrs-esm-patient-chart**

- [#3856](https://github.com/openmrs/openmrs-esm-patient-chart/pull/3856) (fix) Fix the spelling of the order config error in en.json (5 Nov 2026)

**kubernetes-sigs/headlamp**

- [#8302](https://github.com/kubernetes-sigs/headlamp/pull/8302) backend: Load the existing files when KUBECONFIG lists a missing one (24 Nov 2026)
- [#8271](https://github.com/kubernetes-sigs/headlamp/pull/8271) backend: cmd: Trim spaces around --proxy-urls entries (5 Nov 2026)

**QwikDev/qwik**

- [#9379](https://github.com/QwikDev/qwik/pull/9379) fix(router): share the SSG adapter's app build state across plugin instances (11 Nov 2026)
- [#9270](https://github.com/QwikDev/qwik/pull/9270) docs: explain controlled and uncontrolled inputs in the React cheat sheet (1 Nov 2026)

**mdn/content**

- [#46382](https://github.com/mdn/content/pull/46382) WebGPU examples: remove TypeScript type annotations from JavaScript code (5 Nov 2026)
- [#46231](https://github.com/mdn/content/pull/46231) WebGL best practices: restructure and update (31 Oct 2026)

**sugarlabs/musicblocks**

- [#10795](https://github.com/sugarlabs/musicblocks/pull/10795) docs(guide): restore the rotate and invert examples in the mode widget section (13 Dec 2026)
- [#10250](https://github.com/sugarlabs/musicblocks/pull/10250) fix(musicutils): treat E♯ and F♭ as letter names, not solfege (7 Nov 2026)

**nuxt/ui**

- [#7261](https://github.com/nuxt/ui/pull/7261) fix(Select/SelectMenu): keep rounded corners in `FieldGroup` inside a form (22 Oct 2026)

**AOSSIE-Org/BabyNest**

- [#269](https://github.com/AOSSIE-Org/BabyNest/pull/269) fix: refresh assistant context after blood pressure and profile changes (27 Oct 2026)

**AOSSIE-Org/IndexedDB-Import-Export**

- [#125](https://github.com/AOSSIE-Org/IndexedDB-Import-Export/pull/125) fix(serialization): keep NaN, Infinity and -0 in backups (9 Dec 2026)

</details>

## Notes on some of them

### Kubescape: scanning one folder of a repository

**Problem.** A link to one folder or file of a repository scanned the whole repository, with no warning. On
`kubernetes/examples`, a link to `web/guestbook` reported 220 resources, 171 of them from `_archived/`.

**What I did.** Made the scan start from the folder or file that the link names, for GitHub, GitLab, Bitbucket
and Azure DevOps links. A path that isn't in the repository is now an error
([#7233](https://github.com/kubescape/kubescape/pull/7233), +882 / -19 across 12 files).

**Outcome.** Merged on 23 December 2026 after three rounds of changes. The maintainer asked for credentials to be
hidden in the new error messages and for the Terraform files that the scan leaves out to be reported.

### Kubescape: false alarms about impersonation

**Problem.** A rule warned about impersonating users and groups through a RoleBinding, although Kubernetes gives
those grants no effect. A namespace admin was reported twice.

**What I did.** Made the rule check each resource against the kind of binding, so a RoleBinding is only reported
for service accounts and wildcards ([#4675](https://github.com/kubescape/kubescape/pull/4675), +356 / -1 across
21 files).

**Outcome.** Merged on 9 November 2026.

### PipeCD: the reason a Terraform plan failed

**Problem.** When Terraform failed in a plan preview or in drift detection, PipeCD only said `exit status 1`. The
author had to run Terraform by hand to see why.

**What I did.** Added Terraform's own error message to the error, such as the name of the variable that has no
value ([#7868](https://github.com/pipe-cd/pipecd/pull/7868), +196 / -4 across 7 files).

**Outcome.** Merged on 24 December 2026.

### Headlamp: one missing kubeconfig file hid every cluster

**Problem.** If `KUBECONFIG` listed a file that didn't exist, Headlamp started with no clusters at all, even when
the other files were fine. `kubectl` skips the missing file.

**What I did.** Made startup load the files that exist, as Headlamp's own file watcher already did
([#8302](https://github.com/kubernetes-sigs/headlamp/pull/8302), +36 / -4 across 3 files).

**Outcome.** Merged on 24 November 2026. Another contributor built the branch and compared it with the main one.

### Qwik: a false "SSG was skipped" message

**Problem.** Every `vite build` with the static generation adapter said that static generation was skipped, right
before it generated the pages ([#9364](https://github.com/QwikDev/qwik/issues/9364)).

**What I did.** Found that Vite builds the server part with a second copy of the plugin, which never saw what the
first copy had recorded. I moved that state to one place that both copies read
([#9379](https://github.com/QwikDev/qwik/pull/9379), +401 / -87 across 3 files).

**Outcome.** Merged on 11 November 2026.

### Qwik: controlled and uncontrolled inputs

**Problem.** The docs didn't explain how controlled and uncontrolled inputs work in Qwik, which is
confusing for people coming from React ([#6336](https://github.com/QwikDev/qwik/issues/6336)).

**What I did.** Added two sections to the React cheat sheet
([#9270](https://github.com/QwikDev/qwik/pull/9270)). One covers native inputs (`checked`, `onChange$` and `bind:checked`). The other shows a reusable `Toggle` component that uses `open`,
`bind:open` and `onChange$` the same way native inputs do (+144 lines).

**Outcome.** Merged on 1 November 2026.

### IndexedDB Import Export: numbers lost in backups

**Problem.** `JSON.stringify` cannot write `NaN`, `Infinity` or `-0`, so a backup silently changed those values, and
a record with an infinite key could not be imported at all
([#124](https://github.com/AOSSIE-Org/IndexedDB-Import-Export/issues/124)).

**What I did.** Stored those four numbers as tagged values and turned them back into numbers on import
([#125](https://github.com/AOSSIE-Org/IndexedDB-Import-Export/pull/125), +83 / -2 across 5 files).

**Outcome.** Merged on 9 December 2026.

### MDN: WebGL best practices page

**Problem.** Parts of the WebGL best practices page were outdated or didn't hold up. It said mobile
devices have smaller screens, though many phones have as many device pixels as a laptop. Its
depth/stencil memory note had no practical takeaway. Its canvas sizing example also made apps wait on a
promise instead of using the usual `ResizeObserver` pattern
([#26597](https://github.com/mdn/content/issues/26597)).

**What I did.** Removed the per-pixel VRAM budget advice, which didn't hold across devices, and explained what
the depth/stencil note means in practice. I also made `ResizeObserver` with `device-pixel-content-box` the
main recommendation for high-DPI canvases, and replaced the example with one that sizes the canvas in the
observer callback, with a fallback for Safari ([#46231](https://github.com/mdn/content/pull/46231)). I left
the issue's texStorage point alone because I couldn't confirm it was still true.

**Outcome.** Merged on 31 October 2026. The maintainer also grouped the page's long list of sections and
fixed a few other outdated claims in the same pull request.

### Nuxt UI: Select corners in a FieldGroup

**Problem.** A `USelect` with a `name` inside a form lost its rounded end corners in a `UFieldGroup`
([#5110](https://github.com/nuxt/ui/issues/5110)). `USelectMenu` had the same bug.

**What I did.** Found that Reka UI renders a hidden native `<select>` (or `<input>`) right after the
trigger, so the trigger was never the group's `:last-child`. I changed the Select theme to skip those
hidden elements when looking for the last item, and added FieldGroup snapshot tests (+109 / -3 across
5 files, [#7261](https://github.com/nuxt/ui/pull/7261)).

**Outcome.** Merged on 22 October 2026. The lead maintainer approved it, confirmed the fix in the
REPL, and said the issue had been bugging him for a long time.

## Not merged

### mozilla/web-ext: AMO timeouts during source upload

**Problem.** `web-ext sign` crashed CI pipelines with `Uploading source failed` whenever addons.mozilla.org
answered the source-code upload with a 502, 503 or 504, even though AMO often finished processing the
upload in the background ([#3807](https://github.com/mozilla/web-ext/issues/3807)).

**What I did.** Changed `submit-addon.js` to log a warning instead of throwing on those gateway errors,
with unit tests ([#3808](https://github.com/mozilla/web-ext/pull/3808), +53 / -2 across 4 files).

**Outcome.** The maintainers discussed it and decided web-ext shouldn't assume an upload succeeded
after a 5xx response. They suggested relaxing the check in the CI job instead.

### Open Collective: Preview Features modal and the profile menu

**Problem.** Opening **Preview Features** from the profile menu left the menu open behind the modal,
unlike every other entry in that menu ([#7143](https://github.com/opencollective/opencollective/issues/7143)).

**What I did.** The modal was rendered inside the menu's content, so closing the menu unmounted the
modal too. I moved the modal outside the menu and closed the menu on click. I submitted the fix as a
patch to the issue-tracking repository ([#8903](https://github.com/opencollective/opencollective/pull/8903)).

**Outcome.** Closed by a maintainer.

### digithings: hydration error on the home pages

**Problem.** The digithings.ai and digiquant.io home pages hit an intermittent React hydration error
(#418).

**What I did.** Changed the `useMotionSafe` hook in the motion primitives (+3 / -1).

**Outcome.** The maintainer reviewed it in detail and explained that the change hid the mismatch
instead of fixing its cause. They said they're happy to reopen a reworked approach that targets the
real mismatch. The repository is no longer public.

### GradeFlow: phantom diff on Windows clones

**Problem.** Cloning the repository on Windows shows all 50 source files as modified
(25,129 lines changed with no real content change), because the repo stores LF line endings and has no
`.gitattributes` to keep them consistent.

**What I did.** Reported it with a reproduction and the impact on reviews, and offered a fix as a
pull request.

**Outcome.** The repository is no longer public.
