# Vi Editor Cheat Sheet — 4-Column Layout

<table width="100%">
<tr width="100%" >

<td width="25%" valign="top">

## Modes

| Command | Description |
|-------|-------------|
| `Esc` | Normal mode |
| `i` | Insert before |
| `a` | Insert after |
| `I` | Insert line start |
| `A` | Insert line end |
| `o` | New line below |
| `O` | New line above |
| `v` | Visual char |
| `V` | Visual line |
| `Ctrl+v` | Visual block |
| `:` | Command mode |

---

## Exit / Save

| Command | Description |
|-------|-------------|
| `:q` | Quit |
| `:q!` | Quit no save |
| `:w` | Save |
| `:wq` | Save & quit |
| `ZZ` | Save & quit |

</td>

<td width="25%" valign="top">

## Navigation

| Command | Description |
|-------|-------------|
| `h j k l` | Move cursor |
| `w` | Next word |
| `b` | Prev word |
| `0` | Line start |
| `^` | First non-blank |
| `$` | Line end |
| `gg` | First line |
| `G` | Last line |
| `:n` | Go to line |

---

## Scrolling

| Command | Description |
|-------|-------------|
| `Ctrl+f` | Page down |
| `Ctrl+b` | Page up |
| `Ctrl+d` | Half down |
| `Ctrl+u` | Half up |

</td>

<td width="25%" valign="top">

## Editing

| Command | Description |
|-------|-------------|
| `x` | Delete char |
| `dd` | Delete line |
| `dw` | Delete word |
| `D` | Delete to EOL |
| `yy` | Yank line |
| `yw` | Yank word |
| `p` | Paste after |
| `P` | Paste before |
| `u` | Undo |
| `Ctrl+r` | Redo |
| `.` | Repeat |

---

## Visual Mode

| Command | Description |
|-------|-------------|
| `y` | Yank |
| `d` | Delete |
| `>` | Indent |
| `<` | Unindent |

</td>

<td width="25%" valign="top">

## Search

| Command | Description |
|-------|-------------|
| `/text` | Search fwd |
| `?text` | Search back |
| `n` | Next match |
| `N` | Prev match |

---

## Replace

| Command | Description |
|-------|-------------|
| `:%s/a/b/g` | Replace all |
| `:%s/a/b/gc` | Replace ask |

---

## Files / Buffers

| Command | Description |
|-------|-------------|
| `:e file` | Open file |
| `:w file` | Save as |
| `:r file` | Insert file |
| `:ls` | List buffers |
| `:b n` | Switch buffer |

---

## Misc / Help

| Command | Description |
|-------|-------------|
| `J` | Join lines |
| `>>` | Indent |
| `<<` | Unindent |
| `~` | Toggle case |
| `:set nu` | Line nums on |
| `:set nonu` | Line nums off |
| `:help` | Help |
| `:help cmd` | Help cmd |

</td>

</tr>
</table>
