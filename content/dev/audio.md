---
draft: true # Hidden until we know if we want to support audio on the device.
title: Audio
weight: 25
params:
  art: /audio.png
  icon: fa-solid fa-music
  emoji: 🔊
---

## 🧱 Basics

Sound in Firefly Zero is constructed as a tree of nodes. There is already one node present, called `OUT`. Everything connected to it will play on the speakers (or headphones) of the device. Some nodes, called *sources*, can produce a sound by generating it using math or by reading it from memory or file system. For example, to play note A in 4th octave (440 Hz) using a sine wave:

{{< hint warning >}}
**Loud sounds ahead!**

Turn your volume down. Loud sounds may damage your hearing. Also, when you experiment with the sound by yourself, keep in mind that you won't hear too low or too high frequences but they still can harm your hearing if played too loud.
{{< /hint >}}

{{< tabs >}}
{{< tab "Rust" >}}

```rust
#![no_std]
#![no_main]
use firefly_rust::audio;

#[unsafe(no_mangle)]
extern "C" fn boot() {
    audio::OUT.add_sine(audio::Freq::A4, 0.);
}
```

{{< /tab >}}
{{< tab "Go" >}}

```go
package main

import (
    "github.com/firefly-zero/firefly-go/firefly"
    "github.com/firefly-zero/firefly-go/firefly/audio"
)

func init() {
    firefly.Boot = boot
}

func boot() {
    audio.Out.AddSine(audio.A4, 0.)
}
```

{{< /tab >}}
{{< tab "Zig" >}}

```zig
const ff = @import("firefly");

pub export fn boot() void {
    _ = ff.audio.out.add.sine(.a4, 0.0);
}
```

{{< /tab >}}
{{< tab "AssemblyScript" >}}

```ts
import "firefly-as/assembly";
import * as audio from "firefly-as/assembly/audio";

export function boot(): void {
  audio.OUT.addSine(audio.Freq.A4, 0);
}
```

{{< /tab >}}
{{< tab "C/C++" >}}

```c
#include "./vendor/firefly/firefly.c"

BOOT void boot()
{
    add_sine(OUT, 440.0, 0.0);
}
```

{{< /tab >}}
{{< tab "Odin" >}}

```odin
package main

import "./vendor/firefly/audio"

@(export = true)
boot :: proc "contextless" () {
    audio.add_sine(audio.OUT, audio.A4, 0)
}
```

{{< /tab >}}
{{< tab "MoonBit" >}}

```moonbit
fn main {}

pub fn boot() -> Unit {
  @audio.out.add_sine(@audio.A4, 0) |> ignore
}
```

{{< /tab >}}
{{< /tabs >}}

<audio controls src="/sine.mp3" preload="metadata"></audio>

{{< hint info >}}
If you want to visualize audio, try [Friture](https://friture.org/), a free and open-source cross-platform program that can show frequencies of any audio you play. Playing the example above should show a sharp spike at 440 Hz on the "FFT Spectrum" panel.
{{< /hint >}}

You can connect up to 4 child nodes to a single node, including `OUT`. For example, to play the chord C (notes C, E, and G):

{{< tabs >}}
{{< tab "Rust" >}}

```rust
audio::OUT.add_sine(audio::Freq::C4, 0.);
audio::OUT.add_sine(audio::Freq::E4, 0.);
audio::OUT.add_sine(audio::Freq::G4, 0.);
```

{{< /tab >}}
{{< tab "Go" >}}

```go
audio.Out.AddSine(audio.C4, 0.)
audio.Out.AddSine(audio.E4, 0.)
audio.Out.AddSine(audio.G4, 0.)
```

{{< /tab >}}
{{< tab "Zig" >}}

```zig
_ = ff.audio.out.add.sine(.c4, 0.0);
_ = ff.audio.out.add.sine(.e4, 0.0);
_ = ff.audio.out.add.sine(.g4, 0.0);
```

{{< /tab >}}
{{< tab "AssemblyScript" >}}

```ts
audio.OUT.addSine(audio.Freq.C4, 0);
audio.OUT.addSine(audio.Freq.E4, 0);
audio.OUT.addSine(audio.Freq.G4, 0);
```

{{< /tab >}}
{{< tab "C/C++" >}}

```c
add_sine(OUT, 261.626, 0.0);
add_sine(OUT, 329.628, 0.0);
add_sine(OUT, 391.995, 0.0);
```

{{< /tab >}}
{{< tab "Odin" >}}

```odin
audio.add_sine(audio.OUT, audio.C4, 0)
audio.add_sine(audio.OUT, audio.E4, 0)
audio.add_sine(audio.OUT, audio.G4, 0)
```

{{< /tab >}}
{{< tab "MoonBit" >}}

```moonbit
@audio.out.add_sine(@audio.C4, 0) |> ignore
@audio.out.add_sine(@audio.E4, 0) |> ignore
@audio.out.add_sine(@audio.G4, 0) |> ignore
```

{{< /tab >}}
{{< /tabs >}}

<audio controls src="/chord.mp3" preload="metadata"></audio>

In between the source nodes and the output, you can add *effect* nodes that modify the sound that comes through them. For example, the `Gain` node can be used to increase or decrease the gain (volume) of the sound:

{{< tabs >}}
{{< tab "Rust" >}}

```rust
let gain = audio::OUT.add_gain(0.5);
gain.add_sine(audio::Freq::A4, 0.);
```

{{< /tab >}}
{{< tab "Go" >}}

```go
gain := audio.Out.AddGain(0.5)
gain.AddSine(audio.A4, 0.)
```

{{< /tab >}}
{{< tab "Zig" >}}

```zig
const gain = ff.audio.out.add.gain(0.5);
_ = gain.add.sine(.a4, 0.0);
```

{{< /tab >}}
{{< tab "AssemblyScript" >}}

```ts
const gain = audio.OUT.addGain(0.5);
gain.addSine(audio.Freq.A4, 0);
```

{{< /tab >}}
{{< tab "C/C++" >}}

```c
AudioNode gain = add_gain(OUT, 0.5);
add_sine(gain, 440.0, 0.0);
```

{{< /tab >}}
{{< tab "Odin" >}}

```odin
gain := audio.add_gain(audio.OUT, 0.5)
audio.add_sine(gain, audio.A4, 0)
```

{{< /tab >}}
{{< tab "MoonBit" >}}

```moonbit
let gain = @audio.out.add_gain(0.5)
gain.add_sine(@audio.A4, 0) |> ignore
```

{{< /tab >}}
{{< /tabs >}}

<audio controls src="/gain.mp3" preload="metadata"></audio>

Finally, you can change parameters of nodes over time using *modulators*. For example, use `LinearModulator` to linearly raise gain value from 0 to 1 in a span of 2 seconds:

{{< tabs >}}
{{< tab "Rust" >}}

```rust
let gain = audio::OUT.add_gain(0.);
let modulator = audio::LinearModulator {
    start_at: audio::Time::ZERO,
    end_at: audio::seconds(2),
};
gain.modulate(0., 1., modulator);
gain.add_sine(audio::Freq::A4, 0.);
```

{{< /tab >}}
{{< tab "Go" >}}

```go
gain := audio.Out.AddGain(0.)
gain.Modulate(0., 1., audio.LinearModulator {
    StartAt: 0,
    EndAt:   audio.Seconds(2),
});
gain.AddSine(audio.A4, 0.)
```

{{< /tab >}}
{{< tab "Zig" >}}

```zig
const gain = ff.audio.out.add.gain(0.0);
const mod: ff.audio.LinearModulator = .{
    .start_at = .zero,
    .end_at = .seconds(2),
};
gain.modulate(0, 1, mod);
_ = gain.add.sine(.a4, 0.0);
```

{{< /tab >}}
{{< tab "AssemblyScript" >}}

```ts
const gain = audio.OUT.addGain(0.0);
const mod = audio.LinearModulator.new(
  audio.Time.seconds(0),
  audio.Time.seconds(2),
);
gain.modulate(0, 1, mod);
gain.addSine(audio.Freq.A4, 0);
```

{{< /tab >}}
{{< tab "C/C++" >}}

```c
AudioNode gain = add_gain(OUT, 0.0);
LinearModulator mod = {
    .start_at = seconds(0),
    .end_at = seconds(2)};
mod_linear(gain, 0.0, 1.0, mod);
add_sine(gain, 440.0, 0.0);
```

{{< /tab >}}
{{< tab "Odin" >}}

```odin
gain := audio.add_gain(audio.OUT, 0)
mod := audio.LinearModulator{
    audio.seconds(0),
    audio.seconds(2),
}
audio.modulate(gain, 0, 1, mod)
audio.add_sine(gain, audio.A4, 0)
```

{{< /tab >}}
{{< tab "MoonBit" >}}

```moonbit
let gain = @audio.out.add_gain(0.0)
let mod = @audio.LinearModulator::{
  start_at: @audio.Time::seconds(0),
  end_at: @audio.Time::seconds(2),
}
gain.add_sine(@audio.A4, 0) |> ignore
```

{{< /tab >}}
{{< /tabs >}}

<audio controls src="/mod-linear-gain.mp3" preload="metadata"></audio>

{{< hint info >}}
Technically, there are two kinds of modulators:

1. [LFOs](https://en.wikipedia.org/wiki/Low-frequency_oscillation)
1. [Envelopes](https://w.wiki/QpSG)
{{< /hint >}}

## 💽 Playing audio files

Apps can play WAV files from ROM. First, include the file into ROM using `firefly.toml`:

```toml
[files]
muzak = { path = "muzak.wav" }
```

Now, pass the file path into `add_file` method of an audio node:

{{< tabs >}}
{{< tab "Rust" >}}

```rust
audio::OUT.add_file("muzak");
```

{{< /tab >}}
{{< tab "Go" >}}

```go
audio.Out.AddFile("muzak")
```

{{< /tab >}}
{{< tab "Zig" >}}

```zig
ff.audio.out.add.file("muzak");
```

{{< /tab >}}
{{< tab "AssemblyScript" >}}

```ts
audio.OUT.addFile("muzak");
```

{{< /tab >}}
{{< tab "C/C++" >}}

```c
add_file(OUT, "muzak")
```

{{< /tab >}}
{{< tab "Odin" >}}

```odin
audio.add_file("muzak")
```

{{< /tab >}}
{{< tab "MoonBit" >}}

```moonbit
@audio.out.add_file(b"muzak") |> ignore
```

{{< /tab >}}
{{< /tabs >}}

## 🧰 Available nodes

Sources:

* `empty`: empty audio source that is always stopped.
* `zero`: audio source producing silence.
* `file`: audio file from ROM.
* `sine`: sine wave generator.

  <audio controls src="/sine.mp3" preload="metadata"></audio>

* `square`: square wave generator.

  <audio controls src="/square.mp3" preload="metadata"></audio>

* `sawtooth`: sawtooth wave generator.

  <audio controls src="/sawtooth.mp3" preload="metadata"></audio>

* `triangle`: triangle wave generator.

  <audio controls src="/triangle.mp3" preload="metadata"></audio>

* `noise`: white noise generator.

  <audio controls src="/noise.mp3" preload="metadata"></audio>

{{< hint info >}}
The sine, square, triangle, sawtooth, and white noise are the most basic sounds. You can learn more about them and about how sound works in an amazing interactive tutorial [Let's learn about waveforms](https://pudding.cool/2018/02/waveforms/).
{{< /hint >}}

Playback control:

* `mute`: consumes the input nodes but produces silence.
* `pause`: can be paused using modulation.
* `loop`: resets the input if it stops.

Left and right channel mixing:

* `pan`: shift the audio to the left (0.0), right (1.0), or something in between.
* `take_left`: convert stereo to mono by taking the left channel.
* `take_right`: convert stereo to mono by taking the right channel.
* `swap`: swap left and right channels of the stereo input.

Nodes mixing:

* `mix`: mix all the inputs. Stops only if all input sources stop. Most of the other nodes (including the root `OUT` node), if given multiple inputs, will behave the same as `mix`.
* `all_for_one`: same as `mix` but stops when any of the sources stops.
* `concat`: play the inputs one after the other, in the order as they added. An input is played if all previous inputs have stopped.

Misc:

* `clip`: [clipping](https://en.wikipedia.org/wiki/Clipping_(audio)). Clamps the input amplitude. Can be used for hard [distortion](https://en.wikipedia.org/wiki/Distortion_(music)).
* `gain`: increases or decreases gain by the given multiplier.
* `track_position`: can be used to track how much time has passed since this node was added (or reset).
* `high_pass`: [high-pass filter](https://en.wikipedia.org/wiki/High-pass_filter).
* `low_pass`: [low-pass filter](https://en.wikipedia.org/wiki/Low-pass_filter).

## 🎛 Available modulators

LFOs:

* `SineModulator`: sine wave low-frequency oscillator. It looks like this: `∿`.

  <audio controls src="/mod-sine-gain.mp3" preload="metadata"></audio>

* `SquareModulator`: square wave low-frequency oscillator. It looks like this: `🭿🭾🭿🭾🭿🭾🭿🭾`.
* `SawtoothModulator`: sawtooth wave low-frequency oscillator. It looks like this: `╱│╱│╱│╱│`.

Envelopes:

* `LinearModulator`: linear (ramp up or down) envelope. It looks like this: `⎽╱⎺` or `⎺╲⎽`. The value before `start_at` is 0, the value after `end_at` is 1, and the value between `start_at` and `end_at` changes linearly from 0 to 1.

  <audio controls src="/mod-linear-gain.mp3" preload="metadata"></audio>

* `HoldModulator`: hold envelope. It looks like this: `⎽│⎺` or `⎺│⎽`. The value before `time` is 0 and the value after `time` is 1. Equivalent to `LinearModulator` with `start_at` being equal to `end_at`.
* `AdsrModulator`: ADSR envelope, which stands for Attack, Decay, Sustain, and Release. It looks like this: `🭋🭍🬹🬿`. The value first spikes to 1 (attack), the goes to sustain level (decay), holds the level (sustain), and then drops to 0 (release).

  <audio controls src="/mod-adsr-gain.mp3" preload="metadata"></audio>
