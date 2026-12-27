# rex-html

Build clickable HTML interfaces for [Rex](https://www.superlogical.com/rex) terminal panes in Blood. Blood Browser renders transparent PNGs. The Blood runtime handles terminal input, hit testing, resizing and cached image placement through the Kitty graphics protocol.

![The interactive color palette, with a turquoise swatch selected](examples/palette.png)

## Try it

Use Blood 0.0.25, the `blood-browser` executable (tested with 0.1.3), and a Rex terminal with Kitty graphics and SGR mouse support. Run these commands from the checkout.

```sh
blood pkg fetch
blood build -o rex-html
./rex-html demo
```

Click a swatch, scroll or press **J/K** or the arrow keys to change the selection. **T** and **Enter** switch palettes. **Q** exits and prints the selected hex color. The demo is designed for a dark terminal.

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

[palette.blood](palette.blood) is a complete example. A Blood value holds your app state. The render function returns a `Page` with HTML and optional clickable rectangles in CSS pixels. The handler updates state using the action string. Here is a minimal pair of callbacks in the same package.

```blood
namespace rexhtml

pub fn counter(n: u64) -> Page {
    Page {
        html: "<body style='margin:0'><button style='width:300px;height:120px;font-size:44px'>Count: $n</button></body>"
        regions: [Region { x: 0, y: 0, w: 300, h: 120, action: "increment" }]
    }
}

pub fn increment(mut n: u64, move event: str) {
    if event == "increment" || event == "enter" { n += 1 }
}
```

In the provider block in [main.blood](main.blood), initialize `let count = 0u64` and call `run(mut count, counter, increment)`. Programs using the package from a separate Blood project can use `rexhtml.run` with the same callbacks and the terminal FFI grant. The caller provides the host services.

- The viewport defaults to 1200 × 720. Set `Page.width` and `Page.height` for another size. Terminal sizing assumes cells roughly twice as tall as wide and caps the display at 120 columns.
- Regions overlap in registration order. The last matching region wins. Mouse coordinates have terminal-cell precision.
- Actions include printable ASCII, `enter`, `left`, `right`, `up`, `down`, `scroll_up`, `scroll_down` and region names. Lowercase `q` and Ctrl-C exit.
- Each new HTML frame runs Blood Browser once. The last eight inserted frames stay cached in the terminal. The next frame uploads before a synchronized placement swap.
- Static HTML previews have no live DOM or JavaScript. Put event logic in Blood. Use small documents because the markup travels in a command-line argument. Avoid secrets and untrusted input. External resources referenced by a document may load.

## Check the project

```sh
blood check
blood lint
blood test
```
