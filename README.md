# VTE3 OSC 52 Patch for Arch Linux

Patch for [VTE](https://gitlab.gnome.org/GNOME/vte) (the terminal widget used by xfce4-terminal, GNOME Terminal, etc.) that:

1. **Increases the OSC 52 payload size limit** from 4 KB to 2 MB (supports up to 1 MB of clipboard content after base64 encoding)
2. **Implements the OSC 52 clipboard handler** that was previously a no-op in VTE

## Why

VTE's default `VTE_SEQ_STRING_MAX_CAPACITY` is `(1 << 12)` = 4096 unicode codepoints. Any OSC sequence (including OSC 52 clipboard set) exceeding this is silently dropped. This makes tools like neovim's OSC 52 clipboard integration unusable for anything beyond ~3 KB of text.

This patch raises the limit to `(1 << 21)` ≈ 2M codepoints and adds the actual OSC 52 handler to set the system clipboard.

## What's Changed

| File | Change |
|------|--------|
| `src/parser-string.hh` | `VTE_SEQ_STRING_MAX_CAPACITY`: `(1 << 12)` → `(1 << 21)` |
| `src/vtegtk.cc` | Updated documentation comment to reflect new limit |
| `src/vteseq.cc` | Added OSC 52 handler (clipboard 'c' and primary 'p' selection support) |

## Build

### Prerequisites

```bash
sudo pacman -S --needed base-devel git meson at-spi2-core fast_float fmt \
  glib2-devel gobject-introspection gperf graphene gtk3 gtk4 vala
```

### Build & Install

```bash
cd ~/git/vte-osc52-patch
makepkg -sf
sudo pacman -U vte3-0.84.0-1-x86_64.pkg.tar.zst vte-common-0.84.0-1-x86_64.pkg.tar.zst
```

Then restart your terminal (xfce4-terminal, etc.).

### Rebuild After VTE Update

When Arch updates `vte3`, you may need to rebase the patch on the new version:

1. Update `pkgver` in `PKGBUILD` to match the new upstream version
2. Update `b2sums` (`updpkgsums`)
3. Verify the patch still applies cleanly; adjust if needed
4. `makepkg -sf && sudo pacman -U ...`

## Testing

Verify OSC 52 works with:

```bash
echo -ne "\033]52;c;$(echo -n 'hello clipboard' | base64)\a"
```

Then paste — you should get `hello clipboard`.

## VTE Version

- **VTE**: 0.84.0
- **simdutf**: 7.7.1
