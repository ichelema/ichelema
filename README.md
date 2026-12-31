# Michele Boscolo

I build Ruby libraries, terminal applications and developer tools. My work ranges from wrapping C libraries with FFI to making complex Ruby workflows easier to read and test.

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

[Full login example](https://github.com/ichelema/switchyard#usage) · [Documentation](https://ichelema.github.io/switchyard/) · [RubyGems](https://rubygems.org/gems/switchyard)

## Interests

Terminal graphics · Ruby internals · Functional programming · Linux · Neovim · Photography
