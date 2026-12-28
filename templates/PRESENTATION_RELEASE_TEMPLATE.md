# Presentation release description

Use this text for the GitHub Release of a presentation export
([how to publish](../presentation/README.md#publishing-a-version)). It describes
one frozen set of files, so it has to stay true after the next release.

- Name what the files are and give dates. Do not write "current", "latest" or
  "the submission build": a later release makes that false. Write "submitted on
  2026-10-29" or "made after the submission" instead.
- Take the source commit, workflow run and slide counts from
  `presentation-manifest.json`, and check them before you publish.
- Name presenters and slide authors only when the deck, the event brief or the
  commit history shows them. The account that published the release is not proof.
  Write "Not recorded" when nothing shows it.
- State a license only for what it covers. List fonts, pictures, music and logos
  that have other terms. Write "Not confirmed" for an open question, and keep the
  release a draft until it is answered.

## Title

`<event and round>: <N> slides, <languages>, <YYYY-MM-DD>`

## Description

```markdown
Slides of the <event and round> talk about <subject>, exported on <YYYY-MM-DD>.
<One sentence: submitted on <date>, shown on <date>, or made after the submission.>
This is a presentation, not a software release.

- **Slides:** <N> per language (<what is counted, for example with backup slides>)
- **Languages:** <Korean, English>
- **Presenters and authors:** <names and where they are recorded, or "Not recorded">
- **Source:** commit `<40-character SHA>`, [export run <ID>](https://github.com/cubrid-lab/showcase/actions/runs/ID)
- **Files:** `<export name>.pdf`, `<export name>.pptx` (one image per slide, with
  speaker notes) and `<export name>-html.zip` (unzip it and serve the folder), for
  each language, plus `presentation-manifest.json` and `SHA256SUMS`
- **Checked:** <what was checked, for example "SHA256SUMS matches; each PDF and PPTX has N slides">
- **Not checked:** <for example "opening the PPTX in PowerPoint on a desktop">
- **License:** <terms of the slides>; <parts with other terms>

**Changes since [<previous tag>](https://github.com/cubrid-lab/showcase/releases/tag/PREVIOUS_TAG):** <what a viewer notices>

The [web version](https://cubrid-lab.github.io/showcase/ROUTE/) follows `main` and can be newer than these files.
```

## Check the files

Run this in an empty directory. It needs the GitHub CLI and `pypdf`.
Before publishing, there is no tag or release yet: leave out the first and the last
command, run the rest on the files of the build, and compare the source commit with
the commit that you will tag. Run the whole block once the release exists.

```bash
gh release download <tag> --repo cubrid-lab/showcase
sha256sum --check SHA256SUMS
[ ! -f HTML_SHA256SUMS ] || sha256sum --check HTML_SHA256SUMS
python3 - <<'PY'
import glob, json, re, zipfile
from pypdf import PdfReader
print("source commit:", json.load(open("presentation-manifest.json"))["sourceCommit"])
for name in sorted(glob.glob("*.pdf")):
    print(name, len(PdfReader(name).pages), "pages")
for name in sorted(glob.glob("*.pptx")):
    slides = [n for n in zipfile.ZipFile(name).namelist() if re.fullmatch(r"ppt/slides/slide\d+\.xml", n)]
    print(name, len(slides), "slides")
PY
gh api repos/cubrid-lab/showcase/commits/<tag> --jq .sha
```

The tag and the manifest must name the same commit. Releases up to
`builder-season4-validation-2026-10-28` list some files in `SHA256SUMS` that are only
inside `builder-season4-validation-materials.zip`; unzip it first.

To correct an old description, change its text only. The tag, the files, the
date and the draft state stay as they are.
