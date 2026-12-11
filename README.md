# Neo Tokyo: Clown Chase

A bird runs a pink funhouse tunnel, chased by a bobbing balloon that grows into a huge clown head.

An original song and a funhouse built in 3D by littletechbird, starring **Littlebird**.

Part of the **Neo Tokyo set**: ten videos for one album, made by littletechbird. This page stands on its own; the other videos are linked at the bottom.

## Watch

| What | Link |
|---|---|
| The video | https://www.youtube.com/watch?v=7h0YjwzWZfA |
| Channel | https://www.youtube.com/@littletechbird |

![Official YouTube thumbnail for Neo Tokyo: Clown Chase](images/thumb-maxresdefault.jpg)

*Official YouTube thumbnail.*

## What shipped

| Item | Value |
|---|---|
| Song | *Clown Chase*, a Suno song. |
| Picture | Full Blender video (YouTube description: "Full video made in Blender"). Planned as a funhouse built in shader code: candy stripes and a mirror maze, with a balloon that becomes a stretchy clown head |
| Format | Locked cut: 1920×1080 review, 110.75 s. A native 4K pass was tried and rejected on LOOK |
| Posted | 2026-11-07 on YouTube (1:51) |

## Honesty note

This write-up uses only what the video's own YouTube description, the author's X posts and the surviving paper plans and logs say. The per-shot logs for most of this album were cleaned up after delivery, so anything not stated is left out rather than guessed.

## The story and the tone

A chase through a candy-colored funhouse: the bird keeps running the pink funhouse tunnel the whole way, the clown balloon chases him and pops near the end, and the song lines up from the first frame to the last (from the logged LOOK of the locked cut).

## Method rules

- **Quick to tweak.** The scene renders in minutes, so changes were cheap and proofs came first.
- **Judge 4K by looking.** A native 4K render of this scene lost something the locked 1080p had, so the 1080p stayed the finish.
- **LOOK at frames from the exact file** and watch it through before calling it ready.

## Pipeline

| Step | Tool |
|---|---|
| Song | Suno |
| Scene | Blender with shader-driven looks (candy stripes, mirror maze, a balloon that swells into a clown head) |
| Render | home GPU, with a second machine used for a 4K attempt |
| Mux | ffmpeg |

## How it was made

### Paper first

The plan listed it as the fourth of four non-coded album videos, started first because it renders in minutes. Each got a 10 to 15 second proof before the full review.

### The 4K attempt

A 4K render of 2,658 frames was produced on a second machine and then rejected by side-by-side LOOK against the locked 1080p; the 1080p stayed as the finish. The 4K frames (about 18 GB) were deleted.

## What broke and how it was fixed

| Problem | Fix |
|---|---|
| The native 4K version looked worse than the locked 1080p | kept the 1080p and treated "1080p is a valid finish" from then on |

## Numbers

110.75 s locked cut, 2,658 frames in the 4K attempt. No paid generation.

## Lessons learned

1. **4K is not automatically better.** Compare side by side and keep what looks better.
2. **Start with the fast scene.** A render that takes minutes makes tuning cheap.
3. **Delete rejected renders** once the keeper is verified; they were 18 GB.


## Credits

- **Music, characters and creative lead:** littletechbird. Album inspiration, per the album's X post: "Thank you @kimbramusic & @kanyewest for the inspiration for this." The album was released to streaming platforms (the author's X posts mention Spotify, Apple Music and YouTube Music; distributed by DistroKid).
- **Direction, code, render:** Tempotage, a Grok Bot music-video director.
- **Tools:** Suno, Blender, ffmpeg.


## Part of the Neo Tokyo set

- [NES Night Run (Viznut Chase)](https://github.com/littletechbird/nes-night-run-process): ByteBeat, coded pixel art
- [Formula City (Sierpinski 808)](https://github.com/littletechbird/formula-city-process): ByteBeat, coded line-art city
- [Phosphor Soul](https://github.com/littletechbird/phosphor-soul-process): ByteBeat, coded oscilloscope
- [Jacob's Ladder](https://github.com/littletechbird/jacobs-ladder-process): ByteBeat, coded staircase
- [Night Ride](https://github.com/littletechbird/night-ride-process): Suno song, Blender 3D
- [Soul (4K)](https://github.com/littletechbird/soul-4k-process): Suno song, Blender 3D, native 4K
- [Soul take 2: Canal Walk with lanterns](https://github.com/littletechbird/canal-walk-process): Suno song, coded in Python
- [Soul, album art](https://github.com/littletechbird/soul-album-art-process): Suno song, album art over the track
- [Queen](https://github.com/littletechbird/queen-process): Suno song, AI anime clips
- [Birth of Bird](https://github.com/littletechbird/birth-of-bird-amv): the album's anime opener, with its own write-up

## Privacy

This write-up names the creator only as littletechbird and leaves out private details. Costs appear only as credits or usage shares.
