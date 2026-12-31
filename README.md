# Michele Boscolo

I build Ruby libraries, terminal applications and developer tools. My work ranges from wrapping C libraries with FFI to making complex Ruby workflows easier to read and test.

**Currently building [Ratacharm](https://github.com/ichelema/ratacharm)** — a Ruby gem for building terminal apps with Rails-style MVC. Charming handles routes, controllers and background tasks. RatatuiRuby draws the widgets. [Try the quick start](https://github.com/ichelema/ratacharm#quick-start).

## [NotcursesRuby](https://github.com/ichelema/notcursesruby)

Build terminal applications in Ruby with live charts, images, video and mouse input. I wrapped the Notcurses C API and built an event-driven UI framework on top.

[![Linux system monitor built with NotcursesRuby showing CPU, memory, network activity and a sortable process list](https://raw.githubusercontent.com/ichelema/notcursesruby/master/examples/monitor/monitor.gif)](https://github.com/ichelema/notcursesruby/tree/master/examples/monitor)

[Monitor source](https://github.com/ichelema/notcursesruby/tree/master/examples/monitor) · [More examples](https://github.com/ichelema/notcursesruby/tree/master/examples) · [Documentation](https://ichelema.github.io/notcursesruby/) · [RubyGems](https://rubygems.org/gems/notcursesruby)

## [Switchyard](https://github.com/ichelema/switchyard)

Split a Ruby workflow into small, independently testable actions. Each action declares what it needs and what it produces. In this example, if authentication fails, the workflow stops before `Greet` runs.

```ruby
class Login
  extend Switchyard::Organizer

  def self.call(request)
    with(request: request).reduce(Authenticate, Greet)
  end
end
```

[Website](https://switchyard.it/) · [Full login example](https://github.com/ichelema/switchyard#usage) · [API reference](https://ichelema.github.io/switchyard/) · [RubyGems](https://rubygems.org/gems/switchyard)

## [Remit Mappa](https://github.com/ichelema/Remit_Mappa)

Explore planned outages at Italian power plants and on 380 kV and 220 kV transmission lines. I built this web app with Ruby, Roda and Mithril.js to show the same REMIT data across an interactive Mapbox map, charts and tables. Filtering one view updates the others.

[![Watch the Remit Mappa demo on YouTube](https://img.youtube.com/vi/n7fjYR1NtIg/hqdefault.jpg)](https://www.youtube.com/watch?v=n7fjYR1NtIg)

[Watch the demo](https://www.youtube.com/watch?v=n7fjYR1NtIg) · [Source code](https://github.com/ichelema/Remit_Mappa)

## [Worktree Sync (wt)](https://github.com/ichelema/wt)

Keep AI coding agents’ context files in sync across Git worktrees. When you update an untracked `CLAUDE.md`, `handoff.md` or `memory/` directory in one worktree, `wt` uses Unison to sync changes in both directions. Each worktree keeps its own copy.

[Documentation](https://ichelema.github.io/wt/) · [RubyGems](https://rubygems.org/gems/wt-sync)

## Open source contributions

[**Termway**](https://github.com/totatake/termway) runs Wayland and X11 applications inside a terminal. I contribute to its Rust renderer and input handling. My changes include [redrawing only the tiles that changed](https://github.com/totatake/termway/pull/8), [using SIMD for alpha conversion](https://github.com/totatake/termway/pull/7) and [adding transparency support for Kitty](https://github.com/totatake/termway/pull/2).

[My Termway pull requests](https://github.com/totatake/termway/pulls?q=is%3Apr+author%3Aichelema)

## Interests

Terminal graphics · Ruby internals · Functional programming · Linux · Neovim · Photography
