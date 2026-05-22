# fzopen

Ein schlanker, floating fuzzy file opener für **Hyprland + Kitty + fzf**.

Öffnet ein schwebendes Kitty-Fenster, zeigt `fzf` mit Datei-Vorschau und öffnet die Auswahl mit `xdg-open`. Nach dem Öffnen schließt sich das Fenster sofort automatisch – die gestartete App läuft weiter.

## Demo

> `Super + A` → Datei suchen → `Enter` → App öffnet, Fenster schließt sich.

## Features

- 🪟 **Floating Window** — Hyprland window rules für zentriertes, schwebendes Kitty-Fenster
- 🔍 **Fuzzy Search** — `fzf` mit `fd` (respektiert `.gitignore`) oder `find`
- 👁️ **Vorschau** — Syntax-highlighting via `bat` oder `head` als Fallback
- 🚀 **Sofort schließen** — Fenster verschwindet direkt nach der Auswahl
- 🔗 **Entkoppelt** — Gestartete Apps überleben das Schließen des Terminals
- 📁 **Beliebiges Verzeichnis** — Starte mit `fzopen ~/Pfad` oder per Keybind

## Voraussetzungen

```bash
# Pflicht
sudo pacman -S kitty fzf xdg-utils

# Empfohlen
sudo pacman -S fd bat
```

## Installation

```bash
# Kopieren & ausführbar machen
cp fzopen ~/.local/bin/
chmod +x ~/.local/bin/fzopen

# Oder direkt aus diesem Ordner
export PATH="$PWD:$PATH"
```

## Hyprland-Konfiguration

Füge in `~/.config/hypr/hyprland.conf` (oder deine gesplittete Config) hinzu:

```conf
# Window Rules
windowrule = float on, match:class ^(fzopen)$
windowrule = size 80% 70%, match:class ^(fzopen)$
windowrule = center on, match:class ^(fzopen)$

# Optional: schicker
windowrule = noborder, match:class ^(fzopen)$
windowrule = opacity 0.95, match:class ^(fzopen)$

# Keybind
bind = $mainMod, A, exec, kitty --class fzopen -e fzopen --internal-term
```

**Config neu laden:**

```bash
hyprctl reload
```

## Verwendung

| Aktion | Taste |
|--------|-------|
| Datei öffnen | `Enter` |
| Vorschau ein-/ausschalten | `Ctrl + T` |
| Vorschau-Größe wechseln | `Ctrl + /` |
| Beenden | `Esc` / `Ctrl + C` |

### Direkt im Terminal

```bash
fzopen              # Aktuelles Verzeichnis
fzopen ~/Downloads  # Bestimmtes Verzeichnis
```

## Tipps

- `fd` wird automatisch gegenüber `find` bevorzugt — es ist schneller und respektiert `.gitignore`.
- `bat` sorgt für eine farbige Syntax-Vorschau.
- Das Tool erkennt selbstständig, ob es in einem Terminal läuft. Wenn nicht, startet es sich in Kitty.

## Lizenz

MIT
