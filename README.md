> [!NOTE]
> **All of this was created using Astra and is just there in case someone else wants to do exactly the same. Treat this as a proof of concept, this is still slop**

# rex-html

Build clickable HTML interfaces for [Rex](https://www.superlogical.com/rex) terminal panes in Blood. Blood Browser renders transparent PNGs. The Blood runtime handles terminal input, hit testing, resizing and cached image placement through the Kitty graphics protocol.

![Signal Lab animates while focus moves through Field Notes, Palette and Orbit in four Rex panes](examples/showcase-panes.gif)

[Watch the full-resolution recording (20 seconds, 30 fps)](https://raw.githubusercontent.com/Rukenshia/rex-html/main/examples/showcase-panes.mp4)

## Try it

Use Blood 0.0.25, the `blood-browser` executable (tested with 0.1.3), and a Rex terminal with Kitty graphics and SGR mouse support. Run these commands from the checkout.

```sh
blood pkg fetch
blood build -o rex-html
./rex-html demo
```

Run one command per Rex pane to recreate the recording. Press **Q** to exit any demo.

| Demo | Command | Controls |
| --- | --- | --- |
| Signal Lab | `./rex-html scope` | Select a waveform with **1–3**, adjust depth with **↑/↓**, and pause or resume with **Space**. |
| Field Notes | `./rex-html trails` | Browse routes with **←/→** and toggle night mode with **N**. |
| Orbit | `./rex-html orbit` | Click a planet number or press **1–3** to switch planets. |
| Palette | `./rex-html demo` | Click a swatch or use **J/K**. Press **T** to switch palettes. Exiting prints the selected hex color. |

Signal Lab keeps animating when another pane has focus. Its FPS counter measures successful Kitty image placement acknowledgements per second. The display refresh rate may differ.

Preview a trusted, self-contained HTML file or save a PNG without opening a terminal.

```sh
./rex-html examples/hello.html
./rex-html examples/hello.html -o hello.png
```

Set `REX_HTML_BROWSER` to an absolute executable path if Blood Browser is unavailable on the pane's PATH.

## Open a custom block in Rex

Rex hosts the app in its built-in `com.superlogical.terminal.shell` block.
The executable draws directly in that pane. No plugin installation is
required. There is no separate `rex block new rex-html` flavor.

### Split beside your shell

After building, run this from the checkout **in the Rex pane you want to split**.
Rex sets `REX_BLOCK` in that shell. Its full ID identifies both the session
and the anchor block.

```sh
rex run -s "$REX_BLOCK" -b "$REX_BLOCK" --split=right --label "HTML" \
  --cwd "$PWD" --env "REX_HTML_BROWSER=$(command -v blood-browser)" \
  --shell=none -- "$PWD/rex-html" demo
```

The interactive palette opens on the right. Press **q** in the new pane to
close it. Replace `demo` with `"$PWD/examples/hello.html"` to preview a static
file. To launch your own compiled Blood app, replace `"$PWD/rex-html" demo`
with the absolute path to your binary and its arguments.

For a new tab, omit `-b "$REX_BLOCK" --split=right`. From outside Rex, use
`rex ls` and `rex block ls -s SESSION` to find the full session and block IDs
and pass them to `-s` and `-b`. All executable and file paths must exist on
the machine running the Rex server.

### Add a command palette action

For a reusable launcher, run `pwd` in the checkout and `command -v blood-browser`.
Use those paths to replace both placeholders below. Add the snippet to your
existing Rex configuration (usually `~/.config/rex/init.lua` on macOS and Linux).
The Lua snippet configures Rex. The app itself stays in Blood.

```lua
rex.action{
  name = "html_preview",
  title = "Open Rex HTML",
  run = function(ctx)
    local result, err = rex.session.new_split{
      anchor_id = ctx.block_id,
      direction = "horizontal", side = "after", focus = true,
      layout = rex.layout.block{
        flavor = "com.superlogical.terminal.shell",
        label = "HTML",
        options = {
          shell = "none",
          command = { "/absolute/path/to/rex-html", "demo" },
          env = { REX_HTML_BROWSER = "/absolute/path/to/blood-browser" },
        },
      },
    }
    if err then error(err, 0) end
    return result
  end,
}
```

Run `rex config check` and, if it passes, `rex config reload`. Search for
**Open Rex HTML** in the command palette or run this in the anchor pane:

```sh
rex do -s "$REX_BLOCK" -b "$REX_BLOCK" html_preview
```

To make the action open a specific page, replace `"demo"` in the command
array with the absolute path to the HTML file. The action starts the process
directly, so shell expressions such as `~` and `$HOME` are not expanded.
See [Rex custom actions](https://www.superlogical.com/rex/docs/customize/actions)
for key bindings and action arguments.

## Build an app

The CLI lives in `cli/`. To use the library from another Blood project, add the `lib/` package.

```sh
blood pkg add https://github.com/Rukenshia/rex-html.git --branch main --path lib --name rexhtml --caps Env,Process,Stdio --allow-ffi
```

Grant the transitive terminal dependency access with `Grant { via: ["rexhtml", "terminal"], caps: [.Env], allow_ffi: true }` in your manifest if it is not already granted. Run `blood pkg lock` and commit the lockfile.

[palette.blood](cli/palette.blood) is a complete example. A Blood value holds your app state. The render function returns a `Page` with HTML and optional clickable rectangles in CSS pixels. The handler updates state using the action string. Here is a minimal pair of callbacks in the same package.

```blood
namespace rexcli

pub fn counter(n: u64) -> rexhtml.Page {
    rexhtml.Page {
        html: "<body style='margin:0'><button style='width:300px;height:120px;font-size:44px'>Count: $n</button></body>"
        regions: [rexhtml.Region { x: 0, y: 0, w: 300, h: 120, action: "increment" }]
    }
}

pub fn increment(mut n: u64, move event: str) {
    if event == "increment" || event == "enter" { n += 1 }
}
```

In the provider block in [main.blood](cli/main.blood), initialize `let count = 0u64` and call `rexhtml.run(mut count, counter, increment)`. Programs using the package from a separate Blood project can use `rexhtml.run` with the same callbacks and the terminal FFI grant. The caller provides the host services.

- The viewport defaults to 1200 × 720. Set `Page.width` and `Page.height` for another size. Terminal sizing assumes cells roughly twice as tall as wide and caps the display at 120 columns.
- Regions overlap in registration order. The last matching region wins. Mouse coordinates have terminal-cell precision.
- Actions include printable ASCII, `enter`, `left`, `right`, `up`, `down`, `scroll_up`, `scroll_down` and region names. Lowercase `q` and Ctrl-C exit.
- Each new HTML frame runs Blood Browser once. Static pages cache eight frames. For animation, set `Page.interval_ms` to a positive interval and handle `tick` events as in [Signal Lab](cli/scope.blood). Animated pages cache up to 32 frames. The next frame uploads before a synchronized placement swap.
- Static HTML previews have no live DOM or JavaScript. Put event logic in Blood. Use small documents because the markup travels in a command-line argument. Avoid secrets and untrusted input. External resources referenced by a document may load.

## Check the project

```sh
blood check
blood lint
blood test
```
