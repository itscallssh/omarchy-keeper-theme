# Keeper: design notes

## The story
One night in a lighthouse, told in eight plates, from the lamp being lit at dusk to the calm after the storm.

1. **Lighting Up**: blue hour on the headland, the lamp is lit and starts to turn.
2. **The Lens**: inside the lantern room, the Fresnel lens throws its light through the rain.
3. **The Stair**: the iron spiral up the tower, one storm lantern on the rail.
4. **The Watch**: the keeper's desk, the logbook, a hot mug, the storm at the porthole.
5. **The Storm**: a wave breaks on the rock, the beam holds through the spray.
6. **The Kettle**: the cottage kitchen, the stove glowing, the coat dripping on its peg.
7. **The Log**: brass compass, chart and the night written down.
8. **First Light**: morning, the sea is glass and the lamp is still on.

## Colour
The interface lives in the dark of the sea (cool slate surfaces), the text is the whitewash of the tower (a warm linen, never pure white) and the only strong colour is the lamp. Everything else is borrowed from the plates: sea glass, the blue hour sky, the headland grass, sea thrift flowers, the oak of the desk.

Border: one solid colour, Lamp Amber `#e8a95b` on the focused window, a quiet night-sea `rgba(2b3744aa)` on the rest. No gradient, no animation.

## Contrast (WCAG ratio)
| Name | Key | Hex | on background | on selection |
|---|---|---|---|---|
| Lamp Amber | `accent` | `#e8a95b` | 8.80 | 6.37 |
| Storm Glass | `selection` | `#26323f` | 1.38 | 1.00 |
| Sea Mist | `muted` | `#7d8b98` | 5.17 | 3.74 |
| Night Sea | `background` | `#11171e` | 1.00 | 1.38 |
| Deep Water | `dark_background` | `#0d1217` | 1.04 | 1.44 |
| Midnight Swell | `darker_background` | `#090d11` | 1.08 | 1.49 |
| Wet Slate | `lighter_background` | `#19212a` | 1.11 | 1.25 |
| Whitewash | `foreground` | `#e3d9c6` | 12.88 | 9.32 |
| Sailcloth | `dark_foreground` | `#b3a994` | 7.74 | 5.60 |
| Linen | `light_foreground` | `#ede4d3` | 14.28 | 10.33 |
| First Light | `bright_foreground` | `#faf3e6` | 16.33 | 11.82 |
| Signal Red | `red` | `#e5806e` | 6.56 | 4.75 |
| Lamp Oil | `yellow` | `#ecc67e` | 11.11 | 8.04 |
| Stove Ember | `orange` | `#e7975f` | 7.72 | 5.58 |
| Headland Grass | `green` | `#a9c48f` | 9.42 | 6.82 |
| Sea Glass | `cyan` | `#7fc8bf` | 9.37 | 6.78 |
| Blue Hour | `blue` | `#89abd3` | 7.58 | 5.48 |
| Sea Thrift | `magenta` | `#d39dbb` | 7.99 | 5.78 |
| Oak Desk | `brown` | `#a57b55` | 4.78 | 3.46 |
| Bright Red | `bright_red` | `#f2a193` | 8.84 | 6.39 |
| Bright Yellow | `bright_yellow` | `#f6dba3` | 13.37 | 9.67 |
| Bright Green | `bright_green` | `#c4d9ad` | 11.91 | 8.62 |
| Bright Cyan | `bright_cyan` | `#a3dcd4` | 11.80 | 8.54 |
| Bright Blue | `bright_blue` | `#aec7e6` | 10.40 | 7.52 |
| Bright Magenta | `bright_magenta` | `#e5bcd3` | 10.70 | 7.74 |

All text colours pass AA (4.5) on the background; Oak Desk `brown` is for decoration only.

## Motion
Five loops and two intros, 3840x2160 at 30 fps, H.264 bt709, seamless.
- Lighting Up: intro lights the lamp at dusk and the beam reaches out; the loop turns the light, mist crosses the sea, smoke from the cottage.
- The Lens: three slow flashes per loop, rain on the glass.
- The Watch: intro brings the room up from the dark with the lamp; the loop flickers the flame, rain and a passing beam in the porthole, steam from the mug.
- The Storm: rain in two depths, the beam turning, one lightning strike in the clouds.
- The Kettle: fire and candle flicker, kettle steam, rain on the window.
