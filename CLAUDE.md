# CLAUDE.md

## Progetto

CWQRS Ultra Nucleo: scheda sostitutiva per STM32 Nucleo-32 (G431KB) con
co-processore ESP32-S3 (WiFi/BLE), su footprint Arduino Nano.

Toolchain: `pcb` di Diode Inc. (linguaggio Zener, file `.zen`) — NON più atopile.
Migrato da atopile perché atopile non rilegge i PCB salvati da KiCad 10.
Il vecchio progetto atopile (`main.ato`, `parts/`, `ato.yaml`, `layouts/`) è stato
rimosso — recuperabile da git history.

Workspace Zener = root del repo: board top-level `main.zen`, manifest `pcb.toml`,
componenti riusabili in `components/`, layout in `layout/`.
Progetto gemello di riferimento per convenzioni: `../esp32c6/esp32c6`.

## Toolchain pcb/Zener

- **`pcb-version = "0.4"`**. La 0.4 ship-pa la stdlib come bundle `lib/std/`
  accanto al binario della toolchain. Se `pcb build` fallisce con "could not
  find stdlib source ... lib/std/pcb.toml", la toolchain in cache è stata
  scaricata senza `lib/std`: reinstalla lo shim
  (`curl -fsSL https://raw.githubusercontent.com/diodeinc/pcb/main/install.sh | bash`)
  e cancella la toolchain stale (`rm -rf ~/.local/share/pcb/toolchains/0.4.1`)
  per forzarne il re-download completo.
- Workflow: `pcb build` (valida) → `pcb layout main.zen` (genera `layout/`) → `pcb open`
- Dopo modifiche agli import `Module()`/`load()`: `pcb sync` poi `pcb build`
- Skill di progetto in `.claude/skills/`: usa `zener-language` prima di toccare i
  `.zen`, `registry-search` per cercare parti, `librarian` per creare componenti,
  `datasheet-reader` per i PDF
- Docs aggiornate: context7 (`/diodeinc/pcb`, `/diodeinc/stdlib`)

## Convenzioni

- Resistenze, condensatori e LED: generici `@stdlib` 0603+ senza MPN. I warning
  di build "No house cap/LED found" sono attesi e vanno ignorati.
- Componenti custom (IC, connettori): `components/<Nome>/` con `.zen` + `.kicad_sym`
  + `.kicad_mod`; pin mappati per NOME pin del symbol (una chiave copre tutti i pad
  con quel nome, es. `VDD`/`GND` duplicati).
- Board a 4 layer: `Board(layers=4)`.

## TODO (ripresi dalla versione atopile)

- Collegamenti UART/SPI tra STM32 e ESP32
- Mappatura completa pin verso il connettore Nucleo
- Placement e routing del layout (rigenerato pulito)
