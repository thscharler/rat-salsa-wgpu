# 2.0.1

* clippy

# 2.0.0

* sync with rat-salsa.

* break: Remove the `dialog` feature and make the DialogStack
  a base feature of rat-salsa. I leave the `dialog_widgets` feature
  as it is.

* feat: add SalsaContext::dialogs(). The dialog stack is now
  fully integrated, and all that is left is to call it during
  render and event-handling.

# 1.1.0

* fix: update dependencies.

# 1.0.8

* fix: polling panicked when receiving an error from some
  Poll instead of forwarding the error. This broke further polling.

# 1.0.7

* fix: dependencies

# 1.0.6

* feat: make font-resizing a feature.
* refactor: cleanup shutdown with one more app state.
* refactor: cleanup polling extra event sources.

# 1.0.5

* refactor: remove Control::Blink. Can replace this with
  a builtin timer in winit. Make Control exactly the same as
  in rat-salsa.

* feat: add RunConfig::blink(Duration) for the timer.

# 1.0.4

* fix: RedrawRequested event needs a Terminal::clear() for
  correct redraw on linux.
* use WgpuBuilder sync build functions.

# 1.0.3

something strange with crates.io. get the deleted crate version?

# 1.0.0

Initial release, working quite nicely.