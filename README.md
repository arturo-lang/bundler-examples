# Bundler examples

Two stupid-simple apps, bundled into standalone executables
- for Linux, macOS & Windows - with [Arturo's bundler](https://github.com/arturo-lang/bundler).

| | |
|---|---|
| [`hello.art`](hello.art) | a normal, command-line app |
| [`hello-ui.art`](hello-ui.art) | an app with a window (`webview`) |

The whole setup is [`.github/workflows/bundle.yml`](.github/workflows/bundle.yml):
on every push, each app is bundled on every OS, and the results are kept
as the run's *Artifacts* (look at the bottom of any run's page, under *Actions*).

## Locally

```sh
arturo --bundle hello.art
./hello Arturo
# Hello, Arturo!
```

## The app with a window

Just add `ui: 'true'`, and you'll get a proper app:

- **Windows**: a `.exe` *without* a console window
- **macOS**: a `.app` bundle
- **Linux**: an `.AppDir` folder, with a `.desktop` file

## Releases

To get your app's executables attached to a GitHub release, every time you push a `v*.*.*` tag,
see the bundler's [release workflow](https://github.com/arturo-lang/bundler#-how-can-i-release-an-app).
