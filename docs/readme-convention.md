# Portfolio README convention

I use this convention for my projects across [Luke Steuber](https://github.com/lukeslp), [Data Poems](https://github.com/data-poems), [Ambient Time](https://github.com/ambient-time), [Actually Useful AI](https://github.com/actually-useful-ai), and [One Impossible Thing](https://github.com/one-impossible-thing).

A README should tell someone what the project does, let them try or use it, and explain what they can change or reuse.

## Opening

1. Use the product name as the main heading.
2. Describe what it does in one or two short sentences. Give a concrete example when the name needs explanation.
3. Link to the main action, such as trying the app, installing the package, or reading the guide.
4. Show the product when a screenshot or short demonstration helps. Give images useful alt text.

Follow with the sections the project needs: getting started, examples, compatibility, configuration, building, contributing, and licensing. A small library may need only an install command and an example. A watch face needs supported watches and installation instructions.

## Links

Use ordinary text links with clear labels. Lead with the main action and link to the actual license and relevant collection where useful. Include build or package status only when the underlying workflow or package exists, and do not claim that tests pass without evidence. Avoid badges, popularity counters, and duplicate destinations.

## Voice and evidence

Write in plain language. Say what someone can do, then give the details needed to do it. Use “I” for the author's voice. Preserve collaborators' and third-party authors' credits.

Describe compatibility and testing precisely. A successful build, an emulator check, a published download, and a test on a physical device are different evidence. State the relevant version and limitations. Link to supporting details when the claim needs them.

Explain concrete accessibility features, such as keyboard navigation or screen-reader labels. Claims of compliance or clinical validity need supporting evidence.

## Licensing

Read the actual license before describing its terms. The convention does not prescribe a license. “Code / MIT” describes code covered by that license; fonts, artwork, data, copied source, and dependencies may have separate terms. Explain those terms in the license section and link to notices where needed.

Keep existing copyright and attribution notices. Do not describe a repository as open source until its licensing has been decided and documented.

## Shared footer

Use this footer on project READMEs:

```markdown
## Around here

[Luke Steuber](https://github.com/lukeslp) · [Data Poems](https://github.com/data-poems) · [Ambient Time](https://github.com/ambient-time) · [Actually Useful AI](https://github.com/actually-useful-ai) · [One Impossible Thing](https://github.com/one-impossible-thing)

Questions or collaboration:
[luke@lukesteuber.com](mailto:luke@lukesteuber.com).
```

Profiles can omit the contact sentence when it already appears nearby. Project-specific support instructions belong above the footer.

## Applying it

Apply this convention when creating, releasing, or revising a first-party repository. Bring existing public repositories into line in reviewed batches. Check every added destination and inspect the rendered README before publishing.

Adapt the structure to the material: datasets need provenance and data terms; archives need their status and any successor; profiles need an overview of the work. Private projects can use the same style with destinations available to their readers. Formatting changes do not authorize publication, ownership changes, or relicensing.
