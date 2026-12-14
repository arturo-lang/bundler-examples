<div align="center">

<h1>Bundler Examples</h1> 

### Standalone Arturo apps made stupid-simple,<br>for every OS<br><br>![License](https://img.shields.io/github/license/arturo-lang/bundler-examples?style=for-the-badge) [![Build Status](https://img.shields.io/github/actions/workflow/status/arturo-lang/bundler-examples/bundle.yml?branch=main&style=for-the-badge)](https://github.com/arturo-lang/bundler-examples/actions)
</div>

---
 
<!--ts-->
   * [What's in here?](#-whats-in-here)
   * [How does it work?](#-how-does-it-work)
      * [A normal app](#a-normal-app)
      * [An app with UI](#an-app-with-ui)
   * [Can I do it locally?](#-can-i-do-it-locally)
   * [How can I release my app?](#-how-can-i-release-my-app)
   * [License](#license)
<!--te-->

---

### 🌵 What's in here?

Two tiny apps - and a workflow that turns them into standalone executables for Linux, macOS & Windows, using [Arturo's bundler](https://github.com/arturo-lang/bundler):

| app | what it does |
|--------|-------------|
| [`hello.art`](hello.art) | a normal, command-line app: `hello` → *Hello, world!* - `hello Arturo` → *Hello, Arturo!* |
| [`hello-ui.art`](hello-ui.art) | an app with a window (via `webview`) |

> [!TIP]
> No package, no special structure, no nothing: a single `.art` script is all you need! 😉

### 🚀 How does it work?

Everything happens in [`.github/workflows/bundle.yml`](.github/workflows/bundle.yml): on every push, each app gets bundled on every OS - and the results are kept as the run's *Artifacts* (look at the bottom of any run's page, under *Actions*).

#### A normal app

```yaml
- uses: arturo-lang/bundler@v2
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    entry: hello.art
    release: 'true'
```

#### An app with UI

Just add `ui: 'true'`... and you get a proper app:

```yaml
- uses: arturo-lang/bundler@v2
  with:
    token: ${{ secrets.GITHUB_TOKEN }}
    entry: hello-ui.art
    ui: 'true'
    name: Hello
    release: 'true'
```

| OS | what you get |
|--------|-------------|
| Windows | a `.exe` - *without* a console window |
| macOS | a `.app` bundle |
| Linux | an `.AppDir` folder, with a `.desktop` file |

> [!NOTE]
> The runner doesn't matter: the bundler figures out the OS & architecture all by itself. Just list the runners you want, and that's it!

### 🔧 Can I do it locally?

Partly! As long as you have Arturo installed (along with Nim & a C compiler), you can get a standalone executable:

```sh
arturo --bundle hello.art
./hello Arturo
# Hello, Arturo!
```

> [!NOTE]
> Locally, you get a plain executable - and nothing more. The rest (the `.app` bundle, the `.exe` without a console window, the `.AppDir` folder) is the bundler action's job.

### 🔥 How can I release my app?

If you want your app's executables attached to a proper GitHub release, every time you push a new `vX.Y.Z` tag, have a look at the bundler's [release workflow](https://github.com/arturo-lang/bundler#-how-can-i-release-an-app).

Sounds easy? It actually *is*! 💥

------

### License

MIT License

Copyright (c) 2026 Yanis Zafirópulos (aka Dr.Kameleon)

Permission is hereby granted, free of charge, to any person obtaining a copy
of this software and associated documentation files (the "Software"), to deal
in the Software without restriction, including without limitation the rights
to use, copy, modify, merge, publish, distribute, sublicense, and/or sell
copies of the Software, and to permit persons to whom the Software is
furnished to do so, subject to the following conditions:

The above copyright notice and this permission notice shall be included in all
copies or substantial portions of the Software.

THE SOFTWARE IS PROVIDED "AS IS", WITHOUT WARRANTY OF ANY KIND, EXPRESS OR
IMPLIED, INCLUDING BUT NOT LIMITED TO THE WARRANTIES OF MERCHANTABILITY,
FITNESS FOR A PARTICULAR PURPOSE AND NONINFRINGEMENT. IN NO EVENT SHALL THE
AUTHORS OR COPYRIGHT HOLDERS BE LIABLE FOR ANY CLAIM, DAMAGES OR OTHER
LIABILITY, WHETHER IN AN ACTION OF CONTRACT, TORT OR OTHERWISE, ARISING FROM,
OUT OF OR IN CONNECTION WITH THE SOFTWARE OR THE USE OR OTHER DEALINGS IN THE
SOFTWARE.
