# atari-sio

The Atari 8-bit SIO serial bus and the disk drives on it, as a Rust crate you
can use on its own.

| Crate | Registry |
|---|---|
| [`emu198x-atari-sio`](https://github.com/emu198x/atari-sio/tree/main/crates/emu198x-atari-sio) | [crates.io](https://crates.io/crates/emu198x-atari-sio) |

Part of [Emu198x](https://emu198x.github.io/), a family of cycle-accurate
retro-computing emulators. The Atari 800XL uses it.

## What it models

This crate is a bus and a peripheral, not a chip. SIO is two serial lines,
DATA OUT from the computer and DATA IN back, plus a command line the computer
drops to announce a command frame. Every device hears every byte, and the
device ID in the frame picks the one that answers.

- **The bus:** up to four drives, the command line, and checksummed frames
  with the carry folded back in.
- **The command protocol:** a five-byte command frame, the acknowledge, the
  data frame, and the complete or error report, following the order in the
  *Altirra Hardware Reference Manual*, section 9.1.
- **The disk drive:** the Status, Read, Put and Write commands on numbered
  sectors, with a write-protect tab. A drive can be attached empty, in which
  case it answers and reports no disk.
- **The disk:** 128 or 256-byte sectors, the first three always 128 bytes. A
  disk knows nothing of the file it came from; whoever inserts it reads the
  image.

The bus works in whole bytes. The bit timing belongs to POKEY. The machine
calls `send()` for what the computer put on DATA OUT and `poll_response()` for
what a device has ready for DATA IN.

The drives follow what the source calls a stock 810. It does not model other
drive models.

## Using it

```rust
use emu198x_atari_sio::{checksum, Disk, SioBus};

let mut bus = SioBus::new();
bus.attach_drive(1);
let disk = Disk::new(128, vec![0u8; 128 * 720], false).expect("a valid disk");
bus.insert_disk(1, disk);

// Ask drive 1 for its status: device $31, command 'S'.
let frame = [0x31, b'S', 0, 0];
bus.set_command_line(true);
for byte in frame {
    bus.send(byte);
}
bus.send(checksum(&frame));
bus.set_command_line(false);

let mut reply = Vec::new();
for _ in 0..10_000 {
    bus.tick();
    if let Some(byte) = bus.poll_response() {
        reply.push(byte);
    }
}
println!("{reply:02X?}");
```

The [API documentation](https://docs.rs/emu198x-atari-sio) is on docs.rs.

## How it is checked

The tests are unit tests inside
[`lib.rs`](https://github.com/emu198x/atari-sio/blob/main/crates/emu198x-atari-sio/src/lib.rs)
and
[`disk.rs`](https://github.com/emu198x/atari-sio/blob/main/crates/emu198x-atari-sio/src/disk.rs).
They drive whole commands through the bus.

| Area | Checked against |
|---|---|
| Order of acknowledge, data frame and result | *Altirra Hardware Reference Manual*, section 9.1, as the module documentation states it; the tests name no source of their own |
| Everything else (checksums, status, sector reads and writes, disk limits) | No source is named |

No test here compares the crate with a recording from a real Atari or a real
drive.

## Known accuracy bugs

Every Emu198x chip shares one issue tracker, in the
[emulator's repository](https://github.com/emu198x/emu198x/issues?q=is%3Aissue%20is%3Aopen%20label%3Achip%3Aatari-sio),
where this crate's issues carry the `chip:atari-sio` label. This list was
last checked against it on 10 December 2026.

No accuracy bugs are open against this crate.

## Uncertainties

- **Timing.** The drive answers after fixed delays: 1,000 cycles to
  acknowledge, 1,000 for the gap before the result and 2,000 for a read. The
  source says a real 810 is quicker than the protocol's 16 ms limit, that a
  real drive can spend up to a disk revolution on a read, and that nothing
  depends on it. The delays are not taken from a measured drive.
- **A corrupt command frame gets no answer.** The drive stays silent and
  reports it afterwards through Status. The source gives its reason (answering
  could talk over another drive) but cites no source for the real drive's
  behaviour.

No other uncertainty is recorded.

## Not modelled

- **Format and the extended command sets.** The source says they are not
  modelled. The drive refuses them with a NAK so the OS does not time out.

## Reporting a difference from real hardware

Open an issue on
[emu198x/emu198x](https://github.com/emu198x/emu198x/issues/new/choose),
whether you use this crate on its own or inside the emulator. This
repository takes pull requests but not issues, so that every report is in
one place and nobody has to know which chip is at fault before filing.

The most useful reports name the Atari model and the drive, include the
command sequence, and say what real hardware does and how you know: a manual
page, a recording, or a test from a suite.

## Contributing

See the [contributing guide](https://github.com/emu198x/.github/blob/main/CONTRIBUTING.md).
A fix should cite the hardware source it follows and come with a test that
fails without it.

## Releases and licence

The crate is versioned on its own and bumps only when it changes; see the
[changelog](https://github.com/emu198x/atari-sio/blob/main/crates/emu198x-atari-sio/CHANGELOG.md). Releases go
through release-plz: merging its release pull request tags the crate and
publishes it.

Licensed GPL-2.0-or-later.
