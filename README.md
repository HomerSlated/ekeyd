# Simtec Electronics Entropy Key (UDEKEY01)

The Entropy Key is a USB hardware random number generator produced by
Simtec Electronics. It plugs into any USB port and feeds cryptographic-quality
entropy directly into the kernel's random pool, where it is available to all
software via `/dev/random` and `/dev/urandom` — with no application changes
required.

## How it generates entropy

The device contains two reverse-biased P-N junctions operating in avalanche
breakdown. In this regime, quantum tunnelling events cause electrons to cross
the junction barrier at genuinely unpredictable moments — an irreducibly
quantum-mechanical process that cannot, even in principle, be predicted or
reproduced. The resulting shot noise is sampled, digitised, and combined from
both junctions independently. The two streams are XORed for output and
continuously compared against each other for statistical bias; the device
refuses to emit entropy if either channel fails its self-tests.

The output is Skein-256 whitened and encrypted before transmission over USB,
authenticated with a per-session key derived from a Long-Term Key that only
the device and its owner know.

## CPU hardware RNGs and why you might not trust them

Modern x86 CPUs (Intel since Ivy Bridge, AMD since Zen) include on-die
hardware RNGs exposed via the `RDRAND` and `RDSEED` instructions. These
typically sample thermal noise in ring oscillators — a legitimate physical
entropy source, but one that is entirely opaque to the software stack above it.

The concern is straightforward: the RNG logic sits inside the same silicon as
the rest of the CPU, under the control of the CPU vendor, and cannot be
independently audited. Any defect — whether accidental or deliberate — would
be invisible to the operating system or application relying on it. This is not
a theoretical worry: Intel acknowledged a RDRAND erratum affecting some Ivy
Bridge processors, and several CPU generations have shipped with bugs that
caused `RDRAND` to return incorrect output under specific conditions. The
NSA's documented subversion of the Dual_EC_DRBG standard (a software PRNG, but
illustrating the same class of threat) sharpened skepticism further. As a
result, the Linux kernel and major BSDs treat `RDRAND`/`RDSEED` as one input
to be *mixed with* other entropy sources, not as a sole source of trust.

An external hardware RNG like the Entropy Key has a different trust model: the
device is physically separate, the protocol is documented and inspectable, and
the entropy generation mechanism is based on a well-understood physical
phenomenon in discrete components.

## Abandonment and compatibility drift

Simtec Electronics ceased active development of the Entropy Key software around
2011 and the company subsequently shut down. The canonical source repository
(mirrored at [BlameOmar/ekeyd](https://github.com/BlameOmar/ekeyd)) is
archived read-only at version 1.1.4.

In the intervening years, `ekeyd` stopped building on modern toolchains:

- GCC 12+ introduced `-Werror=use-after-free`, catching a latent bug in the
  keyring writer
- LuaSocket 3.x changed the semantics of `require "socket"`, breaking the
  daemon's control plane
- `ekeydctl` had its config path hardwired, making non-default installations
  awkward

## What this repository contains

This repository provides the patches and supporting files needed to build and
install `ekeyd` on a modern Linux system:

| Path | Contents |
|------|----------|
| `patches/` | A single patch fixing all three compatibility issues |
| `dist/etc/sv/ekeyd/` | runit service files (run script + down file) |
| `dist/lib/systemd/system/` | systemd unit file |
| `dist/etc/udev/rules.d/` | udev rule for stable `/dev/entropykey` symlink |
| `dist/etc/entropykey/` | Sample configuration file |
| `LICENCE` | Original ekeyd licence |

For build instructions, see [BUILD.md](BUILD.md).

For installation, key initialisation, and daemon setup, see [HOWTO.md](HOWTO.md).
