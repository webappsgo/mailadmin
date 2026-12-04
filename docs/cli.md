# CLI and TUI

`mail-cli` is the companion client for API operations. It supports JSON,
tabular, and plain output for scripted commands, and a keyboard driven TUI when
started without a command in an interactive terminal. The TUI adapts at 80,
60, and 40 columns and asks for a wider terminal below 40 columns.

## Connect and authenticate

Start the TUI with `mail-cli`, or configure a server directly:

```sh
mail-cli --server "$MAILADMIN_URL" status
mail-cli login
```

The login flow checks the bearer token against the server before saving it.
Set `MAILADMIN_URL` to the panel URL before using the command above.
The config file is `~/.config/webappsgo/mail/cli.yml` on Unix and is created
with mode `0600`; the client refuses config or token files that are readable
by group or other users. Tokens can also come from `--token`, `--token-file`,
`MAILADMIN_TOKEN`, or the config file, in that order. `logout` removes the
saved credential.

The TUI works with arrow keys or `j`/`k`, Enter, Escape, and Ctrl+C. Its login
screen masks token input. From the menu, select a command and enter the
arguments shown on screen. Select **Quit** or press Ctrl+C to leave.
When first-run setup has no configured server and the terminal is `TERM=dumb`
or narrower than 40 columns, the client uses inline prompts instead of the
full-screen TUI. It tests the connection before saving the selected profile.
Without TTY input and output, the client exits with a usage error that points
to `server.primary` in `cli.yml`.

## Commands

```text
mail-cli status
mail-cli test
mail-cli list RESOURCE
mail-cli get RESOURCE ID
mail-cli create RESOURCE FILE
mail-cli update RESOURCE ID FILE
mail-cli delete RESOURCE ID
mail-cli logout
```

Create and update read JSON request bodies from the named file. `--output`
accepts `json`, `table`, or `plain`; `table` prints object collections as
columns and `plain` prints object fields as key/value lines. `--color` accepts
`auto` or any truthy/falsey boolean value. Help and completions use the
canonical values `auto`, `on`, and `off`.
Table headers and TUI accents use the shared terminal palette when color is
enabled. `output.color` in `cli.yml` and `MAILADMIN_OUTPUT_COLOR` accept
`auto` or any truthy/falsey boolean value, with the environment value taking
precedence over config. ANSI colors require a TTY; a non-empty `NO_COLOR`
disables color with no override. On a TTY with `TERM=dumb`, only `--color=on`
can enable ANSI color.
Use `--user @NAME` for a user path and `--user +NAME` for an organization
path. The server still enforces authorization and tenant ownership.

`--version` prints exactly four plain-text lines without ANSI color:

```text
mail-cli {project_version} ({short_commit})
Built: {build_date}
Go: {go_version}
OS/Arch: {goos}/{goarch}
```

The `--admin` command surface provides server operations that require
administrative credentials:

```sh
mail-cli --admin --help
mail-cli --admin users list
mail-cli --admin users invites list
mail-cli --admin server status
mail-cli --admin server config
mail-cli --admin server logs
mail-cli --admin backup list
mail-cli --admin request GET server/administration/info
```

The configured `server.admin_path` defaults to `administration` and must match
the server. Override it for one invocation with `--admin-path`. Administrative
requests use the same configured bearer token and server authorization as
other API operations.

## Shell integration

The binary prints completion scripts for Bash, Zsh, Fish, and PowerShell:

```sh
mail-cli --shell completions bash
mail-cli --shell completions zsh
mail-cli --shell completions fish
mail-cli --shell completions powershell
```

Use `mail-cli --shell init SHELL` to print the shell command that loads
completions. `init` also supports sh, dash, and ksh, where it prints a safe
no-op because those shells do not support programmable completion. Requesting
completion output for those shells is an error. Completion suggestions are
contextual and do not expose saved tokens.

The client reads cluster URLs from the server health response and caches them
in `cli.yml`. It refreshes the list at most every 30 minutes and silently tries
the cached nodes when the current primary cannot be reached. A successful
failover is saved as the new primary.

## Display mode

`display.mode` in `cli.yml` accepts `auto`, `tui`, or `gui`. The default static
release includes the TUI. A build without native GUI support reports
`gui_unavailable` when `gui` is forced. `--help` and `--version` always return
immediately, and supplying a command always selects command-line mode.
Screen-reader users should use the CLI commands and their line-oriented output
in reading order. The full-screen TUI redraws the screen and is not the
screen-reader path; there is no separate accessible TUI mode or setting. GUI
mode is never selected automatically.

`--lang` selects a supported locale for the invocation. Otherwise the client
uses `lang` in `cli.yml`, then `LC_ALL`, then `LANG`, and falls back to English
for unsupported values. API requests include the selected locale in
`Accept-Language`. Main, admin, and shell help; first-run setup; login prompts;
core TUI/menu labels; and common setup, color, and display errors are translated
in the six embedded locales. Remaining locally generated errors, status/admin
output, and some result text still need full Part31 coverage.
