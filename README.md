# NeoMutt Configuration

My personal NeoMutt configuration, featuring Vim-style navigation,
a burgundy and beige theme, an IMAP sidebar, automatic authentication
and multimedia attachment support.

## Dependencies

```bash
sudo apt install neomutt ncurses-term vim nsxiv mpv zathura zathura-pdf-poppler w3m chafa urlview
```

| Dependency | Purpose |
|------------|---------|
| NeoMutt | Terminal email client |
| ncurses-term | TrueColor terminal support |
| Vim | Email composition |
| nsxiv | Image viewer |
| MPV | Audio and video player |
| Zathura | Minimalist PDF viewer |
| zathura-pdf-poppler | PDF rendering backend |
| W3M | HTML email rendering |
| Chafa | Image rendering directly in the terminal |
| urlview | url extractor |


## Installation

Copy the configuration files:

```bash
mkdir -p ~/.config/neomutt
cp neomuttrc ~/.config/neomutt/
cp mailcap ~/.config/neomutt/
```

Edit `neomuttrc` to match your email address and mail server.

Create the cache directories:

```bash
mkdir -p ~/.cache/neomutt/{headers,messages}
chmod -R 700 ~/.cache/neomutt
```

Also to open links in the by default browser, do:

```

nvim ~/.urlview

```

And add:

```

COMMAND xdg-open

```

## Authentication

To avoid entering your password every time you open NeoMutt
or send an email, create a separate credentials file:

```bash
touch ~/.config/neomutt/credentials
chmod 600 ~/.config/neomutt/credentials
vim ~/.config/neomutt/credentials
```

Add the following:

```muttrc
set imap_pass = "YOUR_PASSWORD"
set smtp_pass = $imap_pass
```

The credentials file is automatically sourced by `neomuttrc`.

The password is stored in plaintext, but the file is restricted
to its owner through filesystem permissions.

**Never commit the credentials file to a Git repository.**

## TrueColor support

The configuration uses hexadecimal RGB colors (24-bit TrueColor).

Even when the terminal supports TrueColor, NeoMutt may rely on
a terminfo definition limited to 256 colors.

Check the availability of the direct-color terminal definition:

```bash
TERM=xterm-direct tput colors
```

Expected output:

```text
16777216
```

Add the following alias to your `~/.bashrc` or `~/.zshrc`:

```bash
alias neomutt='TERM=xterm-direct neomutt'
```

Reload your shell configuration:

```bash
source ~/.bashrc
```

This enables TrueColor for NeoMutt without modifying the global
terminal configuration.

## Keybindings

| Key | Action |
|-----|--------|
| `j` / `k` | Navigate messages |
| `gg` / `G` | First / last message |
| `Ctrl+d` / `Ctrl+u` | Scroll half a page |
| `Ctrl+j` / `Ctrl+k` | Navigate sidebar |
| `Ctrl+l` | Open selected mailbox |
| `B` | Toggle sidebar |
| `gi` | Inbox |
| `gs` | Sent messages |
| `gd` | Drafts |
| `gt` | Trash |
| `gj` | Junk |
| `m` | Compose a message |
| `r` | Reply |
| `a` | Attach a file in compose mode |
| `v` | View attachments |
| `y` | Send a message |
| `$` | Synchronize mailbox |
| `Ctrl+b` | Display al the links |
| `?` | Display help |

## Multimedia support

The `mailcap` file associates MIME types with external programs:

| Program | Purpose |
|---------|---------|
| Feh | Images |
| MPV | Audio and video |
| Evince | PDF documents |
| W3M | HTML email rendering |
| Chafa | Optional terminal image rendering |

## Usage

```bash
neomutt
```
