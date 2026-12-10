# nintendo-game-boy-mbc

The Game Boy's cartridge memory bank controllers: ROM-only cartridges, MBC1,
MBC2, MBC3 and MBC5. It is a Rust crate you can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-nintendo-game-boy-mbc`](https://github.com/emu198x/nintendo-game-boy-mbc/tree/main/crates/emu198x-nintendo-game-boy-mbc) | [crates.io](https://crates.io/crates/emu198x-nintendo-game-boy-mbc) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Game Boy and Game Boy Color machines use it.

## What it models

A `Cartridge` owns the whole ROM image and the external RAM buffer. It sends
reads and writes to the mapper the cartridge type selects. Bank-switch
commands arrive as writes to `$0000` to `$7FFF`. External RAM sits in the
window at `$A000` to `$BFFF`, behind each mapper's RAM-enable state.

- **ROM only:** no mapper, with optional RAM wired directly, and a battery
  flag for `.sav` persistence.
- **MBC1:** a 5-bit ROM bank plus 2 secondary bits, a banking mode, and the
  MBC1M multicart wiring that shifts the secondary bits.
- **MBC2:** the built-in 512 by 4-bit RAM, and the split of writes by
  address bit 8.
- **MBC3:** a 7-bit ROM bank, RAM banks, and the optional real-time clock
  with latching, halt, and the day-carry bit. The clock advances against the
  host's wall-clock time, and the crate can write its state to a `.sav` footer.
- **MBC5:** a 9-bit ROM bank, where bank 0 can be selected, and a 4-bit RAM
  bank.

The crate knows nothing about the rest of the machine. The caller supplies
the ROM, the cartridge type byte's decoded value and the RAM size.

It models each mapper once. The source does not distinguish revisions of the
mapper chips, and I have not checked whether any revision behaves
differently.

## Using it

```rust
use emu198x_nintendo_game_boy_mbc::{Cartridge, CartType};

let rom = vec![0xFF; 0x8000];
let cart_type = CartType::Mbc1 { ram: true, battery: false };
let mut cart = Cartridge::new(rom, cart_type, 0x2000);

cart.write_rom(0x0000, 0x0A); // enable external RAM
cart.write_ram(0xA000, 0x42);
let byte = cart.read_ram(0xA000);
```

The [API documentation](https://docs.rs/emu198x-nintendo-game-boy-mbc) is on
docs.rs.

## How it is checked

The tests are in
[`src/tests.rs`](https://github.com/emu198x/nintendo-game-boy-mbc/blob/main/crates/emu198x-nintendo-game-boy-mbc/src/tests.rs).
They cover bank selection and wrap-around, RAM enable and banking for each
mapper, MBC1 multicarts, the MBC3 clock and its save footer, and writes to
RAM that is not fitted.

| Area | Checked against |
|---|---|
| Everything above | The tests name no source. |

No test compares the crate with a real cartridge or with a reference
emulator.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Anintendo-game-boy-mbc),
where this chip's issues carry the `chip:nintendo-game-boy-mbc` label. This
list was last checked against it on 10 December 2026.

No accuracy bugs are open against this chip.

## Uncertainties

Nothing is recorded as uncertain.

## Not modelled

- **MBC5 rumble.** The rumble flag is read from the cartridge type, but the
  rumble bit written to the RAM-bank register is dropped. There is no
  output for a host to act on.
  ([emu198x#329](https://github.com/emu198x/emu198x/issues/329))
- **The long-tail mappers.** MMM01, MBC6, MBC7 with its sensor, Pocket
  Camera, TAMA5, HuC1 and HuC3 are not implemented. Those cartridges do not
  load.
  ([emu198x#328](https://github.com/emu198x/emu198x/issues/328))
- **Out-of-range MBC3 clock values.** The clock keeps its fields in range.
  What the chip does when software loads a value that is out of range, such
  as the seconds 60 to 63 that RTC3test exercises, is not modelled. The
  source says real games keep the fields in range.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the cartridge and its mapper, include the
program or register sequence, and say what real hardware does and how you
know: a manual page, a recording, or a test from a suite such as RTC3test.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/nintendo-game-boy-mbc/blob/main/crates/emu198x-nintendo-game-boy-mbc/CHANGELOG.md).
Releases go through release-plz: merging its release pull request tags the
crate and publishes it.

Licensed GPL-2.0-or-later.
