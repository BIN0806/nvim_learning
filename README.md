# vim — Billy’s Vim learning course

Local adaptation of [ThePrimeagen/vim-fundamentals](https://github.com/ThePrimeagen/vim-fundamentals)
at `aed0a14`, prepared October 20, 2026. Original author credit and licenses are
retained below. Adaptations map the lessons to your existing NvChad configuration.

## Start here

The launcher needs Python 3, `nvim` on PATH and the full
[Billy Neovim profile](https://github.com/BIN0806/nvim_settings#profiles-installation-and-restore-points)
for the custom keys described here. This repository contains the course and
practice launcher; editor installation is documented in the settings repository.
The [macOS dotfiles](https://github.com/BIN0806/dotfiles#kuns-neovim-tools) also
carry the course keys in their Neovim snapshot. Oil, Snacks and Neogit are
optional additions there. The lessons use NvimTree and Telescope so the same
instructions work in both profiles.

In an existing checkout, run `./learn` from the repository root. For a new checkout:

```sh
git clone https://github.com/BIN0806/nvim_learning.git vim
cd vim
./learn
```

This opens this guide in your regular Neovim. Choose an exercise with `./learn 0`
through `./learn 6`; practice edits live under `.practice/`, separate from the
source lessons. Run `./learn lesson basic-usage` for a reading lesson, `./learn list`
for the lesson names, `./learn nav` for C file navigation, and `./learn plugin`
for a local Lua experiment. No website build or npm installation is required.
`./learn js` opens a writable copy of the JavaScript sample used in the settings
lesson. `./learn reset js` resets that copy with the same backup protection.

If you installed the standalone profile under `~/.config/nvim-billy`, use
`NVIM_APPNAME=nvim-billy ./learn` or `NVIM_APPNAME=nvim-billy ./learn 0` to select
it explicitly. The launcher also works from WezTerm and iTerm2.

Before using `./learn nav` in a new checkout, prepare the separate navigation
fixtures once:

```sh
mkdir -p .practice
git clone https://github.com/ThePrimeagen/vim-nav-playground.git .practice/navigation
git -C .practice/navigation checkout --detach 7d58a0da6801bd81e8807f82c68cdcf631b987c6
```

The configured Mac already has these fixtures. Run the setup only when
`.practice/navigation` is missing. It is an ignored checkout for your edits.

`./learn reset 0` makes a fresh exercise-0 copy and backs up the previous copy
under `.practice/backups/`. Opening an exercise normally keeps your progress.
`--print` prepares the copy and shows the command without launching Neovim.

The launcher keeps your normal editor configuration. Inside this repository it
turns off format-on-save, wrapping, spell display, concealment and folding so
ASCII diagrams and text exercises keep their shape. Reference lessons open
read-only; practice copies remain writable. Your configuration and unrelated
projects are unaffected by those process-local presentation adjustments.

## Reading the instruction comments

The notes are visible Markdown callouts, placed **before the affected
instruction**. They stay visible when reading the file directly in Neovim and
when viewing rendered Markdown. Labels occupy their own line and note prose
is wrapped for reading in an ordinary Neovim window.

For additional guided practice, the companion collection has `teach-topic` and
`scaffold-exercises`, adapted from Matt Pocock. Ask for a focused lesson or new
exercise using this course's existing keys and practice layout. Install those
skills into the checkout where your assistant works. [Skill workflow guide](https://github.com/BIN0806/agent-skills#matt-pocock-workflows).

| Label | What it means |
| --- | --- |
| **CHANGED FOR YOUR SETUP** | The note identifies the original behavior, your replacement and why it changed. |
| **ALREADY BOUND** | You can use the shown shortcut now. Commented definitions are recovery examples. |
| **BINDING NEEDED — ONLY FOR AN OPTIONAL SHORTCUT** | The colon command works already; the proposed shortcut is unassigned until you add the commented mapping. |
| **Built-in / unchanged** | Vim supplies the action directly; it does not need a custom key mapping. |

There are no known missing required course shortcuts in the reviewed full
profile. The optional examples are **Space l r** for reloading a saved Lua
experiment and **Space l h** for the demo’s CourseHello command. Neither optional
mapping is installed automatically. Both are explained immediately before their
instructions in [Remaps part 2](lessons/files-remaps-2.md) and
[First Plugin](lessons/first-plugin.md).

To use a commented binding recipe, find your actual configuration with
`:echo stdpath("config")`, open its `lua/mappings.lua`, and append the selected
recipe there. Remove `-- ` only from the mapping lines, leaving explanatory
comments commented out. Save and restart Neovim, then use `:verbose nmap <Space>lr`
or `:verbose nmap <Space>lh` to inspect the result. In a different profile, check
those keys first and choose an unused sequence if they are already assigned.
Do not paste a mapping into a Markdown lesson. Ordinary commands such as :w,
:edit, :reg and :help do not require custom bindings.

Existing practice copies keep your edits. Notes were merged into the existing
exercise-0 copy with a backup under `.practice/backups/`; no exercise was reset.
If a future copy has older instructions, read its current source with
`./learn lesson exercise-0-hjkl-x`, substituting the lesson name you need.

## A practical learning path

Read a lesson, quit back to your shell, then launch its exercise. The `./learn`
commands run in the shell; colon commands and editing keys run inside Neovim.
You can also keep a reading window beside a separate practice window.

| Exercise | Practice | What you gain |
| --- | --- | --- |
| 0 | h/j/k/l, w/b, x | Move precisely and remove a character. |
| 1 | dd, yy, p/P, v/V, y/d | Delete, copy, paste and select text. |
| 2 | i/a, I/A, o/O, Esc | Start typing at the right place with fewer movements. |
| 3 | /pattern, n/N, :s/old/new/g | Find text and replace it in a chosen range. |
| 4 | qa … q, @a, @@, 3@a | Record an edit, stop recording, replay it or repeat it three times. |
| 5 | :reg, "ayy, "ap | Inspect stored text and choose a named copy register. |
| 6 | f/t/F/T, Space ;, %, di{, counts | Combine operators with more precise movements and text objects. |

For a first macro, use three disposable lines. At the start of the first line,
type `qa0xjq`: `qa` records into register a, `0x` deletes its first character,
`j` moves down, and `q` stops. `2@a` applies the same edit to the next two lines.
Use u to undo, then practice on the supplied macro exercise. Registers holding
macros are also text registers, so avoid yanking into a while it holds that macro.

Save progress with `:w`, then quit with `:q`. Add one learned motion to real work
at a time; repeat an exercise when the movement stops feeling deliberate.

## Keys you will actually use

Press Esc before Normal-mode shortcuts. `<leader>` means Space; key sequences
are typed in order. `<C-k>` means hold Control and press k. Case matters.

| Action | Your keys / command |
| --- | --- |
| Move and edit text | Native h/j/k/l, w/b, dd, yy, p/P, i/a/o/O, u, Ctrl+r. |
| Leave Insert mode | Esc; your existing jk shortcut also works. |
| Open/focus explorer | Space e; Ctrl+n toggles it. |
| Find files / Git-tracked files | Space f f / Space f g. |
| Search project text | Space f w. |
| Next / previous quickfix result | ]q / [q, after populating a list. |
| Open / close quickfix | Space q o / Space q c. |
| Move between windows and tmux panes | Ctrl+h/j/k/l; Ctrl+w then h/j/k/l also works. |
| Find/till character again | Space ; repeats f/F/t/T; comma reverses. |
| Open command mode | Colon; your existing semicolon shortcut stays available. |
| Save / quit | :w / :q; :q! explicitly discards unsaved changes. |
| Inspect plugins / choose a theme | :Lazy / Space t h. |
| Open home dashboard | Space u d. |
| Execute a Lua experiment | :luafile % while an actual Lua file is current. |

The new Space ; and quickfix shortcuts are installed in your normal mappings,
so they also work outside the learning launcher. The built-in motions remain
available. Ctrl+d/u and n/N additionally center your viewport. Visual p preserves
your copied register; normal deletes and explicit registers retain their roles.
The course uses `nvim`, not the separate system `vim` executable.

## What changed from the original course

Each row links to instructions with a **CHANGED FOR YOUR SETUP** comment. These
are setup-specific substitutions; the original course history remains on master.

| Area | Original course | Your version and reason |
| --- | --- | --- |
| [Preparation](lessons/are-you-ready.md) | Clean Vim environment / config-stashing preparation. | Keep the installed NvChad profile so practice matches everyday editing. |
| [Exercise launch](lessons/basic-usage.md) | Vim plus downloads of upstream exercises. | ./learn makes writable local copies containing these annotations. |
| [Configuration](lessons/files-remaps-1.md) | vimrc/init.vim and Vimscript mappings. | Existing lua/mappings.lua, lua/options.lua and related modules. |
| [Theme](lessons/color-my-pencils.md) | :colorscheme and a vimrc preference. | Already-bound Space t h and NvChad/base46’s lua/chadrc.lua. |
| [Explorer](lessons/files-netrw.md) | NetRW, :Vex and Space p v. | Already-bound Space e / Ctrl+n and nvim-tree. |
| [File search](lessons/plugins.md) | Vim-Plug/FZF and a Ctrl+p example. | Existing Lazy/Telescope with Space f f/f g/f w/f b; no duplicate manager. |
| [Quickfix](lessons/quickfix.md) | Shell-dependent :grep; Ctrl+k/j/e quickfix mappings. | :vimgrep fixtures; ]q/[q and Space q o/q c preserve pane navigation and scrolling. |
| [Character-find repeat](lessons/exercise-6-motions.md) | Plain semicolon repeats f/F/t/T. | Space ; repeats; plain semicolon retains command entry. Already bound. |
| [Reloading](lessons/files-remaps-2.md) | Space+Enter sources init.vim. | Save/restart full config. :luafile % runs a saved Lua experiment; Space l r is an optional unbound shortcut. |
| [Visual paste](lessons/exercise-5-registers.md) | Default Visual paste register behavior. | Your Visual p preserves copied text for repeated replacements. Already configured. |
| [Viewport](lessons/exercise-3-search-and-replace.md) | Native scroll/search motions. | Same motions plus centering for Ctrl+d/u and n/N; smartcase/search-highlight preferences remain. |
| [Plugin experiment](lessons/first-plugin.md) | Runtime-path setup and a Vim-Plug development entry. | ./learn plugin plus :luafile % and :CourseHello. Space l h is an optional unbound shortcut. |
| [Macros](lessons/exercise-4-macros.md) | Native recording/replay. | Same keys, with the installed completion guard protecting recorded inserted text. |
| [Practice presentation](lessons/opening-vim.md) | Plain Vim exercise buffers. | Process-local literal display, no automatic formatting, read-only references and writable copies. |

Both lesson trees contain identical annotations. The comments show optional
binding recipes and recovery definitions without silently adding more shortcuts.

Navigation fixtures come from [ThePrimeagen/vim-nav-playground](https://github.com/ThePrimeagen/vim-nav-playground),
commit `7d58a0d`, cloned under `.practice/navigation`. It is an independent ignored
practice checkout. The original configuration-stashing scripts are not used.

A shortcut needs its normal context: quickfix navigation needs entries; Git-file
search needs a Git project; a character search needs that character on the line.
The runtime checks exercise those real contexts instead of only inspecting maps.

## History and verification

The published course is on **main** in
[BIN0806/nvim_learning](https://github.com/BIN0806/nvim_learning).
`codex/billy-keybindings` retains the working branch and the same adaptation
history. These checkpoints let you revisit earlier versions:

| Tag | Contents |
| --- | --- |
| source-vim-fundamentals-aed0a14 | Original ThePrimeagen source snapshot, before Billy’s adaptations. |
| course-2026-10-20-billy | Initial adaptation to Billy’s NvChad keys, launcher and checks. |
| course-2026-10-20-notes | Inline changes/binding-needed comments and optional Lua recipes. |
| course-2026-10-20-published | Annotated course with readable comments, fresh-clone instructions and source credits. |

The original course snapshot `aed0a14` remains in the commit history. On the
configured Mac, ThePrimeagen’s remote is named `upstream` and your destination
is `origin`; a fresh clone starts with only `origin`. `.practice/` and its backups
stay local. The upstream course licenses and original author history are retained.

### Publication log — October 20, 2026

- Publish the full adapted history, working branch and course checkpoint tags.
- Make startup instructions portable and pin the optional navigation fixture revision.
- Add source and author credits at the bottom, including the retained site starter
  and plugin-writing reference. Personal practice files and generated results remain ignored.
- Validate the mirrored lessons, links, launcher, progress/reset behavior, clean
  whitespace and the published repository contents. Editor settings are maintained
  separately in nvim_settings; no editor mappings changed for this publication.

From this folder, run `python3 .learning/check.py` for lesson/launcher checks.
After `./learn plugin --print`, run
`nvim --headless -i NONE -n -c 'luafile .learning/check.lua'` for the 13 integration
checks against the installed full Neovim profile. The settings repository’s
README records the global mapping changes and settings restore tag separately.

## Lesson index

- [Introduction](lessons/intro.md)
- [The Terminology](lessons/terminology.md)
- [Are You Ready?](lessons/are-you-ready.md)
- [Opening Vim](lessons/opening-vim.md)
- [Using Vim](lessons/basic-usage.md)
- [Vim My Way](lessons/vim-my-way.md)
- [Color My Pencils](lessons/color-my-pencils.md)
- [Files and Navigations](lessons/files-intro.md)
- [Files and Navigations - nvim-tree](lessons/files-netrw.md)
- [Files and Navigations - Remaps part 1](lessons/files-remaps-1.md)
- [Files and Navigations - Remaps part 2](lessons/files-remaps-2.md)
- [Files and Navigations - Edit](lessons/files-e.md)
- [Files and Navigations - Marks](lessons/files-marks.md)
- [Files and Navigations - Recap](lessons/files-recap.md)
- [Pit Stop](lessons/mid-level-recap.md)
- [Plugins](lessons/plugins.md)
- [Quickfix Intro](lessons/quickfix.md)
- [Search And Replace](lessons/advanced-text-manipulation-1.md)
- [Macros](lessons/advanced-text-manipulation-2.md)
- [Registers](lessons/advanced-text-manipulation-3.md)
- [Pit Stop](lessons/adv-pitstop.md)
- [Advanced Motions](lessons/advanced-movements-1.md)
- [First Plugin](lessons/first-plugin.md)
- [hjkl-x](lessons/exercise-0-hjkl-x.md)
- [dyp](lessons/exercise-1-dyp.md)
- [insert](lessons/exercise-2-insert.md)
- [some javascript](lessons/some-javascript.md)
- [Search and Replace](lessons/exercise-3-search-and-replace.md)
- [Macros](lessons/exercise-4-macros.md)
- [Registers](lessons/exercise-5-registers.md)
- [Advanced Motions](lessons/exercise-6-motions.md)

## Original course attribution

<h1 align="center"><a href="https://frontendmasters.com/courses/vim-fundamentals/">VIM Fundamentals Course by ThePrimeagen</a></h1> <br>

<p align="center">
 As taught by ThePrimeagen for Frontend Masters
</p>

The original [Using Vim – Basics lesson](https://theprimeagen.github.io/vim-fundamentals/basic-usage/)
corresponds to [our annotated `basic-usage` lesson](lessons/basic-usage.md).

<p align="center">
  📝 <a href="https://theprimeagen.github.io/vim-fundamentals/">Course Website: VIM Fundamentals</a>
</p>

Fly through code faster than you thought possible using VIM! You’ll learn the basics of editing and even know how to exit VIM. Go deeper with navigation, macros, registers, find, and replaces. Then edit your vimrc plugins along with quickfix lists. Lastly, see ThePrimeagen demonstrate his ideal VIM workflow.

## License

The **code** in this repo is licensed under the Apache 2.0 license.

The **content** in this repo is licensed under the CC-BY-NC-4.0 license.

## Sources and credits

- **[ThePrimeagen](https://github.com/ThePrimeagen)** — original
  [Vim fundamentals course repository](https://github.com/ThePrimeagen/vim-fundamentals)
  and [navigation playground](https://github.com/ThePrimeagen/vim-nav-playground).
- **[Frontend Masters](https://frontendmasters.com/courses/vim-fundamentals/)** —
  publisher of the original course taught by ThePrimeagen.
- **[Brian Holt / btholt](https://github.com/btholt/gatsby-course-starter)** —
  Gatsby course-site starter retained in the upstream project.
- **[Łukasz Jan Niemier / hauleth](https://github.com/hauleth)** —
  [Writing a Vim Plugin](https://vimways.org/2019/writing-vim-plugin/), the
  reference linked by the original first-plugin lesson.
- **[NvChad](https://github.com/NvChad/NvChad)** — editor foundation used by
  Billy’s profile and the adapted shortcut instructions.
- **[BIN0806](https://github.com/BIN0806)** — profile integration, annotated
  lessons and local practice workflow. The
  [Neovim settings guide and its source credits](https://github.com/BIN0806/nvim_settings#sources-and-credits)
  document the wider editor setup and its contributors.

This is an adaptation of the credited course. The original author attribution
and [content license](LICENSE) are retained; changes for Billy’s settings are
identified before affected instructions and in the comparison above.
