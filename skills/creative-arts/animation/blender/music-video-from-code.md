---
id: creative-arts.animation.blender.music-video-from-code
name: music-video-from-code
category: creative-arts
field: animation
product: blender
tags: [blender, bpy, eevee, python, headless, music-video, video-clip, song, beat-sync, bpm, beat-grid, comedy, cartoon, animatic, contact-sheet, render-farm, tiktok, reels, shorts, vertical-video]
level: advanced
status: draft
description: "Make an animated music video or funny clip for a song in Blender from Python alone: find the beat, write each shot as a function of song time, preview, catch glitches, render and add sound."
sources:
  - https://docs.blender.org/manual/en/latest/advanced/command_line/arguments.html
  - https://docs.blender.org/manual/en/latest/render/eevee/render_settings/sampling.html
licence: Apache-2.0
version: 1
updated: 2026-12-28
---

# Music video from code

**Goal:** a finished animated clip cut to a song, made by one Blender project that is nothing but Python, so any shot can be
changed and rendered again on its own. Suits a 30 second to 3 minute clip with simple stylised characters, many sets and many
gags. It does not suit subtle acting: hand-keyed work wins there.

Everything below was run on Blender 4.5.14 (Windows, Radeon RX 6900 XT) for an 87.8 second, 31 shot, vertical clip.

## 1. Find the beat first

Every cut and every gag hangs on this, so do it before the storyboard. Get a rough tempo by autocorrelation, listen for two or
three big hits far apart (each drop, the first beat after a stop), and divide the distance by the whole number of beats
between them. That is exact, where a tempo guess alone drifts: 0.1 bpm out at 166 bpm is 50 ms late after 84 seconds.

```python
import subprocess, sys, numpy as np

def onsets(path, sr=22050, h=128):
    """How much new sound starts in each 5.8 ms slice: (strength, slices per second)."""
    x = np.frombuffer(subprocess.run(["ffmpeg", "-v", "error", "-i", path, "-ac", "1", "-ar", str(sr), "-f", "f32le", "-"], capture_output=True, check=True).stdout, np.float32)
    S = np.abs(np.fft.rfft(np.lib.stride_tricks.sliding_window_view(np.pad(x, 512), 1024)[::h] * np.hanning(1024), axis=1))
    f = np.maximum(0, np.diff(np.log1p(20 * S), axis=0, prepend=0)).sum(1)
    return np.maximum(0, f - np.convolve(f, np.ones(87) / 87, "same")), sr / h

def rough_bpm(f, r, slow=100, fast=200):
    ac = np.correlate(f, f, "full")[len(f) - 1:]; B = np.arange(slow, fast, .05)
    return B[np.argmax(sum(np.interp(r * 60 / B * m, np.arange(len(ac)), ac) for m in (1, 2, 4, 8, 16)))]

def grid(hits, bpm):
    """hits: 2 or more big moments on the beat (drops, first beat after a stop), far apart. Returns the exact beat."""
    n = [round((h - hits[0]) * bpm / 60) for h in hits]; beat, first = np.polyfit(n, hits, 1)
    return beat, first, [round((h - first - k * beat) * 1000) for h, k in zip(hits, n)]

if __name__ == "__main__":
    f, r = onsets(sys.argv[1]); bpm = rough_bpm(f, r); print(f"rough {bpm:.1f} bpm")
    for t in map(float, sys.argv[2:]):            # snap each hit you heard to the strongest onset within 80 ms
        i = int((t - .08) * r); j = i + int(.16 * r); print(f"  {t} -> {(i + np.argmax(f[i:j])) / r:.3f}")
    if len(sys.argv) > 3:
        b, a, e = grid([(int((t - .08) * r) + np.argmax(f[int((t - .08) * r):int((t - .08) * r) + int(.16 * r)])) / r for t in map(float, sys.argv[2:])], bpm); print(f"beat {b:.5f} s = {60 / b:.2f} bpm, off by {e} ms at the hits")
```

`python beatgrid.py song.wav 37.93 61.06 72.62` printed `rough 166.0 bpm`, `beat 0.36124 s`, `off by [0, 1, -1] ms at the hits`.
More than about 20 ms at any hit means a wrong beat count, a hit that is not on the beat, or a song whose tempo moves.

Then write the storyboard as a table with start and end in seconds taken from the grid. Put the funniest picture on the drop,
one idea per shot, and give a gag about 1.5 to 3 seconds. Let the music's stops do work: when the band cuts out, hold still.

## 2. One function per shot, driven by song time

Each shot builds its set once and returns `upd(t)`, which places **everything** from the song time alone, never from the frame
before. That one rule buys the rest: frames can be skipped, repeated, resumed or split between processes, and a still at any
second is exact. Particles follow the same rule: position = start + speed x age + gravity x age squared, with a fixed seed.

```python
# blender -b --python-exit-code 1 -P clip.py -- --out frames [--scale 100] [--fps 30] [--samples 24] [--stills 6] [--only drop] [--part 0/2]
import argparse, math, os, sys, time, traceback
import bpy
BEAT, DROP = .36141, 4.0                                 # from the beat grid: beat length, and one downbeat
SHOTS = []

def shot(a, b):                                          # a, b: seconds in the song
    return lambda f: (SHOTS.append((a, b, f)), f)[1]

def smooth(t, a, b):                                     # 0 to 1 between a and b
    x = min(1., max(0., (t - a) / (b - a))); return x * x * (3 - 2 * x)

def hit(t, t0, tau=.12):                                 # 1 at t0, then dies away: bounces, shakes, flashes
    return math.exp(-(t - t0) / tau) if t >= t0 else 0.

def new():                                               # empty scene, camera, light
    bpy.ops.wm.read_factory_settings(use_empty=True); s = bpy.context.scene
    s.render.engine = "BLENDER_EEVEE_NEXT"; s.eevee.shadow_ray_count = 4; s.view_settings.view_transform = "Standard"
    c = bpy.data.objects.new("c", bpy.data.cameras.new("c")); s.collection.objects.link(c); s.camera = c; c.location, c.rotation_euler = (0, -8, 1), (math.pi / 2, 0, 0)
    l = bpy.data.objects.new("l", bpy.data.lights.new("l", "AREA")); s.collection.objects.link(l); l.location, l.data.energy, l.data.size = (0, -4, 6), 250, 3; l.rotation_euler = (.6, 0, 0)

@shot(0, DROP)
def intro():
    new(); bpy.ops.mesh.primitive_uv_sphere_add(); o = bpy.context.object
    def upd(t):
        b = t / BEAT % 1; o.location.z = 1.2 * 4 * b * (1 - b); q = .25 * hit(b, 0, .08); o.scale = (1 + q, 1 + q, 1 - q)
    return upd

@shot(DROP, DROP + 8 * BEAT)
def drop():
    new(); bpy.ops.mesh.primitive_monkey_add(); o = bpy.context.object
    def upd(t):
        k = .3 + .8 * smooth(t, DROP, DROP + .2) + .3 * hit(t, DROP + .2); o.scale = (k, k, k); o.rotation_euler.z = 6.28 * smooth(t, DROP + 4 * BEAT, DROP + 6 * BEAT)
    return upd

def check():
    s = sorted((a, b) for a, b, _ in SHOTS); assert s[0][0] == 0 and all(abs(x[1] - y[0]) < .01 for x, y in zip(s, s[1:])), "gap or overlap in the shot list"

if __name__ == "__main__":
    p = argparse.ArgumentParser(); p.add_argument("--out"); p.add_argument("--only", default=""); p.add_argument("--part", default="0/1")
    for n, d in (("scale", 100), ("fps", 30), ("samples", 24), ("stills", 0)): p.add_argument("--" + n, type=int, default=d)
    o = p.parse_args(sys.argv[sys.argv.index("--") + 1:]); check(); o.out = os.path.abspath(o.out); os.makedirs(o.out, exist_ok=True)
    k, n = map(int, o.part.split("/")); bad = 0
    for a, b, f in [s for i, s in enumerate(SHOTS) if (s[2].__name__ in o.only.split(",") if o.only else i % n == k)]:
        if o.stills: job = [(f"{f.__name__}_{i:02d}", a + (b - a) * (i + .5) / o.stills) for i in range(o.stills)]
        else: job = [(f"{i:05d}", max(a, i / o.fps)) for i in range(round(a * o.fps), round(b * o.fps))]        # never earlier than the shot's start
        job = [j for j in job if not os.path.exists(f"{o.out}/{j[0]}.png")]                                   # so a stopped render carries on
        try:
            if job: upd = f(); s = bpy.context.scene; s.render.resolution_x, s.render.resolution_y, s.render.resolution_percentage = 1080, 1920, o.scale; s.eevee.taa_render_samples = o.samples
            t0 = time.time()
            for name, t in job: upd(t); s.render.filepath = f"{o.out}/{name}.png"; bpy.ops.render.render(write_still=True)
            if job: print(f"SHOT {f.__name__}: {len(job)} frames, {(time.time() - t0) / len(job):.2f} s each", flush=True)
        except Exception: bad += 1; print("BROKEN", f.__name__); traceback.print_exc()                          # carry on, fail at the end
    sys.exit(bad)
```

Traps this template already avoids:

- **A frame just before its shot starts.** Frame 1658 is 55.267 s, but the shot began at 55.28 s, so a lookup of "the last cut
  before now" found nothing and the shot crashed. `max(a, i / fps)` fixes it for every shot. A 10 fps preview never showed it;
  only a pass over every frame did.
- **Relative output paths.** Blender on Windows wrote pictures meant for `work/stills` to a folder of that name at the root of
  the C drive, not in the project. Use `os.path.abspath`.
- **One broken shot stopping the rest.** Catch, print `BROKEN name`, carry on, and exit non-zero at the end.

## 3. Make the singer follow the song

Work out loudness and pitch of the voice 60 times a second and save them. Loudness opens the beak or mouth. For a rubber neck,
let a spring chase the pitch so it overshoots, which reads as effort. Snap poses on the beat and let them settle: moves of 0.08
to 0.16 s between held poses look more comic than smooth drifting.

## 4. Look early, cheaply and often

| Pass | Settings | Finds | Time for 87.8 s |
|---|---|---|---|
| Stills | 6 per shot, 30%, 8 samples | framing, light, missing props, unreadable signs | 20 s |
| Animatic with the song | 10 fps, 30%, 8 samples | story, timing, dull shots | 70 s |
| Every frame, tiny | 30 fps, 20%, 4 samples | crashes and one-frame glitches | about 4 min |
| Final | 30 fps, 100%, 40 samples, 4 shadow rays | things passing through each other | about 20 min |

Lay stills out one row per shot, and the animatic as strips with the time on each picture. View them; do not trust the exit
code. After the tiny pass, list the jumps between neighbouring frames that are not at a planned cut:

```python
# python jumps.py frames 4.0 6.89   (a folder of 30 fps frames named 00000.png up, then the planned cut times)
import sys, os
from concurrent.futures import ThreadPoolExecutor
import numpy as np
from PIL import Image
d, cuts = sys.argv[1], [0.] + [float(c) for c in sys.argv[2:]]; fs = sorted(os.listdir(d))
assert [int(f[:5]) for f in fs] == list(range(len(fs))), "frames missing"
with ThreadPoolExecutor(8) as ex:
    A = np.stack(list(ex.map(lambda f: np.asarray(Image.open(f"{d}/{f}").convert("L").resize((90, 160)), np.float32), fs)))
D = np.abs(np.diff(A, axis=0)).mean((1, 2))
for i, v in enumerate(D):
    t = (i + 1) / 30; near = np.median(np.r_[D[max(0, i - 6):i], D[i + 1:i + 7]])
    if v > 6 and v > 4 * near + 1 and min(abs(t - c) for c in cuts) > .05: print(f"jump at {t:.2f} s: {v:.0f}, its neighbours {near:.1f}")
```

Look at each one it prints. Whip pans, flashes and in-shot cuts are expected (54 of them in this clip); anything else is a bug.

It cannot see two objects passing through each other. Stills and the jump list missed all five such shots here. Strips of the
finished file at 2 pictures a second showed one of them; it took strips at 5 a second to show the other four. The usual causes,
worth checking in the shot code first:

- **A reveal by a door or lid.** The character must start in a real space behind it (walls, ceiling, light), not in front of
  the closed door. Look at the first ten frames of every such shot.
- **Ducking into a bin, box or bucket.** Wings, tails and hats leave through the sides on the way down. Fold and slim the
  character as it sinks, and hide it only once it is wholly below the rim. Measure it: in every frame, evaluate the meshes and
  count points outside the container's walls and below its rim.

## 5. Final render

- **Shadow rays before samples.** Over four shots at 24 samples, `eevee.shadow_ray_count = 4` halved the grain (mean error
  against a 256 sample render 0.83 to 0.43, out of 255) at about the same time a frame, after one shader build of about 4 s.
  Doubling the samples instead reached only 0.54.
- Run two processes with `--part 0/2` and `--part 1/2` at low priority. Shots go to them in turn, so slow ones spread out.
- `view_transform = "Standard"` keeps flat cartoon colours as picked; the default view greys them.
- Join with `ffmpeg -framerate 30 -i frames/%05d.png -i song.wav -vf scale=out_color_matrix=bt709:out_range=tv
  -af asetpts=N/SR/TB,apad -t 87.8 -c:v libx264 -crf 17 -pix_fmt yuv420p -colorspace bt709 -color_primaries bt709
  -color_trc bt709 -c:a aac -b:a 256k -movflags +faststart`. The `-af` part starts the song at exactly zero and lets the
  picture run on after it ends.

## 6. Sound: the song alone, unless effects are asked for

A music video carries the song and nothing else. This clip first went out with cartoon effects that nobody had asked for, and
the client had them taken off. Hand over one file with the song untouched, and prove it: subtract the original song from the
finished file's sound; what is left should be 30 dB or more below the song.

If the client does ask for effects, keep one list of `(seconds, sound, loudness, left-right)` beside the shot list and build
the track from it. Keep them 5 to 15 dB under the song at their moment; only the few that are the joke itself may go over it.

## Rights

A song belongs to its makers. Check the licence, or post with the platform's own copy of the track, and credit them. Keep
lyrics, real logos and real people's likenesses out of the pictures.

## Verify

- [ ] The beat grid lands within 20 ms of a big hit near the start, the middle and the end of the song.
- [ ] `check()` passes: no gap or overlap in the shot list. No `BROKEN` line, exit code 0, and no missing frame number.
- [ ] Every jump the script lists has been looked at.
- [ ] Frames pulled from the **finished file** at the big hits show the picture planned for them.
- [ ] The whole finished file has been looked through as strips at 5 pictures a second, first ten frames of each reveal included.
- [ ] Picture and sound are the same length to within one frame.

Related: `creative-arts.animation.blender.blendercraft-headless` (Blender without its window),
`creative-arts.animation.blender.eevee-shadows`, `creative-arts.animation.principles.comedic-timing`,
`creative-arts.film-live-action.film-editing.cutting-to-music-and-dance-numbers`,
`creative-arts.animation.sound-design.shotlist-driven-sfx-and-sting-track`,
`creative-arts.animation.encode-delivery.image-sequence-encode`.
