# Profile notes

Working notes for the GitHub profile (`github.com/ella-jacobs`). Not published: only
`README.md` goes into the special `ella-jacobs/ella-jacobs` repository, which GitHub shows at
the top of the profile once that repo is public.

## Pins: which six, in what order

GitHub shows pins two per row, left to right. Same order as the portfolio site, most
involved first:

| Pin | Repo | Why it is here |
|---|---|---|
| 1 | `tasklot` | Hardware, firmware, a speech pipeline and CAD in one system; the strongest single project. |
| 2 | `agent-os` | Developer tooling with an installer, a forgiving parser and more than 100 tests. |
| 3 | `four-way-stop` | Formal verification (TLA+/TLC), with test models that prove the checks can fail. |
| 4 | `pixel-vanity` | On-device computer vision in the browser, with careful failure handling. |
| 5 | `dorm-blueprint` | Clean model/view split and versioned saves; a good live demo once deployed. |
| 6 | `resume-builder` | A tidy Python package and CLI. |

`portfolio-site` is linked from the profile README rather than pinned, so all six pins are
projects. If one of the six is not public yet on publish day, pin `portfolio-site` in its place
until it is.

## Descriptions and topics

One line each, ready for `gh repo edit` (descriptions are under GitHub's 350-character limit;
topics are lowercase and hyphenated).

| Repo | Description | Topics |
|---|---|---|
| `tasklot` | A physical to-do list: a toy parking lot where each car is a voice-recorded task. Arduino Mega, six RFID readers, local whisper.cpp, a 20x4 LCD, OpenSCAD. | `arduino`, `rfid`, `embedded`, `speech-to-text`, `whisper-cpp`, `tangible-interfaces`, `openscad`, `python` |
| `agent-os` | A folder convention, slash commands and stdlib Python tools for running many projects with Claude Code. Markdown to-do lists become static HTML dashboards. | `claude-code`, `developer-tools`, `productivity`, `markdown`, `static-site-generator`, `python`, `cli` |
| `four-way-stop` | TLA+ model of a four-way stop, checked with TLC: yield-to-the-right deadlocks, and a first-come ticket tie-break fixes it. | `tla-plus`, `tlc`, `formal-verification`, `model-checking`, `concurrency`, `deadlock` |
| `pixel-vanity` | A live, pixelated webcam makeup mirror that zooms to and follows your features, with on-device MediaPipe face landmarks. No build step. | `mediapipe`, `computer-vision`, `face-landmarks`, `webcam`, `canvas`, `javascript`, `pixel-art` |
| `dorm-blueprint` | A to-scale dorm room planner in the browser: enter the room size, drag in furniture, see what fits. Vanilla JavaScript and SVG. | `room-planner`, `floor-plan`, `svg`, `javascript`, `vanilla-js`, `localstorage` |
| `resume-builder` | Write your resume in Markdown and build a matching one-page .docx and .pdf with one command (python-docx and headless Chrome). | `resume`, `markdown`, `python-docx`, `pdf`, `cli`, `python` |
| `portfolio-site` | Ella Jacobs's portfolio: one static page rendered from projects.json. Plain HTML, CSS and JavaScript. | `portfolio`, `static-site`, `vanilla-js` |

Example, once a repo is public:

```sh
gh repo edit ella-jacobs/tasklot \
  --description "A physical to-do list: a toy parking lot where each car is a voice-recorded task. Arduino Mega, six RFID readers, local whisper.cpp, a 20x4 LCD, OpenSCAD." \
  --add-topic arduino,rfid,embedded,speech-to-text,whisper-cpp,tangible-interfaces,openscad,python
```

Add `--homepage <url>` for any repo that gets a live demo.

## Publish-day checklist

Nothing below happens without Ella's go, repo by repo.

**Before anything goes public**

- [ ] Co-builder answers are in (drafts in `portfolio/drafts/`): TaskLot (both teammates) and
      four-way-stop (partner). No answer means that repo stays private.
- [ ] Each repo passes `scripts/scrub-check.sh repos/<name>` with 0 FAIL and every WARN judged.
- [ ] `grep -rn "TODO(Ella)" repos/<name>` shows only what Ella chose to leave.
- [ ] Each repo's tests pass from a fresh clone (`git clone repos/<name> /tmp/x && cd /tmp/x`,
      then the test command in its README).
- [ ] Decided: keep or strip the `Co-Authored-By: Claude` commit trailer (portfolio `todo.md`).
- [ ] GitHub settings → Emails: "Keep my email addresses private" and "Block command line
      pushes that expose my email" are on.
- [ ] The second GitHub account noted in portfolio `todo.md` is dealt with.
- [ ] No repo name clashes with one of the 14 existing private repos
      (`gh repo view ella-jacobs/<name>` should say it does not exist).

**Publishing each repo**

- [ ] `gh repo create ella-jacobs/<name> --public --source repos/<name> --push`
- [ ] Set its description and topics (table above).
- [ ] On github.com: the README screenshot renders, relative links work, and the license shows
      as MIT.

**Profile**

- [ ] Write the bio lines in `README.md` here (stubs marked `[Ella: ...]`).
- [ ] Create the profile repo with only this README in it (not `NOTES.md`): copy `README.md`
      into a fresh folder, `git init`, commit, then
      `gh repo create ella-jacobs/ella-jacobs --public --source . --push`. It must be public
      and named exactly like the account to show on the profile.
- [ ] Pin the six repos in the order above (profile → Customize your pins).
- [ ] Profile settings: name, a short bio in Ella's words, and the site link once it exists.

**Portfolio site** (after the project repos are public, so its links work)

- [ ] Deploy as described in `portfolio-site/README.md` ("Deploying later").
- [ ] Put the site link in this README and in the profile settings.

**Last check**

- [ ] Open the profile and each pinned repo in a private browser window (signed out) and at
      phone width.
- [ ] Update `portfolio/inventory.md` stages to `public`; `hub.html` mirrors it.

## TODO(Ella) in this folder

- [ ] `README.md`: one or two sentences of bio (stub at the top).
- [ ] `README.md`: portfolio link after deploy.
- [ ] `README.md`: contact link, or delete that line.
