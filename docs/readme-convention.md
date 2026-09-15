# Portfolio README convention

I use this convention for my projects across [Luke Steuber](https://github.com/lukeslp), [Data Poems](https://github.com/data-poems), [Ambient Time](https://github.com/ambient-time), [Actually Useful AI](https://github.com/actually-useful-ai), and [One Impossible Thing](https://github.com/one-impossible-thing).

A README should tell someone what the project does, let them try or use it, and explain what they can change or reuse.

## Opening

1. Use the product name as the main heading.
2. Describe what it does in one or two short sentences. Give a concrete example when the name needs explanation.
3. Place a compact badge row below that description.
4. Show the product when a screenshot or short demonstration helps. Give images useful alt text.

Follow with the sections the project needs: getting started, examples, compatibility, configuration, building, contributing, and licensing. A small library may need only an install command and an example. A watch face needs supported watches and installation instructions.

## Badges

Use Shields badges with `style=flat-square`. Aim for two or three; use at most four in the opening row. Each badge must lead somewhere useful and have readable alt text.

Keep this order, omitting badges that do not apply:

| Position | Purpose | Appearance | Destination |
| --- | --- | --- | --- |
| 1 | Primary action: Try, Get, Install, or Read | Blue `2563eb` | Live app, store listing, package, or getting-started guide |
| 2 | Actual license: for example, Code / MIT | Dark `181717` | The repository's license file or a clear explanation of its licenses |
| 3 | Collection or owner | Dark `181717` | Relevant gallery, collection, or GitHub organization |
| 4 | Optional build or package status | `flat-square`; retain meaningful status colors | The real workflow run or registry package |

Use a live status badge only when the underlying workflow or package exists. Static badges describe stable facts such as a license or destination; they must not claim that tests are passing. Avoid decorative technology lists, popularity counters, and duplicate destinations in the badge row.

For example, a Pebble project with MIT-licensed code uses this pattern. Replace the action, license, and collection destinations with ones that exist in the project:

```markdown
[![Get the app](https://img.shields.io/badge/Pebble-Get_the_app-2563eb?style=flat-square)](INSTALL.md) [![MIT code license](https://img.shields.io/badge/Code-MIT-181717?style=flat-square)](LICENSE) [![Ambient Time collection](https://img.shields.io/badge/Ambient_Time-Collection-181717?style=flat-square)](https://ambient-time.com/watch/pebble/)
```

Keep important actions available as ordinary text links or instructions too, so readers can use the README when badge images do not load.

## Voice and evidence

Write in plain language. Say what someone can do, then give the details needed to do it. Use “I” for the author's voice and credit Luke Steuber. Preserve collaborators' and third-party authors' credits.

Describe compatibility and testing precisely. A successful build, an emulator check, a published download, and a test on a physical device are different evidence. State the relevant version and limitations. Link to supporting details when the claim needs them.

Explain concrete accessibility features, such as keyboard navigation or screen-reader labels. Claims of compliance or clinical validity need supporting evidence; a badge alone cannot establish either.

## Licensing

Read the actual license before choosing its badge. The convention does not prescribe a license. “Code / MIT” describes code covered by that license; fonts, artwork, data, copied source, and dependencies may have separate terms. Explain those terms in the license section and link to notices where needed.

Keep existing copyright and attribution notices. A repository without a license must not receive an open-source license badge until its licensing has been decided and documented.

## Shared footer

Use this footer on project READMEs:

```markdown
## Around here

[Luke Steuber](https://github.com/lukeslp) · [Data Poems](https://github.com/data-poems) · [Ambient Time](https://github.com/ambient-time) · [Actually Useful AI](https://github.com/actually-useful-ai) · [One Impossible Thing](https://github.com/one-impossible-thing)

Made by [Luke Steuber](https://lukesteuber.com). Questions or collaboration:
[luke@lukesteuber.com](mailto:luke@lukesteuber.com).
```

Profiles can omit the repeated author credit and contact sentence when those already appear nearby. Project-specific support instructions belong above the footer.

## Applying it

Apply this convention when creating, releasing, or revising a first-party repository. Bring existing public repositories into line in reviewed batches. Check every added destination and inspect the rendered README before publishing.

Adapt the structure to the material: datasets need provenance and data terms; archives need their status and any successor; profiles need an overview of the work. Private projects can use the same style with destinations available to their readers. Formatting changes do not authorize publication, ownership changes, or relicensing.

Made by [Luke Steuber](https://lukesteuber.com).
