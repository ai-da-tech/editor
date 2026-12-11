<p align="center"><img src="images/icon.png" width="128" alt="AI Studio Code icon"></p>

<h1 align="center">AI Studio Code</h1>

<p align="center">A native code editor for macOS: open a folder and get its code, language servers, Git, terminal, runs and debugger.</p>

<p align="center"><a href="https://github.com/ai-da-tech/editor/releases/latest"><b>Download for macOS 26</b></a> · <a href="https://github.com/ai-da-tech/ai-studio">AI Studio, with agents</a></p>

![AI Studio Code: a Swift file with the files panel](images/code.png)

AI Studio Code is the editor of [AI Studio](https://github.com/ai-da-tech/ai-studio) on its own. It is a plain code editor for folders, like VS Code, written in Swift for macOS. It has no projects, agents, chats or cloud accounts, and it sends nothing anywhere.

## What it does

- **Folders, as VS Code opens them.** File → Open Folder… (⌘O), Open Recent, New Window (⇧⌘N), one window for each folder. You can also drop a folder on the Dock icon, open one from Finder, or use `open -a "AI Studio Code" <folder>`.
- **The code editor.** It is built on CodeEdit's source editor with tree-sitter highlighting for many languages. It has a minimap, folding, bracket matching, find and replace, and a Markdown, PlantUML and OpenAPI preview. Font, size, line height and the rest are under Settings → Editor.
- **Language servers.** Completion, diagnostics, hover, rename, formatting and fixes from the language's own server: sourcekit-lsp, gopls, rust-analyzer, pyright, typescript-language-server and others.
- **Code navigation with VS Code's keys.** Go to Definition (F12, ⌘-click), Go to Implementations (⌘F12), Find Usages (⇧F12, every use as a list by file), Go to Symbol in File (⌥⌘O) and in Project (⌘T), Go to Line (⌃G), Go Back and Forward (⌃- and ⌃⇧-).
- **Git.** The log with its graph, branches local and remote, stashes, and the working tree's changes by file and hunk. Commit, amend, push, fetch, update by rebase, interactive rebase, conflict resolution, blame and file history.
- **Runs and the debugger.** Run configurations, including `launch.json`. A DAP debugger for Go, Python, JS/TS, C#, C/C++, Rust, Dart/Flutter, Java, Kotlin and Swift, with breakpoints, variables, watches and the call stack.
- **A terminal.** SwiftTerm, in the window's bottom panel, opened in the folder.
- **Its own state.** Each folder's breakpoints, run configurations and layout are kept in the editor's own `editor.sqlite` and found again by the folder's path.

![Git in AI Studio Code: the log, the changed files and the branches](images/git.png)

## Install

1. Download `AIStudioCode-<version>.dmg` from [Releases](https://github.com/ai-da-tech/editor/releases/latest).
2. Open it and drag **AI Studio Code** to Applications.

It needs macOS 26. The build is signed with a local certificate, not notarized. The first time macOS stops it, choose Open Anyway in System Settings → Privacy & Security. After that it updates itself from this repository's releases.

## Source

The editor is built from the [ai-da-tech/ai-studio](https://github.com/ai-da-tech/ai-studio) sources, as its `AIStudioCode` scheme:

```sh
git clone https://github.com/ai-da-tech/ai-studio
cd ai-studio
STUDIO_SCHEME=AIStudioCode bash scripts/build.sh   # Debug build
bash scripts/make-dmg.sh 0.1.0                     # disk images in dist/0.1.0/
```

This repository holds the releases and this page.

## License

[MIT](LICENSE)
