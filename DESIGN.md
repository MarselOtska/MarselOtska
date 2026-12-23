# Design notes

## Idea

A name standing in a real place. Limestone, sea and an olive branch, with the type set inside the scene instead of on top of it: the arch passes in front of the letters, the branch in front of the arch. One line in the scene makes the promise: I build software you would miss.

## Story

The first screen has to win the reader in ten seconds: the name, the promise, a question, and one way to reply. After that each project opens with the moment someone needs it, and the technology comes second. The page ends by handing the story to the reader.

## Type

| Role | Face | Setting |
| --- | --- | --- |
| Name | Bodoni Moda, display cut (opsz 96, 400) | 350 on a 1920 frame, tracking -0.055em, leading 0.86 |
| Section titles | Bodoni Moda (opsz 40, 420) | 46px high, tracking -0.03em |
| Promise in the hero | Bodoni Moda (opsz 18, 440) | 60 on a 1920 frame, always on clear sky |
| Text | GitHub's own font | Not overridden |

The smaller optical size gives the section titles thicker hairlines, so they survive at 46px. All type in images is outlined because GitHub does not load web fonts.

## Colour

| Name | Value | Use |
| --- | --- | --- |
| Ink | `#1B2329` | Name and titles on light |
| Paper | `#F1ECE1` | Titles on dark |
| Stone | `#ECE5D8` to `#D9CFBB` | iPhone plate |
| Olive | `#4F5B33` | One tile, picked from the branch |

## Layout

Full-width plates set the pace and pairs sit between them. Image corners are square. The hero and both plates have separate portrait versions below 600px, so phones get a new composition and not a shrunken one.

## Motion

One moment: the name slides 56 units into place behind the arch while the branch settles. It ends within five seconds, never loops, and the name is readable from the first frame. With `prefers-reduced-motion` nothing moves.

## Rules

- Private projects appear without names, links or client details, in text and in pixels.
- No badges, logo grids, statistics cards or emoji.
- Every claim about a project can be checked in its repository.

## Credits

Arch, sea and olive branch are original Blender Cycles renders. iPhone screens are rendered from the apps' SwiftUI source, with product names replaced. Project images are captures of the live pages. Bodoni Moda is licensed under the SIL Open Font License.
