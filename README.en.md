# ChatGPT-6.3 Astra | 1,000 Video Projects & Bilingual Prompts

[![简体中文](chinese.svg)](README.md)

[Find a project](INDEX.en.md) · [Browse 10 volumes](#volumes) · [How to use the prompts](#how-to) · [Copy an example](#try-it)

Want to melt a gummy bear from the feet up, or build a 3D editor that lets you change the angle of a tree branch? Explore **1,000 video projects from 815 creators**. Each entry pairs its cover and original X post with a detailed Chinese reference prompt and an English version.

**Start with three steps.**

1. Search the [index](INDEX.en.md) for a title or creator. Open a title to reach the card. The cover and creator name take you to the original X post.
2. Select **Expand reference prompt** below the cover. For video, start with Creative brief, Opening frame, Action and timing, and Framing. For a working project, see the [coding example](#build-it).
3. Paste those sections into your tool. Change the subject, duration and aspect ratio. To try one now, [copy this six-second video prompt](#try-it).

> These prompts are original interpretations of the titles and covers. The storyboards, timing, palettes and production settings are suggestions. Check each linked post for any prompts or methods the creator shared.

<a name="volumes"></a>

## Browse by volume

| Volume | Range | Highlights |
|:--|:--|:--|
| 01 | [01–100](README.en.md#video-1) | [Sutro Baths Rebuilt in Blender](README.en.md#video-1) · [A Pelican Cycles Through Space](README.en.md#video-32) · [74 Sleds on a Snowy Mountain · Three.js](README.en.md#video-98) |
| 02 | [101–200](volumes/02.en.md#video-101) | [Gummy Bear Melt](volumes/02.en.md#video-101) · [Ink Dragon](volumes/02.en.md#video-116) · [Kinetic Sand Simulation](volumes/02.en.md#video-162) |
| 03 | [201–300](volumes/03.en.md#video-201) | [Three.js Sky Castle](volumes/03.en.md#video-212) · [3D Cyclist](volumes/03.en.md#video-230) · [Alpine Train Window](volumes/03.en.md#video-291) |
| 04 | [301–400](volumes/04.en.md#video-301) | [Black Hole Engine](volumes/04.en.md#video-305) · [Whale in a Scatterplot](volumes/04.en.md#video-361) · [Red-Black Trees](volumes/04.en.md#video-393) |
| 05 | [401–500](volumes/05.en.md#video-401) | [Song Dynasty Boat](volumes/05.en.md#video-402) · [Skateboard Hamster](volumes/05.en.md#video-407) · [Kowloon in Blender](volumes/05.en.md#video-471) |
| 06 | [501–600](volumes/06.en.md#video-501) | [Water Park Inside an Orange](volumes/06.en.md#video-503) · [Black Hole Lensing](volumes/06.en.md#video-564) · [Webb Unfolds Five Silver Sails](volumes/06.en.md#video-578) |
| 07 | [601–700](volumes/07.en.md#video-601) | [Flying Koi](volumes/07.en.md#video-618) · [Chongqing Rail in Blender](volumes/07.en.md#video-648) · [Musical Marble Run](volumes/07.en.md#video-667) |
| 08 | [701–800](volumes/08.en.md#video-701) | [Morning Light at Yuanmingyuan](volumes/08.en.md#video-729) · [A Universe of 161,000 Particles](volumes/08.en.md#video-755) · [Three.js Pit Stop](volumes/08.en.md#video-791) |
| 09 | [801–900](volumes/09.en.md#video-801) | [Great Pyramid](volumes/09.en.md#video-817) · [Seventy Trains on Five Lines](volumes/09.en.md#video-829) · [Reconstructing Dashuifa](volumes/09.en.md#video-856) |
| 10 | [901–1000](volumes/10.en.md#video-901) | [Library of Alexandria](volumes/10.en.md#video-926) · [Pelican in Twelve Styles](volumes/10.en.md#video-936) · [One Sunset, Thirteen Worlds](volumes/10.en.md#video-986) |

<a name="how-to"></a>

## How to use the prompts

<a name="try-it"></a>

### Try a complete short prompt

The reference storyboard for [project 101, Gummy Bear Melt](volumes/02.en.md#video-101) runs for 15 seconds in 4:5. This adaptation uses **six seconds, a vertical 9:16 frame and one locked camera**. Paste the entire block into a text-to-video tool. No image is required.

```text
Make a six-second vertical video in 9:16 with one locked macro shot.
A translucent gummy bear stands in the middle of a white porcelain plate.
Its ears are yellow, its body orange and its feet bright red.
Soft light comes from the upper left. Show the whole bear with space below for syrup to spread.
0–1 s: Hold the bear upright and still. Light shines through both ears.
1–4 s: The red feet soften first. Syrup slowly pools on the plate as the body sinks.
4–6 s: The bear settles into a seated pose. The ears bend outward last. Hold for the final half second.
Keep one bear with consistent facial features. No cuts, captions or sudden disappearance.
```

**Changing the subject?** For strawberry ice cream, change “red feet” to “the bottom edge of the scoop” and “ears bend outward” to “the strawberry on top slowly tilts.” Keep the shot locked for the first test so you can judge the melting sequence.

### Choose a workflow

| Goal | What to have ready | What to take from the card |
|:--|:--|:--|
| Text to video | A subject, action, duration and aspect ratio | Start with one shot. Describe the opening image, action and ending. Refine lighting, material and sound on a second pass. |
| Image to video | Your own image or one you have permission to use | Upload it as a reference or first frame. Specify what stays still, what moves first and whether the camera moves. |
| A sequence of shots | Full prompt and target duration | Give the prompt to a writing assistant with the template below. Generate one shot at a time, preserving character design and light direction. |
| Code or a 3D project | A coding assistant and a target runtime | Start with Production and Technique or Specific checks. Specify deliverables, controls and acceptance tests. |

**When using an image**, check whether the tool uses it as an exact first frame or as a guide to style and composition. Continue from the pose in a first frame. For a style reference, describe the opening pose separately. An X link alone may not give the tool access to the video. Match any duration and aspect ratio settings to your prompt. If the tool does not support sound, save the audio notes for editing.

### Turn a full prompt into a shot list

Expand a card and copy everything from Creative brief through the final review section. Replace the bracketed parts below, then paste the card text after the template.

```text
Adapt the reference prompt below into a [12-second, vertical 9:16] storyboard.
Change the subject to [the blue ceramic bird in my uploaded image].
Keep [a locked camera and soft side light]. Remove actions, props and timings tied to the old subject.
Write [3] shots with one main action each. Their durations must add up to the target duration.
List the design, setting and lighting that stay constant throughout the sequence.
For each shot give the opening frame, action, camera direction and ending frame in chronological order.
Then write a standalone video prompt for each shot and explain how consecutive frames connect.
```

Frame counts belong to a specific version. Six seconds at 24 fps gives 144 frames. If your tool accepts seconds only, use time ranges like the example above and remove the old frame counts. To connect shots, try the previous shot’s last frame as the next image reference and check subject placement before continuing.

<a name="build-it"></a>

### Ask for a working project

For [project 66, Procedural Tree Editor](#video-66), send the following to an assistant that can write and run code. Add the composition and material notes from the card when you are ready to refine the visuals.

```text
Build a Three.js tree editor for desktop browsers. Deliver source files, dependencies and startup commands.
Show a tree in the center, with sliders for branch angle and canopy density on the right.
Support orbit and zoom. Fix the random seed.
Move the angle from 25° to 45° and back. Keep the trunk in place and restore the initial tree shape.
Support undo after a density change. Export JSON and restore the seed and both slider values on reload.
Get the controls working before refining bark and leaves.
Run these checks and report what passed and what remains unverified.
```

**Don’t want to start from an empty folder?** Describe a scene in [MANI Engine](https://maniengine.com/Engine/vibe-coding), then select an object to change its position, material or light, and share the result with a link. The free plan includes 3,000 credits at sign-up. For animated characters, try [blending walk, run and attack in three.js](https://maniengine.com/threejsworld/technique/character-animation/) and copy the code. (MANI Engine is made by the team behind this list.)

**Give the image a pass/fail test.** In [project 9, Neon Highway](#video-9), the blue trails should glow while the red turn signs stay legible. Raise the strength in the [bloom comparison on Three.js Space](https://threejs.space/technique/post-processing/#ft-lab), then click **Show original** to see which details disappear. Use the [selective bloom example](https://threejs.space/work/ex-edu-d3952eca752923cd7c) to refine the prompt.

> Freeze the frame just before the bend. Render it twice, with bloom on and off. Only the blue trails and yellow roadside lights should cast a halo. I should be able to tell which way the red arrow points in both frames.

### Revise the first result

| Problem | Try adding this instruction |
|:--|:--|
| The subject drifts or changes color | Keep one bear with the same face and yellow, orange and red palette. Only the feet and ears may deform on cue. |
| The key action goes by too fast | Extend the melt through second five, remove the camera push and reserve the final second for settling. |
| Two shots do not match | Start in the previous ending pose. Keep the subject centered and the main light above left. |
| You received a video of an editor but cannot interact with it | Deliver a runnable source project with steps to test the sliders, undo and reload. |

Change one thing per pass and keep the previous version for comparison. If the collection helps, give it a **Star** ⭐

[Browse all volumes](#volumes) · [Open the index](INDEX.en.md) · [Start with project 1](#video-1)

---

**Volume 1**　·　[101–200 →](volumes/02.en.md)

[01 – 20](#set-1)　·　[21 – 40](#set-21)　·　[41 – 60](#set-41)　·　[61 – 80](#set-61)　·　[81 – 100](#set-81)

<a name="set-1"></a>

<a name="video-1"></a>

## 01 · Sutro Baths Rebuilt in Blender

This Blender reconstruction of the Sutro Baths puts the viewpoint just above the water. A long wall of sunlit glass leads the eye toward a distant tower, with cold blue surf breaking against the building below.

[@sharifshameem · View original post on X ↗](https://x.com/sharifshameem/status/2131470229683548483)

[<img src="covers/2131470229683548483.webp" alt="Sutro Baths Rebuilt in Blender" width="720">](https://x.com/sharifshameem/status/2131470229683548483)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “Sutro Baths Rebuilt in Blender”. Introduce wet stone footings first, then show the spatial relationship with the distant tower. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Establish the broad silhouette with the distant tower. Set wet stone footings against a clear tonal boundary. Allow a small local movement against still reference points. Confine gold reflected in the glazed bays to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. A wave strikes the footings and foam recedes along the shore. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Hide the lower stones in spray, then reveal a dark tide mark and drops falling from a projecting joint.

**Framing**　Use the distant tower as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare wet stone footings before and after the change.

**Production**　Block out the space in gray at three depths. Establish scale with a recurring feature and check the spacing in perspective. Read the silhouette at thumbnail size before adding wear and seams. Vary roughness slightly across broad surfaces and allow neighboring structures to cast shadows on each other. Reflections must belong to the environment and backlit faces must retain thickness. Export before and after frames for comparison.

**Specific checks**　Narrow the bays in perspective and show the second row of supports through the glass. Treat uncertain period details as interpretation.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep gold reflected in the glazed bays distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Build an audible pulse around sand hissing after a wave breaks on rock. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Show the consequence clearly. The gleam in the last pane narrows as the water drains. Reduce secondary movement to one relevant detail and check orientation against the original view of the distant tower. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-2"></a>

## 02 · A Clockwork World · Concept Film

A monumental clockwork structure fills the frame. A radial dial dominates the front, fine markings cover the side, and heavy columns anchor the corners. Strips of light pick out the layers of metalwork.

[@davis7 · View original post on X ↗](https://x.com/davis7/status/2131482130106773628)

[<img src="covers/2131482130106773628.webp" alt="A Clockwork World · Concept Film" width="720">](https://x.com/davis7/status/2131482130106773628)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “A Clockwork World · Concept Film”. Begin with a question of scale. Show engraved brass marks on the dial without fully revealing the surroundings. Introduce the four corner posts so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give engraved brass marks on the dial a brief introduction with just two or three directional lines around it. Reveal the four corner posts on a second layer and keep its location consistent. Bring in amber strips recessed in the housing last so attention moves through the composition in three clear steps.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. A lever drops and gears engage in sequence to advance the dial one notch. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Let a slit flash at twelve o’clock and narrow the light behind the next metal shutter.

**Framing**　Guide attention from engraved brass marks on the dial toward the four corner posts along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Map parent links, axes, travel and stops. Give the driving motion a visible cause and transfer displacement through the connected parts. Keep rigid shells constant in size while allowing cables and hanging pieces to lag. Slow into contact before applying load and leave slight play on return. Review the most complex motion in slow playback for intersections, gaps and unsupported rotation. Export before and after frames for comparison.

**Specific checks**　Turn the small gear faster than the large one, reverse direction across external meshes and print the scale on the fixed casing.

**Light and contrast**　Use amber strips recessed in the housing as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath a pawl clicking into a notch. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. The pointer settles on the next mark and the smaller gears coast to rest. Bring back amber strips recessed in the housing as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-3"></a>

## 03 · London’s Crystal Palace in Blender

The Crystal Palace is seen from its gardens in this Blender reconstruction. Fountains and statues give a sense of the central arch’s height. Through the glass, a fine metal frame continues into the long galleries on either side.

[@Dimillian · View original post on X ↗](https://x.com/Dimillian/status/2131468152685121921)

[<img src="covers/2131468152685121921.webp" alt="London’s Crystal Palace in Blender" width="720">](https://x.com/Dimillian/status/2131468152685121921)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:302 landscape short for “London’s Crystal Palace in Blender”. Show the crucial detail before the action and reserve the consequence for the ending. Use sunlight through narrow panes twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Establish the broad silhouette with the central arch of the Crystal Palace. Set carvings on the fountain rim against a clear tonal boundary. Allow a small local movement against still reference points. Confine sunlight through narrow panes to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. Wind pushes spray right to expose successive iron columns behind the entrance. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Reveal indistinct figures through the spray before resolving visitors entering the hall and a carriage outside.

**Framing**　Let the action motivate framing. Observe carvings on the fountain rim steadily until movement warrants a change. Give extra lead room and reduce reframing around the central arch of the Crystal Palace. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Block out the space in gray at three depths. Establish scale with a recurring feature and check the spacing in perspective. Read the silhouette at thumbnail size before adding wear and seams. Vary roughness slightly across broad surfaces and allow neighboring structures to cast shadows on each other. Reflections must belong to the environment and backlit faces must retain thickness.

**Specific checks**　Repeat iron bays through the vault, keep the statues to scale and preserve transparency through the hall.

**Light and contrast**　Use sunlight through narrow panes as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Use droplets echoing inside a stone basin as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. The arch reforms in the pool reflection. Echo the initial view of carvings on the fountain rim while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-4"></a>

## 04 · A Car in Close-Up

A tight crop puts the headlights, grille and wheel arch of a blue car in one frame. Curved reflections trace the contours of the hood, while the round lamps stand out against the dark surroundings.

[@skirano · View original post on X ↗](https://x.com/skirano/status/2131468244158726622)

[<img src="covers/2131468244158726622.webp" alt="A Car in Close-Up" width="720">](https://x.com/skirano/status/2131468244158726622)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “A Car in Close-Up”. Set the viewer where they can read the inner rings of the blue car’s headlamps, using the gap over the front tire for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Establish the broad silhouette with the gap over the front tire. Set the inner rings of the blue car’s headlamps against a clear tonal boundary. Allow a small local movement against still reference points. Confine a softbox reflection across the hood to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. A strip light sweeps onto the fender and reveals three creases in turn. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Track around the first lamp and align a white paint reflection with the next lens across a thin black trim strip.

**Framing**　Find a composition that holds both the inner rings of the blue car’s headlamps and the gap over the front tire before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Choose a macro distance that resolves the material and check the silhouette in monochrome. Use a narrow soft source to describe curvature and a dark flag opposite it to control white edges. Bind tiny scratches, fibers or relief to the moving surface. Make one focus pull between two meaningful planes with a natural depth transition. Preserve color and texture even in the brightest region. Export before and after frames for comparison.

**Specific checks**　Separate clear lenses, chrome rings and blue paint. Show the reflector bowl through the lens.

**Light and contrast**　Use a softbox reflection across the hood as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Use a relay clicking shut as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. The reflection leaves the arch and a glint remains in the lens. Reduce secondary movement to one relevant detail and check orientation against the original view of the gap over the front tire. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-5"></a>

## 05 · Slopwater · Into the Deep

A glowing jellyfish floats above a dark reef in Slopwater. The turquoise mesh of its bell reveals orange structures inside. Long tentacles reach almost to the coral, making the distance to the seabed easy to judge.

[@theo · View original post on X ↗](https://x.com/theo/status/2131472985521607127)

[<img src="covers/2131472985521607127.webp" alt="Slopwater · Into the Deep" width="720">](https://x.com/theo/status/2131472985521607127)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “Slopwater · Into the Deep”. Show the crucial detail before the action and reserve the consequence for the ending. Use cyan light spreading along radial veins twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Establish the broad silhouette with orange coral on the seabed. Set the translucent rim of a jellyfish against a clear tonal boundary. Allow a small local movement against still reference points. Confine cyan light spreading along radial veins to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. The bell contracts to push water downward and the tentacles curl a beat later. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Bring a shrimp from behind the bell and turn it beside a tentacle to establish scale.

**Framing**　Find a composition that holds both the translucent rim of a jellyfish and orange coral on the seabed before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise.

**Specific checks**　Keep orange tissue visible through the bell and let long tentacles retain their curves briefly after the current turns.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with cyan light spreading along radial veins and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath a low pulse of moving water. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. The jellyfish floats up and the last tentacle passes over the coral. Reduce secondary movement to one relevant detail and check orientation against the original view of orange coral on the seabed. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-6"></a>

## 06 · Along the River During Qingming Festival

This interpretation of Along the River During the Qingming Festival brings the waterfront close. A wooden boat sits beside a low bridge, with houses beyond the bank. Planks, reflections and tufts of grass give the scene a human scale.

[@Khazix0918 · View original post on X ↗](https://x.com/Khazix0918/status/2131535183144996911)

[<img src="covers/2131535183144996911.webp" alt="Along the River During Qingming Festival" width="720">](https://x.com/Khazix0918/status/2131535183144996911)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “Along the River During Qingming Festival”. Introduce weathered grain on the bow first, then show the spatial relationship with the low arched bridge. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Establish the broad silhouette with the low arched bridge. Set weathered grain on the bow against a clear tonal boundary. Allow a small local movement against still reference points. Confine rippling light beneath the arch to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. A boatman plants a pole and the skiff glides beneath the bridge. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Carry a basket over the bridge so its reflection appears first and is divided by the bow.

**Framing**　Find a composition that holds both weathered grain on the bow and the low arched bridge before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise. Export before and after frames for comparison.

**Specific checks**　Space shore activity like episodes in a handscroll, lower the pole beneath the bridge and omit modern vehicles and light boxes.

**Light and contrast**　Use rippling light beneath the arch as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath bamboo scraping the gunwale. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. The stern clears the shadow as a porter emerges from behind a willow. Bring back rippling light beneath the arch as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-7"></a>

## 07 · Coastline GT · McLaren P1

Coastline GT presents the McLaren P1 on a seaside car selection screen. A pink sunset silhouettes palms and sailboats behind the car. Performance figures and paint options sit on the left, with a race button at the lower right.

[@LuminaBench · View original post on X ↗](https://x.com/LuminaBench/status/2131497875796533381)

[<img src="covers/2131497875796533381.webp" alt="Coastline GT · McLaren P1" width="720">](https://x.com/LuminaBench/status/2131497875796533381)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:509 landscape moving-image piece titled “Coastline GT · McLaren P1”. Introduce paint swatches for the McLaren P1 first, then show the spatial relationship with sailboats on the horizon. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Give paint swatches for the McLaren P1 a brief introduction with just two or three directional lines around it. Reveal sailboats on the horizon on a second layer and keep its location consistent. Bring in a magenta reflection in the side intake last so attention moves through the composition in three clear steps.

**Action and timing**　Allow a moment of anticipation before the action. Selecting orange turns the platform a quarter turn and the spokes cast moving shadows. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Frame the wheel over the swatches, preview cool colors on hover and commit orange only on click.

**Framing**　Show a complete run with paint swatches for the McLaren P1 and sailboats on the horizon in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build working controls before recording the workflow. Bind selection, values and preview to one state and give feedback beside the control being used. Change one thing at a time with room to compare before and after. Typeset labels in the interface and verify glyphs and units. Distinguish selected and hover states. Empty clicks must leave the state alone. Repeat from the initial state and verify the same inputs give the same result.

**Specific checks**　Keep the low body and side intake proportions. Recolor paint alone, preserving tire, glass and water materials.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a magenta reflection in the side intake and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use a selector dial snapping into place as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Move from action into aftermath. The race button is pressed and the view settles behind the same car. Bring back a magenta reflection in the side intake as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-8"></a>

## 08 · 64 KiB of ARM Assembly

This ARM assembly animation fits into 64 KiB. Rows of black curves rise and dip like mountain ridges against an off-white sky. A red sun and a single red contour separate the overlapping hills.

[@0x00B1 · View original post on X ↗](https://x.com/0x00B1/status/2131492760255369600)

[<img src="covers/2131492760255369600.webp" alt="64 KiB of ARM Assembly" width="720">](https://x.com/0x00B1/status/2131492760255369600)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “64 KiB of ARM Assembly”. Show the crucial detail before the action and reserve the consequence for the ending. Use the point where the red curve crosses a peak twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give narrow gaps in the black contours a brief introduction with just two or three directional lines around it. Reveal a red sun behind the ridge on a second layer and keep its location consistent. Bring in the point where the red curve crosses a peak last so attention moves through the composition in three clear steps.

**Action and timing**　Prepare the main event with an explicit cue. A sine wave travels right across the lines and lifts each peak in turn. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Keep red tied to one sampled curve, with continuous portions emerging from behind nearer black ridges.

**Framing**　Show a complete run with narrow gaps in the black contours and a red sun behind the ridge in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Start with a minimal working program and verify behavior on sparse shapes before increasing sample density. Separate time, position and color. Drive animation by elapsed time so different refresh rates preserve the period. Favor equations and seeded sequences, keeping thin lines continuous when scaled. If the title gives a byte budget, build and measure the final file, list included assets and report any overrun. Treat an unmeasured size as a target.

**Specific checks**　Plan the drawing loop for ARM with a 65,536-byte ceiling and state the platform and executable accounting method.

**Light and contrast**　Use the point where the red curve crosses a peak as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around a short electronic tone rising with the crest. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　The red line returns to its starting phase for a seamless loop. Align start and end phases and compare positions and velocities three frames either side of the seam. Run three cycles with no repeated frame or jump in speed. Retain the point where the red curve crosses a peak as a reference for the next change.

</details>

<a name="video-9"></a>

## 09 · Neon Highway · Three.js

The camera follows a rider along an elevated Three.js track between towers. Blue trails streak toward the viewer as yellow edge lights converge in the distance. A sequence of red arrows signals the approaching bend.

[@Avenoxai · View original post on X ↗](https://x.com/Avenoxai/status/2131502600424149452)

[<img src="covers/2131502600424149452.webp" alt="Neon Highway · Three.js" width="720">](https://x.com/Avenoxai/status/2131502600424149452)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “Neon Highway · Three.js”. Introduce twin blue trails under luminous skates first, then show the spatial relationship with red turn signs between towers. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Locate twin blue trails under luminous skates in the first frame and leave roughly one subject width of breathing room. Place red turn signs between towers across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal yellow lights along the verge.

**Action and timing**　Prepare the main event with an explicit cue. The skater crouches toward the apex and accelerates away from the inside line. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　At the second sign extend both arms and lead the exit with the shoulders before hips and feet.

**Framing**　Show a complete run with twin blue trails under luminous skates and red turn signs between towers in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Use a continuous route and derive heading and speed from distance traveled. Show the approach, shift weight inward through the bend and straighten gradually. Conform contacts to the surface and compute wheel rotation from travel and diameter where applicable. Give the chase camera slight lag without losing the road. Derive speed, trails and timing from one simulation and clear the previous run on reset.

**Specific checks**　Emit blue trails only from past skate positions. Fix arrows outside the bend independently of the rider.

**Light and contrast**　Use yellow lights along the verge as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath skates humming over pavement seams. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. The rider straightens and the trails run parallel down the next straight. Bring back yellow lights along the verge as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-10"></a>

## 10 · Dark Fantasy RPG · Three.js

In this Three.js fantasy RPG, a cloaked figure faces a towering castle. Braziers light the steps and amber windows glow high above. A patch of blue light draws the eye along the route to the entrance.

[@TokenGremlin · View original post on X ↗](https://x.com/TokenGremlin/status/2131539183445446770)

[<img src="covers/2131539183445446770.webp" alt="Dark Fantasy RPG · Three.js" width="720">](https://x.com/TokenGremlin/status/2131539183445446770)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “Dark Fantasy RPG · Three.js”. Show the crucial detail before the action and reserve the consequence for the ending. Use blue runes on the steps twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Locate gold thread on a cloak hem in the first frame and leave roughly one subject width of breathing room. Place the rose window over the castle gate across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal blue runes on the steps.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. A traveler passes twin braziers and lights a floor tile that turns a ring on the gate. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Run light from the sinking tile along floor seams to the stairs and up the door frame to the ring.

**Framing**　Show a complete run with gold thread on a cloak hem and the rose window over the castle gate in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored. Export before and after frames for comparison.

**Specific checks**　Light only the occupied slab, gather the cloak at the steps and finish the ring turn before opening the gate.

**Light and contrast**　Use blue runes on the steps as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Use chains drawing a stone gate open as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. Dawn leaks through the gap as the traveler stops at the threshold. Reduce secondary movement to one relevant detail and check orientation against the original view of the rose window over the castle gate. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-11"></a>

## 11 · Industrial Outpost · FPS Demo

An industrial outpost rises from the water in this first-person demo. Gantries, huge dishes and connecting walkways emerge from the rain. Warm lights along the railings make the paths readable in the gloom.

[@RezAIT00 · View original post on X ↗](https://x.com/RezAIT00/status/2131490871396663501)

[<img src="covers/2131490871396663501.webp" alt="Industrial Outpost · FPS Demo" width="720">](https://x.com/RezAIT00/status/2131490871396663501)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “Industrial Outpost · FPS Demo”. Show the crucial detail before the action and reserve the consequence for the ending. Use amber guide lights in fog twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give raindrops on the walkway rail and the outpost dish antenna separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, amber guide lights in fog, through the order in which the three become apparent.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. An inspector crosses the wet deck and restores power so the dish turns toward the sea. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Glimpse water hitting a pier at the bend and show rail runoff collecting on the deck below.

**Framing**　Show a complete run with raindrops on the walkway rail and the outpost dish antenna in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Use an unarmed inspection viewpoint with power restoration as the goal. Let the walkway respond to steps while shore bases stay stable.

**Light and contrast**　Use amber guide lights in fog as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around rain resonating on hollow metal decking. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. Lights along the next passage reveal a moored boat. Echo the initial view of raindrops on the walkway rail while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-12"></a>

## 12 · The Cat and the Water Glass

A gray cat and a glass at the edge of a table set up a small domestic drama. The close-up catches reflections in the cat’s eyes, forward-pointing whiskers and pricked ears. Its next move is left to the imagination.

[@gabrielchua · View original post on X ↗](https://x.com/gabrielchua/status/2131479019971555620)

[<img src="covers/2131479019971555620.webp" alt="The Cat and the Water Glass" width="720">](https://x.com/gabrielchua/status/2131479019971555620)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “The Cat and the Water Glass”. Show the crucial detail before the action and reserve the consequence for the ending. Use a caustic beneath the glass twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Establish the broad silhouette with a half-full glass near the table edge. Set a gray cat’s forward whiskers against a clear tonal boundary. Allow a small local movement against still reference points. Confine a caustic beneath the glass to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. The cat taps the glass and retracts its paw as water laps the rim. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Turn the ears and pause the nose near the rim before reaching. Keep the gaze on the water after withdrawal.

**Framing**　Guide attention from a gray cat’s forward whiskers toward a half-full glass near the table edge along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Pose preparation, the action peak and release so the intent reads in silhouette. Lead with a glance or small weight shift, then carry the movement into limbs and accessories. Maintain proportions, features, wardrobe and palette. Lock contacts and transfer weight through supports. Delay the return of flexible parts and leave just breathing or a blink at rest. Save expression changes for meaningful instants.

**Specific checks**　Keep the glass safely on the table. Shift it less than a centimeter and show at least two sloshes.

**Light and contrast**　Use a caustic beneath the glass as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Use a claw ticking against glass as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. The glass steadies and the cat looks away to yawn. Echo the initial view of a gray cat’s forward whiskers while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-13"></a>

## 13 · Little Wing · Guitar Annotations

Little Wing pairs performance footage with a guitar guide. One side shows the player, while the other lists string pitches for half-step-down tuning. Symbols distinguish an attack, a held note and the note coming next.

[@gakonst · View original post on X ↗](https://x.com/gakonst/status/2131513729556815971)

[<img src="covers/2131513729556815971.webp" alt="Little Wing · Guitar Annotations" width="720">](https://x.com/gakonst/status/2131513729556815971)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Little Wing · Guitar Annotations”. Begin with a question of scale. Show a guitarist’s fretting fingertips without fully revealing the surroundings. Introduce six tuning labels on the right so the relative sizes, directions and distances supply the answer.

**Opening frame**　Establish the broad silhouette with six tuning labels on the right. Set a guitarist’s fretting fingertips against a clear tonal boundary. Allow a small local movement against still reference points. Confine a gold position marker on the neck to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Use an original recorded exercise in half-step-down tuning to mark a pick stroke, sustain and shift. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Hold the previous marker on the same string for half a beat to show the shift in frets.

**Framing**　Show a complete run with a guitarist’s fretting fingertips and six tuning labels on the right in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Label the strings low to high E♭, A♭, D♭, G♭, B♭, E♭ and write a fresh practice melody.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a gold position marker on the neck distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath fingers sliding between positions. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. The final note fades and the labels return to open-string pitches. Reduce secondary movement to one relevant detail and check orientation against the original view of six tuning labels on the right. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-14"></a>

## 14 · Stormbound City · Zombie Survival

In this survival game, zombies approach between cars on a rain-soaked street. A burning vehicle lights the wet pavement. The distant clock tower, hotel sign and wave counter give the player a sense of place and urgency.

[@TokenGremlin · View original post on X ↗](https://x.com/TokenGremlin/status/2131546330287784256)

[<img src="covers/2131546330287784256.webp" alt="Stormbound City · Zombie Survival" width="720">](https://x.com/TokenGremlin/status/2131546330287784256)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “Stormbound City · Zombie Survival”. Set the viewer where they can read a hotel sign reflected in a puddle, using the clock tower down the street for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give a hotel sign reflected in a puddle and the clock tower down the street separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, amber light beside a stranded car, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. A survivor slips between parked cars and turns toward the lit hotel on seeing silhouettes. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Swing an empty sign aside at the corner to reveal the hotel awning.

**Framing**　Show a complete run with a hotel sign reflected in a puddle and the clock tower down the street in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Focus play on navigation and shelter. Use silhouettes for distance and reflect the actual hotel doorway in the puddle.

**Light and contrast**　Use amber light beside a stranded car as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around shoes slapping through puddles. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. Glass doors close while shadows linger at the corner. Echo the initial view of a hotel sign reflected in a puddle while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-15"></a>

## 15 · Open City · Blender and Three.js

This city built with Blender and Three.js is explored on foot. Cars and pedestrians share a palm-lined waterfront street in the late sunlight. A small map shows how the road fits into the surrounding neighborhood.

[@kimmonismus · View original post on X ↗](https://x.com/kimmonismus/status/2131522912675156443)

[<img src="covers/2131522912675156443.webp" alt="Open City · Blender and Three.js" width="720">](https://x.com/kimmonismus/status/2131522912675156443)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “Open City · Blender and Three.js”. Set the viewer where they can read the mirror of a turquoise car, using the coast beyond the palms for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give the mirror of a turquoise car and the coast beyond the palms separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, long palm shadows across the crossing, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. The walker waits for traffic and crosses as the map arrow turns with the player. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Slow for two steps at the curb as a cyclist passes and a boat appears between two palms.

**Framing**　Show a complete run with the mirror of a turquoise car and the coast beyond the palms in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Preserve curb height on Blender export and use one car to check character and street scale in Three.js.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep long palm shadows across the crossing distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath a pedestrian crossing chime. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. An alley between shops opens onto the coast. Echo the initial view of the mirror of a turquoise car while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-16"></a>

## 16 · Paris Métro · Live Simulation

A live simulation of the Paris Métro focuses on a familiar station detail. White tiles curve up toward a round clock hanging over the platform. Looking up at the time puts the viewer in the position of a waiting passenger.

[@Dimillian · View original post on X ↗](https://x.com/Dimillian/status/2131480908460957867)

[<img src="covers/2131480908460957867.webp" alt="Paris Métro · Live Simulation" width="720">](https://x.com/Dimillian/status/2131480908460957867)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:338 landscape short for “Paris Métro · Live Simulation”. Show the crucial detail before the action and reserve the consequence for the ending. Use window reflections on white tiles twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Establish the broad silhouette with the curved tunnel entrance. Set the platform clock’s second hand against a clear tonal boundary. Allow a small local movement against still reference points. Confine window reflections on white tiles to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. A simulated timetable drives the countdown as a train slows to align its doors with platform markers. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Move a band of light across the tiles before train entry and open doors only on the platform side.

**Framing**　Show a complete run with the platform clock’s second hand and the curved tunnel entrance in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　List simulated objects and their changing states, then advance them on a single clock. Keep stable identities through crossings, occlusion and offscreen time. Pick a visible quantity to track and synchronize its reading with motion. Pause positions and time together and resume from that point. Repeat twice to verify key moments and identify illustrative data as simulated rather than measured.

**Specific checks**　Drive clock and board from one timetable, hold doors until stationary and label simulated data.

**Light and contrast**　Use window reflections on white tiles as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around air rushing along the platform. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. The hand crosses twelve and the doors open as the next countdown begins. Bring back window reflections on white tiles as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-17"></a>

## 17 · A Voxel World in One Prompt

A single prompt produced this voxel world. A river winds past a red-roofed cottage between trees, flower beds and hills. A pickaxe at the right and a row of tools and materials below frame the landscape from the player’s perspective.

[@Angaisb_ · View original post on X ↗](https://x.com/Angaisb_/status/2131488533055463558)

[<img src="covers/2131488533055463558.webp" alt="A Voxel World in One Prompt" width="720">](https://x.com/Angaisb_/status/2131488533055463558)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “A Voxel World in One Prompt”. Begin with a question of scale. Show a selected wooden block in the toolbar without fully revealing the surroundings. Introduce the red-roofed cottage across the river so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give a selected wooden block in the toolbar a brief introduction with just two or three directional lines around it. Reveal the red-roofed cottage across the river on a second layer and keep its location consistent. Bring in square highlights on water last so attention moves through the composition in three clear steps.

**Action and timing**　Show the central changes in their causal order. The player lays three planks across a narrow inlet as the inventory decreases. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Send a blocky fish underneath the second plank as each new section extends the bridge shadow.

**Framing**　Show a complete run with a selected wooden block in the toolbar and the red-roofed cottage across the river in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Seed generation from one original sentence. Keep water below the turf and give the new bridge continuous collision.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with square highlights on water and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Build an audible pulse around wood clicking into a grid cell. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Show the consequence clearly. The player steps onto the bridge and sees a path through flowers. Reduce secondary movement to one relevant detail and check orientation against the original view of the red-roofed cottage across the river. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-18"></a>

## 18 · Piano Score in Motion

A moving staff spans the bottom of a dimly lit hall, with the piece and performer credited above. Closely spaced runs give way to more open passages, making the phrasing visible as the score moves with the performance.

[@0xfflock · View original post on X ↗](https://x.com/0xfflock/status/2131480775543644203)

[<img src="covers/2131480775543644203.webp" alt="Piano Score in Motion" width="720">](https://x.com/0xfflock/status/2131480775543644203)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “Piano Score in Motion”. Show the crucial detail before the action and reserve the consequence for the ending. Use a thin cursor on the score twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give the treble clef at the staff entrance and tall windows across the hall separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, a thin cursor on the score, through the order in which the three become apparent.

**Action and timing**　Allow a moment of anticipation before the action. An original piano phrase sends eighth notes past the cursor before a note held for two beats. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Use subtle bass markings and filled melody heads, aligning simultaneous attacks vertically.

**Framing**　Show a complete run with the treble clef at the staff entrance and tall windows across the hall in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Cross the cursor at note onset. Anchor clef and meter and keep staff lines straight.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a thin cursor on the score and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath wooden resonance after a hammer strikes. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. The resonance fades when a rest reaches the cursor. Reduce secondary movement to one relevant detail and check orientation against the original view of tall windows across the hall. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-19"></a>

## 19 · 181 Shots · A Music Video

This music video brings together 181 shots. The cover singles out a quiet moment as a figure in a forest closes his eyes to play an ocarina. A short musical phrase appears beside him.

[@banteg · View original post on X ↗](https://x.com/banteg/status/2131497583852061153)

[<img src="covers/2131497583852061153.webp" alt="181 Shots · A Music Video" width="720">](https://x.com/banteg/status/2131497583852061153)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “181 Shots · A Music Video”. Show the crucial detail before the action and reserve the consequence for the ending. Use floating golden notes twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give an original forest musician’s ocarina a brief introduction with just two or three directional lines around it. Reveal a ladder beside a treehouse on a second layer and keep its location consistent. Bring in floating golden notes last so attention moves through the composition in three clear steps.

**Action and timing**　Plan 181 numbered shots for an original score and intercut playing, running through trees and lake reflections. Use the visual cues above to time each change in composition. Preserve direction at section boundaries with space for the next focus. Check adjacent poses for a clear cause and result on the timeline.

**Detail**　Match a finger hole to a round sun patch and then a lake ripple, keeping their centers close.

**Framing**　Find a composition that holds both an original forest musician’s ocarina and a ladder beside a treehouse before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Assign 30, 40, 50, 40 and 21 shots to five sections and record beat ranges and matching actions.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with floating golden notes and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use a breath before the first note as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. Return to the ocarina in the last shot as the player releases the holes and exhales. Echo the initial view of an original forest musician’s ocarina while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-20"></a>

## 20 · Zhuangzi · Free and Easy Wandering

This 3D interpretation of Zhuangzi’s Free and Easy Wandering shows just one eye of a vast creature. A golden rim emerges from deep blue darkness. With the eye filling most of the frame, the creature’s full size is left to the viewer.

[@lanshu · View original post on X ↗](https://x.com/lanshu/status/2131498828822085869)

[<img src="covers/2131498828822085869.webp" alt="Zhuangzi · Free and Easy Wandering" width="720">](https://x.com/lanshu/status/2131498828822085869)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:300 landscape sequence based on “Zhuangzi · Free and Easy Wandering”. Set the viewer where they can read gold veins around the giant fish’s pupil, using clouds over the sea for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Establish the broad silhouette with clouds over the sea. Set gold veins around the giant fish’s pupil against a clear tonal boundary. Allow a small local movement against still reference points. Confine blue light between scales to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. The great fish turns and breaches as its fins extend along their joints into vast wings. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Match cloud reflections to real clouds during the leap and use falling droplets to orient the viewer.

**Framing**　Find a composition that holds both gold veins around the giant fish’s pupil and clouds over the sea before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Choose a scale of observation. Separate distant layers so near features show parallax and remote backgrounds respond mainly to orientation. Bridge scales with recurring shapes or direction without suddenly enlarging distant objects. Keep distinct inner and outer luminous regions without clipping the rim. Treat compressed time and scale in cosmic, mythical or microscopic imagery as interpretation and omit unsupported measurements.

**Specific checks**　Carry the gold eye pattern across the transformation. Hide the transition in spray and articulate fin and wing bones in stages.

**Light and contrast**　Use blue light between scales as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Use a deep call giving way to wind through feathers as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. A giant bird shadows an island and the eye becomes a gold speck on the horizon. Reduce secondary movement to one relevant detail and check orientation against the original view of clouds over the sea. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

---

[01 – 20](#set-1)　·　[21 – 40](#set-21)　·　[41 – 60](#set-41)　·　[61 – 80](#set-61)　·　[81 – 100](#set-81)

<a name="set-21"></a>

<a name="video-21"></a>

## 21 · A Walk Through a New District

A portrait view follows a raised walkway into a new district. Railings converge on a building with a row of upright supports. Clear sky above the roofline emphasizes the approach from a pedestrian’s height.

[@alxdos_ · View original post on X ↗](https://x.com/alxdos_/status/2131484345588412811)

[<img src="covers/2131484345588412811.webp" alt="A Walk Through a New District" width="405">](https://x.com/alxdos_/status/2131484345588412811)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 675:1200 portrait demonstration for “A Walk Through a New District”. Begin with a question of scale. Show a bolt at a boardwalk joint without fully revealing the surroundings. Introduce columns at the district entrance so the relative sizes, directions and distances supply the answer.

**Opening frame**　Establish the broad silhouette with columns at the district entrance. Set a bolt at a boardwalk joint against a clear tonal boundary. Allow a small local movement against still reference points. Confine orange reflections on the rail to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. A pedestrian follows the raised path and turns at a landing to see the plaza below. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Cross a shadow at the third column and reveal a plaza bench beyond the end of the rail.

**Framing**　Find a composition that holds both a bolt at a boardwalk joint and columns at the district entrance before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Lay out a continuous camera path with stable sight lines at departure, turn and arrival. Clear solid obstacles and let nearby objects briefly cover one side while keeping the route readable. Look toward the next destination before following it. Vary relative motion with distance so the background never slides as a single plane with the foreground. Ease to a stop and allow time to read the arrival. Export before and after frames for comparison.

**Specific checks**　Keep the railing near waist height and let the bell precede the bicycle below.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with orange reflections on the rail and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use heels tapping at plank joints as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. A bicycle passes under the bridge and the view returns to the entrance. Reduce secondary movement to one relevant detail and check orientation against the original view of columns at the district entrance. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-22"></a>

## 22 · Strata · From Quarks to Stars

Strata shifts scale from quarks to stars. Orange, blue and pink spheres of very different sizes glow against a dark field, connected by fine curves. Color and surface texture distinguish forms that share the same basic shape.

[@Dimillian · View original post on X ↗](https://x.com/Dimillian/status/2131474675746083104)

[<img src="covers/2131474675746083104.webp" alt="Strata · From Quarks to Stars" width="720">](https://x.com/Dimillian/status/2131474675746083104)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:360 landscape demonstration for “Strata · From Quarks to Stars”. Begin with a question of scale. Show three colored dots representing quarks without fully revealing the surroundings. Introduce the rim of an orange star so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give three colored dots representing quarks and the rim of an orange star separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, a halo around a blue-white sphere, through the order in which the three become apparent.

**Action and timing**　Show the central changes in their causal order. Label illustrative scales from particles to atoms, dust and stars without claiming measured proportions. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Nest spherical contours and mark each new scale with a short label during transitions.

**Framing**　Guide attention from three colored dots representing quarks toward the rim of an orange star along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Choose a scale of observation. Separate distant layers so near features show parallax and remote backgrounds respond mainly to orientation. Bridge scales with recurring shapes or direction without suddenly enlarging distant objects. Keep distinct inner and outer luminous regions without clipping the rim. Treat compressed time and scale in cosmic, mythical or microscopic imagery as interpretation and omit unsupported measurements.

**Specific checks**　Pause between scales. Use abstract quark symbols and reserve granular surface detail for stars.

**Light and contrast**　Use a halo around a blue-white sphere as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath scattered clicks gathering into a low chord. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. Three stars in a cluster echo the original arrangement of dots. Reduce secondary movement to one relevant detail and check orientation against the original view of the rim of an orange star. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-23"></a>

## 23 · A Model Railway in the Garage

A red model train rounds a bend through a miniature landscape in a garage. Poles line the rails, with pines and cottages behind them. The blurred windows of the real room reveal just how small the railway is.

[@MatthewBerman · View original post on X ↗](https://x.com/MatthewBerman/status/2131479836329963803)

[<img src="covers/2131479836329963803.webp" alt="A Model Railway in the Garage" width="720">](https://x.com/MatthewBerman/status/2131479836329963803)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “A Model Railway in the Garage”. Show the crucial detail before the action and reserve the consequence for the ending. Use a fine white gleam on the rail twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Locate the flange of a red locomotive wheel in the first frame and leave roughly one subject width of breathing room. Place miniature woods below a garage window across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal a fine white gleam on the rail.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. A locomotive pulls three linked carriages through a switch and each pivots into the bend. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Park a model truck beyond the curve and glimpse it through train windows to establish carriage length.

**Framing**　Show a complete run with the flange of a red locomotive wheel and miniature woods below a garage window in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　List simulated objects and their changing states, then advance them on a single clock. Keep stable identities through crossings, occlusion and offscreen time. Pick a visible quantity to track and synchronize its reading with motion. Pause positions and time together and resume from that point. Repeat twice to verify key moments and identify illustrative data as simulated rather than measured.

**Specific checks**　Place cars by arc length, seat both bogies on rails and keep garage tools at life size.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a fine white gleam on the rail and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath tiny wheels double-clicking over rail joints. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. The last car enters a tunnel and focus moves to a toolbox by the garage window. Echo the initial view of the flange of a red locomotive wheel while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-24"></a>

## 24 · A Living Ocean Simulator

This ocean simulation puts the viewer beside a coral reef. Orange fish cluster around nearby rocks while darker schools occupy the open blue water. Shafts of sunlight reveal the distance between the fish and the seabed.

[@pter · View original post on X ↗](https://x.com/pter/status/2131511624758669562)

[<img src="covers/2131511624758669562.webp" alt="A Living Ocean Simulator" width="720">](https://x.com/pter/status/2131511624758669562)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “A Living Ocean Simulator”. Begin with a question of scale. Show orange fish among coral branches without fully revealing the surroundings. Introduce a larger fish in deep water so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give orange fish among coral branches a brief introduction with just two or three directional lines around it. Reveal a larger fish in deep water on a second layer and keep its location consistent. Bring in moving caustics across the reef last so attention moves through the composition in three clear steps.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. A large fish approaches from above right and the school splits around coral before rejoining. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Reveal a starfish when the school parts and keep plankton drifting with the current.

**Framing**　Use a larger fish in deep water as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare orange fish among coral branches before and after the change.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise.

**Specific checks**　Maintain separation around coral, stagger the turns and let one straggler catch up later.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with moving caustics across the reef and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use sporadic bubbles beside the reef as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. The visitor leaves and loose spacing returns to the school. Echo the initial view of orange fish among coral branches while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-25"></a>

## 25 · Breaking Glass · Code Animation

A coded animation captures a glass facade breaking apart. Intact panes still reflect the sunset as fragments scatter from the center. The straight window grid makes the angle of each shard and the point of impact easy to see.

[@higgsfield_ai · View original post on X ↗](https://x.com/higgsfield_ai/status/2131507598625255747)

[<img src="covers/2131507598625255747.webp" alt="Breaking Glass · Code Animation" width="720">](https://x.com/higgsfield_ai/status/2131507598625255747)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:540 landscape short for “Breaking Glass · Code Animation”. Show the crucial detail before the action and reserve the consequence for the ending. Use gold edges on glass fragments twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Locate a hairline crack in a glass facade in the first frame and leave roughly one subject width of breathing room. Place the sunset reflected in a window across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal gold edges on glass fragments.

**Action and timing**　Prepare the main event with an explicit cue. In a contained digital test a pane splits along preset seams while neighboring panes stay intact. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Reflect a complete window frame in the largest shard and move it across the surface during a half turn before defocusing.

**Framing**　Let the action motivate framing. Observe a hairline crack in a glass facade steadily until movement warrants a change. Give extra lead room and reduce reframing around the sunset reflected in a window. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Map parent links, axes, travel and stops. Give the driving motion a visible cause and transfer displacement through the connected parts. Keep rigid shells constant in size while allowing cables and hanging pieces to lag. Slow into contact before applying load and leave slight play on return. Review the most complex motion in slow playback for intersections, gaps and unsupported rotation.

**Specific checks**　Keep the effect digital. Complete cracks before releasing fragments and reflect the same sky on their backs.

**Light and contrast**　Use gold edges on glass fragments as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath a delicate glass tremolo. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. Fragments land on a padded tray and reveal the sunset through the gap. Echo the initial view of a hairline crack in a glass facade while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-26"></a>

## 26 · Three.js · A Valley at Dusk

Dusk settles over a valley in Three.js. Nearby palms have faded into silhouettes, but a ribbon of blue still traces the winding river. Orange light lingers in the clouds above the distant hills.

[@thtbee_ · View original post on X ↗](https://x.com/thtbee_/status/2131487743868051797)

[<img src="covers/2131487743868051797.webp" alt="Three.js · A Valley at Dusk" width="720">](https://x.com/thtbee_/status/2131487743868051797)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Three.js · A Valley at Dusk”. Begin with a question of scale. Show serrated palm silhouettes without fully revealing the surroundings. Introduce orange clouds at the valley mouth so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give serrated palm silhouettes a brief introduction with just two or three directional lines around it. Reveal orange clouds at the valley mouth on a second layer and keep its location consistent. Bring in the last blue light on the river last so attention moves through the composition in three clear steps.

**Action and timing**　Prepare the main event with an explicit cue. A cloud shadow crosses the valley and dims the bends as distant lights appear. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Follow a bird up the bright river into silhouette against a ridge to contrast with the slow dusk.

**Framing**　Find a composition that holds both serrated palm silhouettes and orange clouds at the valley mouth before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Block out the space in gray at three depths. Establish scale with a recurring feature and check the spacing in perspective. Read the silhouette at thumbnail size before adding wear and seams. Vary roughness slightly across broad surfaces and allow neighboring structures to cast shadows on each other. Reflections must belong to the environment and backlit faces must retain thickness.

**Specific checks**　Taper the winding river with distance and keep a last patch of orange beneath the clouds as ambient light falls.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with the last blue light on the river and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Build an audible pulse around insects gathering at dusk. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. Leaves part to reveal the reflection of the first star. Echo the initial view of serrated palm silhouettes while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-27"></a>

## 27 · A World in One HTML File

A single HTML file holds this fantasy landscape. A cyclist in a red cape follows a lakeside path past sunflowers and electricity pylons. Beyond the windmills, a castle floats above the fields.

[@TokenGremlin · View original post on X ↗](https://x.com/TokenGremlin/status/2131553197080576035)

[<img src="covers/2131553197080576035.webp" alt="A World in One HTML File" width="720">](https://x.com/TokenGremlin/status/2131553197080576035)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “A World in One HTML File”. Begin with a question of scale. Show a cyclist’s red cape without fully revealing the surroundings. Introduce a floating castle above a windmill so the relative sizes, directions and distances supply the answer.

**Opening frame**　Establish the broad silhouette with a floating castle above a windmill. Set a cyclist’s red cape against a clear tonal boundary. Allow a small local movement against still reference points. Confine gold rim light on sunflowers to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. Build the lakeside ride in one offline HTML file and start the windmill when the player rings the bell. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Lift one sail slowly after the bell and pass rotating shadows over the lakeside path.

**Framing**　Show a complete run with a cyclist’s red cape and a floating castle above a windmill in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Embed materials, scripts and sound in one file. Test the bell by riding to the windmill offline.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with gold rim light on sunflowers and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use one sustained bicycle bell as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Move from action into aftermath. Beyond the bend the full castle appears in the lake. Bring back gold rim light on sunflowers as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-28"></a>

## 28 · A Virtual Film Camera

A virtual film camera frames a gas station after rain. The shop sign reflects in wet asphalt as the street recedes into blue evening shadows. The shutter and camera controls remain visible beneath the composition.

[@skirano · View original post on X ↗](https://x.com/skirano/status/2131528006225084892)

[<img src="covers/2131528006225084892.webp" alt="A Virtual Film Camera" width="720">](https://x.com/skirano/status/2131528006225084892)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:468 landscape short for “A Virtual Film Camera”. Show the crucial detail before the action and reserve the consequence for the ending. Use red and green puddle reflections twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give an illuminated gas station sign in the finder and the end of a wet road separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, red and green puddle reflections, through the order in which the three become apparent.

**Action and timing**　Show the central changes in their causal order. Turn exposure compensation and focus separately to recover the sign detail before releasing the shutter. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Rack focus from raindrops on glass to a shop price sign and turn the drops into soft discs.

**Framing**　Show a complete run with an illuminated gas station sign in the finder and the end of a wet road in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build working controls before recording the workflow. Bind selection, values and preview to one state and give feedback beside the control being used. Change one thing at a time with room to compare before and after. Typeset labels in the interface and verify glyphs and units. Distinguish selected and hover states. Empty clicks must leave the state alone. Repeat from the initial state and verify the same inputs give the same result.

**Specific checks**　Use visible depth changes, half-stop exposure steps and the captured view buffer for the thumbnail.

**Light and contrast**　Use red and green puddle reflections as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around a shutter followed by a film advance wheel. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. A thumbnail appears below the same corrected composition. Bring back red and green puddle reflections as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-29"></a>

## 29 · An Editor for Digital Art

A digital art editor displays a seaside portrait against a dark workspace. Fine strokes pick out windblown hair, clouds and sunlight on the water. Controls sit alongside the canvas, leaving the edges of the portrait visible.

[@guruten2012 · View original post on X ↗](https://x.com/guruten2012/status/2131495624386506797)

[<img src="covers/2131495624386506797.webp" alt="An Editor for Digital Art" width="720">](https://x.com/guruten2012/status/2131495624386506797)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:338 landscape sequence based on “An Editor for Digital Art”. Set the viewer where they can read a loose strand beside a portrait, using clouds above the ocean horizon for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Locate a loose strand beside a portrait in the first frame and leave roughly one subject width of breathing room. Place clouds above the ocean horizon across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal sunset through stray hair.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Select a layer and vary brush pressure to draw three strands before undoing and repainting the last. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Start wide at the hair root and taper the replacement stroke toward the horizon with a curved tip.

**Framing**　Show a complete run with a loose strand beside a portrait and clouds above the ocean horizon in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build working controls before recording the workflow. Bind selection, values and preview to one state and give feedback beside the control being used. Change one thing at a time with room to compare before and after. Typeset labels in the interface and verify glyphs and units. Distinguish selected and hover states. Empty clicks must leave the state alone. Repeat from the initial state and verify the same inputs give the same result.

**Specific checks**　Store stroke paths and pressure. Undo on the active layer alone and inspect hair tips at high magnification.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with sunset through stray hair and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath a stylus gliding over glass. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. Hide the guides and zoom out to show the strands against the sea. Reduce secondary movement to one relevant detail and check orientation against the original view of clouds above the ocean horizon. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-30"></a>

## 30 · Astra Introduces Itself

A lantern sets the mood for Astra’s introduction. A red sleeve and part of the metal frame emerge from darkness, lit by a small flame. The light draws attention before the figure holding it is fully visible.

[@gabrielchua · View original post on X ↗](https://x.com/gabrielchua/status/2131468189033021740)

[<img src="covers/2131468189033021740.webp" alt="Astra Introduces Itself" width="720">](https://x.com/gabrielchua/status/2131468189033021740)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “Astra Introduces Itself”. Introduce coarse stitches on a red sleeve first, then show the spatial relationship with a dark stage entrance. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Give coarse stitches on a red sleeve a brief introduction with just two or three directional lines around it. Reveal a dark stage entrance on a second layer and keep its location consistent. Bring in a small lantern flame last so attention moves through the composition in three clear steps.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. An original virtual guide enters with a lantern, introduces itself as Astra and illuminates a blank sheet. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Cast a curved lantern shadow on the page and reveal the star at its center when the hand withdraws.

**Framing**　Let the action motivate framing. Observe coarse stitches on a red sleeve steadily until movement warrants a change. Give extra lead room and reduce reframing around a dark stage entrance. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Pose preparation, the action peak and release so the intent reads in silhouette. Lead with a glance or small weight shift, then carry the movement into limbs and accessories. Maintain proportions, features, wardrobe and palette. Lock contacts and transfer weight through supports. Delay the return of flexible parts and leave just breathing or a blink at rest. Save expression changes for meaningful instants.

**Specific checks**　Use the line “I’m Astra. Tonight we start with this speck of starlight.” Wrap fingers around the handle and swing the lamp lightly.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a small lantern flame distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Build an audible pulse around the handle brushing its metal frame. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. The guide sets down the lamp as a drawn star appears on paper. Bring back a small lantern flame as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-31"></a>

## 31 · Robotic Hands · Blender Comparison

A Blender comparison places a reference hand beside the GPT-6.2 Astra and GPT-6.3 Astra results. All three hands are open, making it easy to compare finger proportions, casing shapes and exposed wiring around the joints.

[@AmirMushich · View original post on X ↗](https://x.com/AmirMushich/status/2131503993704816766)

[<img src="covers/2131503993704816766.webp" alt="Robotic Hands · Blender Comparison" width="720">](https://x.com/AmirMushich/status/2131503993704816766)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “Robotic Hands · Blender Comparison”. Introduce linkages inside clear fingertips first, then show the spatial relationship with a dark wrist housing. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Establish the broad silhouette with a dark wrist housing. Set linkages inside clear fingertips against a clear tonal boundary. Allow a small local movement against still reference points. Confine glints on twin copper wires to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Compare a reference design and two original models curling and extending identically, leaving unmeasured performance blank. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Touch index to thumb first, close the remaining fingers together and hold palm orientation for comparison.

**Framing**　Show a complete run with linkages inside clear fingertips and a dark wrist housing in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Map parent links, axes, travel and stops. Give the driving motion a visible cause and transfer displacement through the connected parts. Keep rigid shells constant in size while allowing cables and hanging pieces to lag. Slow into contact before applying load and leave slight play on return. Review the most complex motion in slow playback for intersections, gaps and unsupported rotation.

**Specific checks**　Share focal length, illumination and timing across panels. Label model outputs only with actual generation records.

**Light and contrast**　Use glints on twin copper wires as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around small servos turning in steps. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. Hold all hands at the same angle and outline differences in joint positions. Echo the initial view of linkages inside clear fingertips while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-32"></a>

## 32 · A Pelican Cycles Through Space

A pelican in goggles and a red scarf cycles through space. Glowing trails run beneath the wheels, with a ringed planet behind the rider. The side view shows the long bill, streaming scarf and pedaling pose together.

[@lanshu · View original post on X ↗](https://x.com/lanshu/status/2131512729165017433)

[<img src="covers/2131512729165017433.webp" alt="A Pelican Cycles Through Space" width="720">](https://x.com/lanshu/status/2131512729165017433)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “A Pelican Cycles Through Space”. Set the viewer where they can read stars in a pelican’s goggles, using a distant ringed planet for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Establish the broad silhouette with a distant ringed planet. Set stars in a pelican’s goggles against a clear tonal boundary. Allow a small local movement against still reference points. Confine glowing tracks below bicycle wheels to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Allow a moment of anticipation before the action. The pelican pedals over a stardust bridge with a red scarf trailing behind. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Expand a faint ring under the front wheel and send the rear wheel through its center beneath the arcing scarf.

**Framing**　Let the action motivate framing. Observe stars in a pelican’s goggles steadily until movement warrants a change. Give extra lead room and reduce reframing around a distant ringed planet. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Pose preparation, the action peak and release so the intent reads in silhouette. Lead with a glance or small weight shift, then carry the movement into limbs and accessories. Maintain proportions, features, wardrobe and palette. Lock contacts and transfer weight through supports. Delay the return of flexible parts and leave just breathing or a blink at rest. Save expression changes for meaningful instants.

**Specific checks**　Size the pelican’s legs to reach the pedals, spread the bars for its wings and keep the scarf clear of bill and wheel.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep glowing tracks below bicycle wheels distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Use a bicycle freewheel ticking lightly as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. The front wheel clears a gap in the planetary ring and the scarf settles. Echo the initial view of stars in a pelican’s goggles while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-33"></a>

## 33 · Forest Drive · A Custom Renderer

A custom renderer puts the viewer behind the windshield on a forest drive. Double yellow lines bend away beyond the dashboard. Low sunlight filters through the trees, laying alternating bands of light and shadow across the road.

[@dkundel · View original post on X ↗](https://x.com/dkundel/status/2131537806073684464)

[<img src="covers/2131537806073684464.webp" alt="Forest Drive · A Custom Renderer" width="720">](https://x.com/dkundel/status/2131537806073684464)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:302 landscape sequence based on “Forest Drive · A Custom Renderer”. Set the viewer where they can read the dashboard rim under the windshield, using a right bend in a forest road for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Establish the broad silhouette with a right bend in a forest road. Set the dashboard rim under the windshield against a clear tonal boundary. Allow a small local movement against still reference points. Confine sunlight flickering between trunks to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. Use a custom renderer to follow the center line through a slower turn as shadows cross the cabin. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Hide a stretch of white guardrail behind a windshield pillar and reveal it continuously as the car turns.

**Framing**　Show a complete run with the dashboard rim under the windshield and a right bend in a forest road in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Use a continuous route and derive heading and speed from distance traveled. Show the approach, shift weight inward through the bend and straighten gradually. Conform contacts to the surface and compute wheel rotation from travel and diameter where applicable. Give the chase camera slight lag without losing the road. Derive speed, trails and timing from one simulation and clear the previous run on reset.

**Specific checks**　Check parallax against three pines and bind faint windshield reflections to the car’s changing orientation.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with sunlight flickering between trunks and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Build an audible pulse around tires rustling through leaves. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. The road straightens and a gap reveals the valley. Echo the initial view of the dashboard rim under the windshield while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-34"></a>

## 34 · From Reference Image to Three.js

A reference image becomes an interactive Three.js space. A purple galaxy, a giant eye, floating frames and a staircase occupy different depths. Their reflections in the tiled floor give the surreal setting a clear sense of orientation.

[@alina_aalx · View original post on X ↗](https://x.com/alina_aalx/status/2131513993315406069)

[<img src="covers/2131513993315406069.webp" alt="From Reference Image to Three.js" width="597">](https://x.com/alina_aalx/status/2131513993315406069)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:868 portrait demonstration for “From Reference Image to Three.js”. Begin with a question of scale. Show seams in a mirrored checkerboard floor without fully revealing the surroundings. Introduce a huge floating eye so the relative sizes, directions and distances supply the answer.

**Opening frame**　Locate seams in a mirrored checkerboard floor in the first frame and leave roughly one subject width of breathing room. Place a huge floating eye across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal violet light spilling from a picture frame.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Build walkable steps, frames and a nebula from the composition and turn the eye toward the climbing visitor. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Use one floating frame as a window onto the upper level, revealing a violet sphere above the stairs.

**Framing**　Show a complete run with seams in a mirrored checkerboard floor and a huge floating eye in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Make each step walkable, show frame backs in the mirror and allow the visitor to turn around after crossing.

**Light and contrast**　Use violet light spilling from a picture frame as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around footsteps echoing in a cavernous gallery. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. Look back through the last frame to see the stairway in the tiles. Echo the initial view of seams in a mirrored checkerboard floor while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-35"></a>

## 35 · Harbor Lights · A C++ Short

This C++ short looks across a harbor at night. A lamp hangs from a nearby post, with towers and a Ferris wheel on the far shore. Reflections from a passing boat stretch across the water between them.

[@petergostev · View original post on X ↗](https://x.com/petergostev/status/2131526550495588660)

[<img src="covers/2131526550495588660.webp" alt="Harbor Lights · A C++ Short" width="720">](https://x.com/petergostev/status/2131526550495588660)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:360 landscape demonstration for “Harbor Lights · A C++ Short”. Begin with a question of scale. Show an old lamp on a pier post without fully revealing the surroundings. Introduce a Ferris wheel across the bay so the relative sizes, directions and distances supply the answer.

**Opening frame**　Locate an old lamp on a pier post in the first frame and leave roughly one subject width of breathing room. Place a Ferris wheel across the bay across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal shimmering ferry windows on water.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Render a ferry in C++ emerging behind the post and spreading the city reflections in its wake. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Interrupt the lamp’s vertical reflection with the boat and reunite it after the wake spreads.

**Framing**　Find a composition that holds both an old lamp on a pier post and a Ferris wheel across the bay before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise.

**Specific checks**　Compute harbor and ferry lamps separately. Tie reflection lengths and positions to their sources.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with shimmering ferry windows on water and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Build an audible pulse around a distant ferry whistle. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. The harbor settles after the vessel passes beneath the wheel in frame. Echo the initial view of an old lamp on a pier post while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-36"></a>

## 36 · A Spider Model in Motion

The mechanical spider reference sits beside a seven-stage Astra breakdown. Red legs and exposed gears surround the body on the left. The first stage on the right isolates the chassis and transmission beneath the body.

[@OdinLovis · View original post on X ↗](https://x.com/OdinLovis/status/2131501535536582760)

[<img src="covers/2131501535536582760.webp" alt="A Spider Model in Motion" width="720">](https://x.com/OdinLovis/status/2131501535536582760)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “A Spider Model in Motion”. Begin with a question of scale. Show a transmission plate beneath a mechanical spider without fully revealing the surroundings. Introduce the open gear cover so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give a transmission plate beneath a mechanical spider a brief introduction with just two or three directional lines around it. Reveal the open gear cover on a second layer and keep its location consistent. Bring in highlights on red leg segments last so attention moves through the composition in three clear steps.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Use seven stages for chassis, drive, hips, legs, feet, shell and walking with alternating groups of eight feet. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Lift the cover in the penultimate stage to verify the chassis position, then close it for the walk.

**Framing**　Show a complete run with a transmission plate beneath a mechanical spider and the open gear cover in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Map parent links, axes, travel and stops. Give the driving motion a visible cause and transfer displacement through the connected parts. Keep rigid shells constant in size while allowing cables and hanging pieces to lag. Slow into contact before applying load and leave slight play on return. Review the most complex motion in slow playback for intersections, gaps and unsupported rotation.

**Specific checks**　Share a chassis origin across seven stages. Set eight foot targets and lift order before adding shell motion.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with highlights on red leg segments and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use eight small feet landing in staggered groups as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. The spider crosses a mark and returns to its starting pose. Echo the initial view of a transmission plate beneath a mechanical spider while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-37"></a>

## 37 · Erik Satie · Piano and Blender

Erik Satie’s music meets Blender animation in this overhead view of a piano. The keyboard spans the frame below a row of exposed hammers. Watching the player’s fingers makes it easier to locate the notes as they sound.

[@sound4movement · View original post on X ↗](https://x.com/sound4movement/status/2131475534291083549)

[<img src="covers/2131475534291083549.webp" alt="Erik Satie · Piano and Blender" width="720">](https://x.com/sound4movement/status/2131475534291083549)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Erik Satie · Piano and Blender”. Begin with a question of scale. Show a finger approaching a white key without fully revealing the surroundings. Introduce the row of hammers above the keyboard so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give a finger approaching a white key and the row of hammers above the keyboard separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, window light on black keys, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Animate fingering in Blender to an authorized Satie recording or an original study with matching hammer strikes and rebounds. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Partly lift a repeated white key between attacks while keeping unused fingers relaxed near the surface.

**Framing**　Find a composition that holds both a finger approaching a white key and the row of hammers above the keyboard before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Pivot keys only after contact. Offset hand heights at crossings and keep wrists relaxed and fingers above key surfaces.

**Light and contrast**　Use window light on black keys as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath a damper touching a string. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. Release the pedal and hands as the final hammer settles. Echo the initial view of a finger approaching a white key while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-38"></a>

## 38 · A Pencil Says Hello

A pencil draws a greeting in extreme close-up. Paper fibers and a thin curved line are visible just beneath the graphite tip. A narrow plane of focus keeps attention on the point where the pencil meets the page.

[@gabrielchua · View original post on X ↗](https://x.com/gabrielchua/status/2131510090822029437)

[<img src="covers/2131510090822029437.webp" alt="A Pencil Says Hello" width="720">](https://x.com/gabrielchua/status/2131510090822029437)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “A Pencil Says Hello”. Set the viewer where they can read the bevel of a graphite point, using a crease in cream paper for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give the bevel of a graphite point and a crease in cream paper separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, warm highlights on the paper fibers, through the order in which the three become apparent.

**Action and timing**　Allow a moment of anticipation before the action. Write the two characters 你好 in correct stroke order and lift the pencil between strokes. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Pause between characters. Let the pencil shadow reach the next stroke before the graphite touches paper.

**Framing**　Guide attention from the bevel of a graphite point toward a crease in cream paper along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Choose a macro distance that resolves the material and check the silhouette in monochrome. Use a narrow soft source to describe curvature and a dark flag opposite it to control white edges. Bind tiny scratches, fibers or relief to the moving surface. Make one focus pull between two meaningful planes with a natural depth transition. Preserve color and texture even in the brightest region.

**Specific checks**　Write the left character first. Deposit strokes at the moving tip and lock completed marks to the paper.

**Light and contrast**　Use warm highlights on the paper fibers as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Use pressure-sensitive scratches on rough paper as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Move from action into aftermath. The point leaves a trace of graphite dust beside the greeting. Bring back warm highlights on the paper fibers as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-39"></a>

## 39 · Dance Moves as Stick Figures

A cyan stick figure follows a dancer in live footage. Dots and lines mark the head and limbs while tables and bystanders remain visible behind them. The overlay makes it easy to compare the animated pose with the original movement.

[@miyayu_jp · View original post on X ↗](https://x.com/miyayu_jp/status/2131530719952576700)

[<img src="covers/2131530719952576700.webp" alt="Dance Moves as Stick Figures" width="720">](https://x.com/miyayu_jp/status/2131530719952576700)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:549 landscape short for “Dance Moves as Stick Figures”. Show the crucial detail before the action and reserve the consequence for the ending. Use a short wrist trail twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give cyan markers on a dancer’s ankles a brief introduction with just two or three directional lines around it. Reveal stationary tables and chairs on a second layer and keep its location consistent. Bring in a short wrist trail last so attention moves through the composition in three clear steps.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Overlay a skeleton on an original side step, turn and arm lift while keeping left and right limbs consistent through occlusion. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Briefly hide one wrist behind a chair during the turn and reconnect it to the elbow along its existing path.

**Framing**　Show a complete run with cyan markers on a dancer’s ankles and stationary tables and chairs in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　List simulated objects and their changing states, then advance them on a single clock. Keep stable identities through crossings, occlusion and offscreen time. Pick a visible quantity to track and synchronize its reading with motion. Pause positions and time together and resume from that point. Repeat twice to verify key moments and identify illustrative data as simulated rather than measured.

**Specific checks**　Lock ankles at floor contacts and use shoulder and hip orientation to prevent a mirrored skeleton after occlusion.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a short wrist trail distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Use a clear heel-tap rhythm as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. Hide the dancer and repeat the final step with the stick figure alone. Echo the initial view of cyan markers on a dancer’s ankles while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-40"></a>

## 40 · Planet Earth in 4 KiB

This Earth animation fits into 4 KiB. A bright blue rim outlines the planet against space, with patches of white cloud above land and sea. The globe falls into shadow on the left, giving it volume with a small palette.

[@janekm · View original post on X ↗](https://x.com/janekm/status/2131509568417284606)

[<img src="covers/2131509568417284606.webp" alt="Planet Earth in 4 KiB" width="720">](https://x.com/janekm/status/2131509568417284606)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:540 landscape moving-image piece titled “Planet Earth in 4 KiB”. Introduce a slim blue arc along Earth first, then show the spatial relationship with sparse stars against black. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Give a slim blue arc along Earth a brief introduction with just two or three directional lines around it. Reveal sparse stars against black on a second layer and keep its location consistent. Bring in the intersection of clouds and the terminator last so attention moves through the composition in three clear steps.

**Action and timing**　Prepare the main event with an explicit cue. Target 4096 bytes with procedural land, ocean and a cloud layer drifting independently. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Drift a cloud across the coast and into shadow to distinguish its motion from surface rotation.

**Framing**　Show a complete run with a slim blue arc along Earth and sparse stars against black in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Start with a minimal working program and verify behavior on sparse shapes before increasing sample density. Separate time, position and color. Drive animation by elapsed time so different refresh rates preserve the period. Favor equations and seeded sequences, keeping thin lines continuous when scaled. If the title gives a byte budget, build and measure the final file, list included assets and report any overrun. Treat an unmeasured size as a target.

**Specific checks**　Use simplified coast functions and seeded stars. Hold the terminator stable relative to the light during rotation.

**Light and contrast**　Use the intersection of clouds and the terminator as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around a faint synthesizer harmonic. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. The night side rotates into view as sunlight edges the horizon. Echo the initial view of a slim blue arc along Earth while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

---

[01 – 20](#set-1)　·　[21 – 40](#set-21)　·　[41 – 60](#set-41)　·　[61 – 80](#set-61)　·　[81 – 100](#set-81)

<a name="set-41"></a>

<a name="video-41"></a>

## 41 · A City on the Water

Red-and-white sails, bridges and cylindrical towers define this city on the water. A nearby boat partly obscures the harbor as the skyline rises beyond the bridge. Ripples break the reds and blues into small reflections.

[@Avenoxai · View original post on X ↗](https://x.com/Avenoxai/status/2131493992152088818)

[<img src="covers/2131493992152088818.webp" alt="A City on the Water" width="720">](https://x.com/Avenoxai/status/2131493992152088818)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “A City on the Water”. Set the viewer where they can read seams in red and white sails, using cylindrical harbor towers for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give seams in red and white sails and cylindrical harbor towers separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, colored reflections afloat, through the order in which the three become apparent.

**Action and timing**　Allow a moment of anticipation before the action. A sailboat tacks under a bridge and its wake nudges a buoy as the sail fills on the other side. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Have an original sailor trim a line beside the bridge pier and spread folds outward from the sail attachment.

**Framing**　Guide attention from seams in red and white sails toward cylindrical harbor towers along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise.

**Specific checks**　Check mast clearance, break red and white reflections with ripples and keep pedestrians behind railings.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep colored reflections afloat distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Use rigging tapping a mast as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. The boat clears the center to reveal the round harbor entrance. Reduce secondary movement to one relevant detail and check orientation against the original view of cylindrical harbor towers. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-42"></a>

## 42 · Pulling Back from a Sci-Fi City

A continuous pullback changes the scale of a futuristic city. The close view reveals small brackets and concentric metal structures around a luminous ring. As the frame widens, those details take their place in a much larger structure.

[@DFintelligence · View original post on X ↗](https://x.com/DFintelligence/status/2131467075654729872)

[<img src="covers/2131467075654729872.webp" alt="Pulling Back from a Sci-Fi City" width="720">](https://x.com/DFintelligence/status/2131467075654729872)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:302 landscape short for “Pulling Back from a Sci-Fi City”. Show the crucial detail before the action and reserve the consequence for the ending. Use a cyan band between concentric rims twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give one rivet inside a ring a brief introduction with just two or three directional lines around it. Reveal clouds beyond the megacity on a second layer and keep its location consistent. Bring in a cyan band between concentric rims last so attention moves through the composition in three clear steps.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Pull back in one take through a circular passage to reveal an entire city inside a larger wheel. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Show a maintenance vehicle in the passage and keep it as a traveling light beyond the outer ring for scale.

**Framing**　Use clouds beyond the megacity as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare one rivet inside a ring before and after the change.

**Production**　Choose a scale of observation. Separate distant layers so near features show parallax and remote backgrounds respond mainly to orientation. Bridge scales with recurring shapes or direction without suddenly enlarging distant objects. Keep distinct inner and outer luminous regions without clipping the rim. Treat compressed time and scale in cosmic, mythical or microscopic imagery as interpretation and omit unsupported measurements.

**Specific checks**　Keep the rivet’s ring in view and check each passage opening so the pullback clears the walls.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a cyan band between concentric rims and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Build an audible pulse around a receding turbine hum. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Show the consequence clearly. The starting ring becomes a tiny light at the center of the skyline. Reduce secondary movement to one relevant detail and check orientation against the original view of clouds beyond the megacity. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-43"></a>

## 43 · Three.js · Inside the Chip

A Three.js close-up drops almost to circuit-board level. Gold borders surround iridescent chips whose surfaces are divided into fine grids. Repeated components recede behind them, revealing how far the foreground chip rises above the board.

[@farzyness · View original post on X ↗](https://x.com/farzyness/status/2131514683064807466)

[<img src="covers/2131514683064807466.webp" alt="Three.js · Inside the Chip" width="720">](https://x.com/farzyness/status/2131514683064807466)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Three.js · Inside the Chip”. Begin with a question of scale. Show rectangular cells on silicon without fully revealing the surroundings. Introduce rows of packages in the distance so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give rectangular cells on silicon and rows of packages in the distance separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, iridescence within a gold rim, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Skim the chip edge as changing incidence shifts the surface from green to violet. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Reflect the grid in a solder joint before moving over it to reveal the actual source.

**Framing**　Find a composition that holds both rectangular cells on silicon and rows of packages in the distance before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Choose a macro distance that resolves the material and check the silhouette in monochrome. Use a narrow soft source to describe curvature and a dark flag opposite it to control white edges. Bind tiny scratches, fibers or relief to the moving surface. Make one focus pull between two meaningful planes with a natural depth transition. Preserve color and texture even in the brightest region.

**Specific checks**　Separate silicon, solder and substrate roughness. Restrict iridescence to the film and leave black packages subdued.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with iridescence within a gold rim and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Build an audible pulse around layered clear electronic tones. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. Rise overhead to see the small cells form a rectangle. Echo the initial view of rectangular cells on silicon while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-44"></a>

## 44 · Blender · From Wireframe to Desk

This Blender desk scene moves from wireframe to finished objects. White outlines still trace the window and walls while the laptop, clock, mug and green lamp already have color and texture. Both stages are visible together.

[@higgsfield_ai · View original post on X ↗](https://x.com/higgsfield_ai/status/2131500862757560344)

[<img src="covers/2131500862757560344.webp" alt="Blender · From Wireframe to Desk" width="720">](https://x.com/higgsfield_ai/status/2131500862757560344)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:540 landscape sequence based on “Blender · From Wireframe to Desk”. Set the viewer where they can read wire topology along a wooden desk, using distant lightning outside a window for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give wire topology along a wooden desk and distant lightning outside a window separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, a warm pool under a green lamp, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Sweep from wireframe through clay, materials and lighting while keeping the computer and clock fixed. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Fill the shade in green first, reflect it on the mug next and switch on the bulb last.

**Framing**　Let the action motivate framing. Observe wire topology along a wooden desk steadily until movement warrants a change. Give extra lead room and reduce reframing around distant lightning outside a window. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Block out the space in gray at three depths. Establish scale with a recurring feature and check the spacing in perspective. Read the silhouette at thumbnail size before adding wear and seams. Vary roughness slightly across broad surfaces and allow neighboring structures to cast shadows on each other. Reflections must belong to the environment and backlit faces must retain thickness.

**Specific checks**　Share geometry across all four stages and preserve the hole in the mug handle as the transition passes.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a warm pool under a green lamp and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath a desk lamp switch clicking. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. Lightning fades and the desk lamp reveals the mug’s shadow. Bring back a warm pool under a green lamp as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-45"></a>

## 45 · A Pelican and a Corgi on the Road

A pelican and a corgi set out on a coastal bike ride. The cover catches the pelican perched high on a bicycle, bill pointing forward. Sailboats, a lighthouse and a passing seabird establish the setting.

[@j4kcdq · View original post on X ↗](https://x.com/j4kcdq/status/2131534494922428845)

[<img src="covers/2131534494922428845.webp" alt="A Pelican and a Corgi on the Road" width="720">](https://x.com/j4kcdq/status/2131534494922428845)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “A Pelican and a Corgi on the Road”. Introduce corgi ears in a bicycle basket first, then show the spatial relationship with a striped lighthouse on the headland. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Establish the broad silhouette with a striped lighthouse on the headland. Set corgi ears in a bicycle basket against a clear tonal boundary. Allow a small local movement against still reference points. Confine sunset on a pelican’s bill to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. A pelican cycles along a seawall carrying a corgi that follows a low bird with its gaze. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Ruffle the corgi’s fur, bring the pelican’s gaze down briefly and then turn both toward the sailboat.

**Framing**　Guide attention from corgi ears in a bicycle basket toward a striped lighthouse on the headland along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Pose preparation, the action peak and release so the intent reads in silhouette. Lead with a glance or small weight shift, then carry the movement into limbs and accessories. Maintain proportions, features, wardrobe and palette. Lock contacts and transfer weight through supports. Delay the return of flexible parts and leave just breathing or a blink at rest. Save expression changes for meaningful instants.

**Specific checks**　Mount the basket on the fork. Seat the corgi’s weight in the basket and turn only head and ears toward the bird.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep sunset on a pelican’s bill distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath a bell mixed with seabird calls. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. The bike stops by the lighthouse as the corgi rests its paws on the basket. Echo the initial view of corgi ears in a bicycle basket while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-46"></a>

## 46 · Mapbox · Driving to the Beat

A Mapbox city tour moves to a musical beat. On a curved monitor, a bridge reaches across the water toward a cluster of towers. Watch how the pace of the approach changes with the rhythm.

[@PrtkYdv · View original post on X ↗](https://x.com/PrtkYdv/status/2131494080849072141)

[<img src="covers/2131494080849072141.webp" alt="Mapbox · Driving to the Beat" width="720">](https://x.com/PrtkYdv/status/2131494080849072141)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “Mapbox · Driving to the Beat”. Show the crucial detail before the action and reserve the consequence for the ending. Use rhythmic light on the water twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give a route marker moving along a bridge and buildings across the river separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, rhythmic light on the water, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Follow a bridge on an available Mapbox layer or fictional local map, reaching a landmark every four beats and retaining attribution. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Use bridge entrance, middle, exit and plaza as four targets. Slow the last drum pattern for the overview.

**Framing**　Let the action motivate framing. Observe a route marker moving along a bridge steadily until movement warrants a change. Give extra lead room and reduce reframing around buildings across the river. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Space beats by path length and project landmarks with the map so bridges stay in place on approach.

**Light and contrast**　Use rhythmic light on the water as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath a kick drum aligned with bridge joints. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. Rise to reveal the route on the last downbeat at the bridge exit. Bring back rhythmic light on the water as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-47"></a>

## 47 · Space Station Flythrough · Three.js

A Three.js flythrough follows a space station corridor. Ceiling lights, wall panels and yellow rails converge toward a distant opening, with section numbers underfoot. A glimpse of green appears beyond the metal interior.

[@notjazii · View original post on X ↗](https://x.com/notjazii/status/2131508389771460956)

[<img src="covers/2131508389771460956.webp" alt="Space Station Flythrough · Three.js" width="720">](https://x.com/notjazii/status/2131508389771460956)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Space Station Flythrough · Three.js”. Begin with a question of scale. Show a code on the lower hatch rim without fully revealing the surroundings. Introduce a green module at the station’s end so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give a code on the lower hatch rim and a green module at the station’s end separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, strip reflections on yellow rails, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Follow the corridor centerline as two doors slide apart in sequence ahead of the camera. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Reflect the next door light on the first floor panel and reveal green plant reflections only when the second hatch opens.

**Framing**　Find a composition that holds both a code on the lower hatch rim and a green module at the station’s end before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Lay out a continuous camera path with stable sight lines at departure, turn and arrival. Clear solid obstacles and let nearby objects briefly cover one side while keeping the route readable. Look toward the next destination before following it. Vary relative motion with distance so the background never slides as a single plane with the foreground. Ease to a stop and allow time to read the arrival.

**Specific checks**　Retract doors into the walls and pass between visible frame edges with floor numbers increasing in order.

**Light and contrast**　Use strip reflections on yellow rails as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around a pneumatic hatch sliding. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. Enter the greenhouse and tilt up to Earth beyond its clear dome. Echo the initial view of a code on the lower hatch rim while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-48"></a>

## 48 · Ten Seconds in a City of Light

A ten-second trip follows an elevated road through a city at night. Towers frame both sides of the vertical image. Orange and white traffic lights trace the curve of the road between rows of blue windows.

[@UniverseIce · View original post on X ↗](https://x.com/UniverseIce/status/2131554583587729475)

[<img src="covers/2131554583587729475.webp" alt="Ten Seconds in a City of Light" width="576">](https://x.com/UniverseIce/status/2131554583587729475)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:900 portrait short for “Ten Seconds in a City of Light”. Show the crucial detail before the action and reserve the consequence for the ending. Use curving orange traffic lights twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give a white line at a flyover entrance a brief introduction with just two or three directional lines around it. Reveal the skyline between blue towers on a second layer and keep its location consistent. Bring in curving orange traffic lights last so attention moves through the composition in three clear steps.

**Action and timing**　Rise along the flyover in a ten-second portrait shot and clear the cars to pass between two towers. Use the visual cues above to time each change in composition. Preserve direction at section boundaries with space for the next focus. Check adjacent poses for a clear cause and result on the timeline.

**Detail**　Track a white car until it takes the right ramp during the rise, revealing the road branches behind it.

**Framing**　Find a composition that holds both a white line at a flyover entrance and the skyline between blue towers before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Lay out a continuous camera path with stable sight lines at departure, turn and arrival. Clear solid obstacles and let nearby objects briefly cover one side while keeping the route readable. Look toward the next destination before following it. Vary relative motion with distance so the background never slides as a single plane with the foreground. Ease to a stop and allow time to read the arrival.

**Specific checks**　Allow two seconds for orientation, five for the rise through the gap and three for the road reveal, exactly ten seconds.

**Light and contrast**　Use curving orange traffic lights as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around traffic noise dispersing into the distance. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Show the consequence clearly. Steady the horizon in the final second for a full view of the road network. Reduce secondary movement to one relevant detail and check orientation against the original view of the skyline between blue towers. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-49"></a>

## 49 · Painting a Street in Windows Paint

A rainy London street takes shape in Microsoft Paint. A red double-decker passes a junction, with a clock tower beyond and long reflections on the road. The toolbar and palette remain visible above the painting.

[@UFO2002616 · View original post on X ↗](https://x.com/UFO2002616/status/2131486336083509299)

[<img src="covers/2131486336083509299.webp" alt="Painting a Street in Windows Paint" width="720">](https://x.com/UFO2002616/status/2131486336083509299)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “Painting a Street in Windows Paint”. Show the crucial detail before the action and reserve the consequence for the ending. Use red lights reflected on wet ground twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Establish the broad silhouette with a clock tower down a London street. Set a fine brush in the Paint toolbar against a clear tonal boundary. Allow a small local movement against still reference points. Confine red lights reflected on wet ground to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. In Paint or a similar canvas block in sky and road, add a red double-decker and build reflections with short strokes. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Sample red from the bus and paint three broken groups of reflections, broader and more widely spaced at the bottom.

**Framing**　Show a complete run with a fine brush in the Paint toolbar and a clock tower down a London street in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build working controls before recording the workflow. Bind selection, values and preview to one state and give feedback beside the control being used. Change one thing at a time with room to compare before and after. Typeset labels in the interface and verify glyphs and units. Distinguish selected and hover states. Empty clicks must leave the state alone. Repeat from the initial state and verify the same inputs give the same result.

**Specific checks**　Block the street perspective, align bus windows to its vanishing direction and use broken horizontal strokes for reflections.

**Light and contrast**　Use red lights reflected on wet ground as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath a quiet mouse click selecting the brush. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. Move the cursor off the canvas and leave the last color selected. Bring back red lights reflected on wet ground as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-50"></a>

## 50 · Eclipse · A 3D Animation

A figure in red stands on a rocky coast in this 3D eclipse animation. A dark disc covers the sun, leaving a glowing rim and a single brilliant point. The small silhouette gives the celestial event a sense of scale.

[@kdnbmb · View original post on X ↗](https://x.com/kdnbmb/status/2131493724316213388)

[<img src="covers/2131493724316213388.webp" alt="Eclipse · A 3D Animation" width="720">](https://x.com/kdnbmb/status/2131493724316213388)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:324 landscape moving-image piece titled “Eclipse · A 3D Animation”. Introduce the hem of a red coat on a rocky coast first, then show the spatial relationship with the pale solar corona. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Give the hem of a red coat on a rocky coast and the pale solar corona separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, the last bead of light on the disc, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Film a figure from behind looking down at an eclipse projection box as the sky dims over steady waves. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Cut from the narrowing arc inside the projection box to a coastal view with the celestial arc oriented the same way.

**Framing**　Use the pale solar corona as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare the hem of a red coat on a rocky coast before and after the change.

**Production**　Choose a scale of observation. Separate distant layers so near features show parallax and remote backgrounds respond mainly to orientation. Bridge scales with recurring shapes or direction without suddenly enlarging distant objects. Keep distinct inner and outer luminous regions without clipping the rim. Treat compressed time and scale in cosmic, mythical or microscopic imagery as interpretation and omit unsupported measurements.

**Specific checks**　Separate the occluding disc and corona, keep the coat moving in one wind direction and direct the figure’s gaze into the box.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep the last bead of light on the disc distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath birdsong pausing in the sea breeze. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. A luminous arc returns and warmth spreads across the rocks. Reduce secondary movement to one relevant detail and check orientation against the original view of the pale solar corona. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-51"></a>

## 51 · A Clay Christmas · Blender

This Blender Christmas short has the look of clay stop motion. Two reindeer pull a sleigh full of presents above snow-covered roofs. Rounded antlers, a thick hat brim and soft mounds of snow give the scene a handmade quality.

[@ChrisGPT · View original post on X ↗](https://x.com/ChrisGPT/status/2131497771006046484)

[<img src="covers/2131497771006046484.webp" alt="A Clay Christmas · Blender" width="720">](https://x.com/ChrisGPT/status/2131497771006046484)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “A Clay Christmas · Blender”. Introduce fingerprints in the clay sleigh first, then show the spatial relationship with a full moon over a village. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Locate fingerprints in the clay sleigh in the first frame and leave roughly one subject width of breathing room. Place a full moon over a village across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal little orange squares of window light.

**Action and timing**　Prepare the main event with an explicit cue. Pose clay figures in Blender twelve times a second as two reindeer clear a roof and parcels bounce. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Offset the second reindeer by two frames and brush a cottony puff of chimney smoke beneath the sleigh.

**Framing**　Let the action motivate framing. Observe fingerprints in the clay sleigh steadily until movement warrants a change. Give extra lead room and reduce reframing around a full moon over a village. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Pose preparation, the action peak and release so the intent reads in silhouette. Lead with a glance or small weight shift, then carry the movement into limbs and accessories. Maintain proportions, features, wardrobe and palette. Lock contacts and transfer weight through supports. Delay the return of flexible parts and leave just breathing or a blink at rest. Save expression changes for meaningful instants.

**Specific checks**　Output 24 fps and expose each clay pose twice. Tighten the harness before the sleigh moves and keep parcels aboard.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with little orange squares of window light and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath two small bells slightly out of sync. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. Santa adjusts a crooked hat as snow lands on his nose. Echo the initial view of fingerprints in the clay sleigh while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-52"></a>

## 52 · Grand Piano · A Musical Short

A grand piano stands alone on a circular stage with its lid raised. The elevated view reveals the keys, pedals and interior. Warm lights reflect on the floor, with a model label and progress bar below.

[@rvm0n_ · View original post on X ↗](https://x.com/rvm0n_/status/2131517376009298160)

[<img src="covers/2131517376009298160.webp" alt="Grand Piano · A Musical Short" width="720">](https://x.com/rvm0n_/status/2131517376009298160)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:624 landscape sequence based on “Grand Piano · A Musical Short”. Set the viewer where they can read brass pedals on a grand piano, using warm lamps around a stage for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give brass pedals on a grand piano and warm lamps around a stage separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, a curved reflection in the lid, through the order in which the three become apparent.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Animate a player grand performing an original arpeggio from the bass up to the high keys. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Look down obliquely, catch the first bass key in the black lacquer and turn toward the raised lid.

**Framing**　Use warm lamps around a stage as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare brass pedals on a grand piano before and after the change.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Give the lid thickness and drive pedals separately from keys so upper notes move over a sustained bass.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a curved reflection in the lid distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Use strings ringing after pedal release as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. After the last chord the pedal rises and the light contracts beside the bench. Echo the initial view of brass pedals on a grand piano while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-53"></a>

## 53 · A Symphony for the Last Whale

A symphony for the last whale unfolds beneath the surface. Fine points of light form the whale’s body and disperse near its tail. Sunbeams catch its curved back in a wide expanse of otherwise empty water.

[@imjustnewatai · View original post on X ↗](https://x.com/imjustnewatai/status/2131493135901765827)

[<img src="covers/2131493135901765827.webp" alt="A Symphony for the Last Whale" width="720">](https://x.com/imjustnewatai/status/2131493135901765827)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “A Symphony for the Last Whale”. Introduce sparks along a whale’s tail first, then show the spatial relationship with empty blue water. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Give sparks along a whale’s tail and empty blue water separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, a column of sunlight from the surface, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Begin with original low strings and send light along the whale’s back with each new instrument as the tail moves vertically. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Roll the whale in the second beam to expose its pale belly and mark the path with shed sparks.

**Framing**　Let the action motivate framing. Observe sparks along a whale’s tail steadily until movement warrants a change. Give extra lead room and reduce reframing around empty blue water. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Keep the flukes horizontal with vertical propulsion. Bind light to the back except for sparks shed from the tail.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a column of sunlight from the surface distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath a long solo cello bow stroke. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. A solo cello remains as the whale dives and points of light fade. Reduce secondary movement to one relevant detail and check orientation against the original view of empty blue water. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-54"></a>

## 54 · Underwater Film · Three.js in JetBrains Air

The creator builds an underwater Three.js film in JetBrains Air. A project tree appears beside written instructions and a scene preview. In the preview, a diver descends diagonally through broad shafts of sunlight.

[@jetbrains · View original post on X ↗](https://x.com/jetbrains/status/2131465293692334235)

[<img src="covers/2131465293692334235.webp" alt="Underwater Film · Three.js in JetBrains Air" width="720">](https://x.com/jetbrains/status/2131465293692334235)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:466 landscape short for “Underwater Film · Three.js in JetBrains Air”. Show the crucial detail before the action and reserve the consequence for the ending. Use a fan of sunlight through water twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give bubbles by a diver’s mask a brief introduction with just two or three directional lines around it. Reveal a sloping rock wall below on a second layer and keep its location consistent. Bring in a fan of sunlight through water last so attention moves through the composition in three clear steps.

**Action and timing**　Allow a moment of anticipation before the action. Organize a Three.js project in JetBrains Air and alternate fin kicks as the diver descends while bubbles rise independently. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Place a sea fan outside the arch and bend it inward after the diver passes before it returns to the current.

**Framing**　Find a composition that holds both bubbles by a diver’s mask and a sloping rock wall below before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise.

**Specific checks**　Separate preview and output cameras. Leave disturbed particles behind the fins and send bubbles toward the surface.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a fan of sunlight through water and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use rhythmic breathing through a regulator as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Move from action into aftermath. The diver turns under an arch and the last bubbles cross the light. Bring back a fan of sunlight through water as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-55"></a>

## 55 · Wings of Color · Three.js

Dark wings spread through streams of color in Three.js. Yellow pours down from above, green and violet fill the sides, and orange flows below. Fine feather outlines stand out against the swirling fields of color.

[@thtbee_ · View original post on X ↗](https://x.com/thtbee_/status/2131501928890949632)

[<img src="covers/2131501928890949632.webp" alt="Wings of Color · Three.js" width="720">](https://x.com/thtbee_/status/2131501928890949632)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Wings of Color · Three.js”. Begin with a question of scale. Show fine shafts at the roots of black wings without fully revealing the surroundings. Introduce a bright core in colored clouds so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give fine shafts at the roots of black wings a brief introduction with just two or three directional lines around it. Reveal a bright core in colored clouds on a second layer and keep its location consistent. Bring in green filaments at the tips last so attention moves through the composition in three clear steps.

**Action and timing**　Allow a moment of anticipation before the action. In Three.js unfold feathers outward from their roots and deflect falling gold fluid around each wing. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Pass violet between two feathers to meet green on the far side while preserving the black feather edges.

**Framing**　Show a complete run with fine shafts at the roots of black wings and a bright core in colored clouds in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Start with a minimal working program and verify behavior on sparse shapes before increasing sample density. Separate time, position and color. Drive animation by elapsed time so different refresh rates preserve the period. Favor equations and seeded sequences, keeping thin lines continuous when scaled. Resolve line crossings by depth with smooth opacity transitions to preserve fine contours.

**Specific checks**　Hinge each feather at the root with slight timing differences between sides. Keep shafts dark against flowing color.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep green filaments at the tips distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath successive leaves of a fan opening. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. Hold the full span while the wake curls once on each side. Bring back green filaments at the tips as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-56"></a>

## 56 · Higgsfield · City Streets

Higgsfield frames a bright pedestrian street at eye level. Orange trim runs along the buildings, while a huge ring spans the street overhead. Trees, storefronts and pedestrians reveal the scale of the structure above them.

[@higgsfield_ai · View original post on X ↗](https://x.com/higgsfield_ai/status/2131537082774700214)

[<img src="covers/2131537082774700214.webp" alt="Higgsfield · City Streets" width="720">](https://x.com/higgsfield_ai/status/2131537082774700214)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:540 landscape sequence based on “Higgsfield · City Streets”. Set the viewer where they can read an orange shop awning, using a huge ring spanning the street for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Locate an orange shop awning in the first frame and leave roughly one subject width of breathing room. Place a huge ring spanning the street across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal white reflections on a curved facade.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Design an eye-level Higgsfield street shot following a shopper from under the awning and tilting to the ring’s shadow. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Light the shopper’s bag briefly on leaving shade and lead from its top edge toward the architectural arc.

**Framing**　Guide attention from an orange shop awning toward a huge ring spanning the street along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Lay out a continuous camera path with stable sight lines at departure, turn and arrival. Clear solid obstacles and let nearby objects briefly cover one side while keeping the route readable. Look toward the next destination before following it. Vary relative motion with distance so the background never slides as a single plane with the foreground. Ease to a stop and allow time to read the arrival.

**Specific checks**　Cast the ring’s shadow across shops and pavement. Swing the bag with the shopper’s arm as they recede.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with white reflections on a curved facade and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use a metal shutter rattling open as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. The two rows of shops align in perspective beneath the ring. Echo the initial view of an orange shop awning while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-57"></a>

## 57 · A Bee Among Flowers · Three.js

This Three.js demo takes the viewpoint down to bee height. An orange flower dominates the foreground, with a bee and distant red blooms at different depths of focus. Flight readouts and controls remain visible along the bottom.

[@vi4m · View original post on X ↗](https://x.com/vi4m/status/2131500383638012031)

[<img src="covers/2131500383638012031.webp" alt="A Bee Among Flowers · Three.js" width="720">](https://x.com/vi4m/status/2131500383638012031)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:420 landscape sequence based on “A Bee Among Flowers · Three.js”. Set the viewer where they can read pollen on a bee’s hind legs, using red poppies beyond the flowers for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Establish the broad silhouette with red poppies beyond the flowers. Set pollen on a bee’s hind legs against a clear tonal boundary. Allow a small local movement against still reference points. Confine translucent edges of orange petals to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Allow a moment of anticipation before the action. Simulate hovering, side slipping and landing in Three.js with a yielding flower head and speed from the simulation. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Turn the hovering bee toward each of two flowers before selecting the orange bloom.

**Framing**　Show a complete run with pollen on a bee’s hind legs and red poppies beyond the flowers in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　List simulated objects and their changing states, then advance them on a single clock. Keep stable identities through crossings, occlusion and offscreen time. Pick a visible quantity to track and synchronize its reading with motion. Pause positions and time together and resume from that point. Repeat twice to verify key moments and identify illustrative data as simulated rather than measured.

**Specific checks**　Land front legs first, attach pollen at contact areas and release the flower head as the bee takes off.

**Light and contrast**　Use translucent edges of orange petals as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath a close buzz of beating wings. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. The bee lifts away and the stem oscillates twice. Bring back translucent edges of orange petals as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-58"></a>

## 58 · A Music Video with NereoMCP

This vertical music video was made with NereoMCP. A red-and-white goldfish crosses a face, its curved tail overlapping strands of black hair. Blue eyes and red scales echo the colors of the clothing below.

[@studio_yebisu · View original post on X ↗](https://x.com/studio_yebisu/status/2131501783684182393)

[<img src="covers/2131501783684182393.webp" alt="A Music Video with NereoMCP" width="405">](https://x.com/studio_yebisu/status/2131501783684182393)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 675:1200 portrait moving-image piece titled “A Music Video with NereoMCP”. Introduce a silver fish scale first, then show the spatial relationship with a blue eye high in the portrait frame. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Give a silver fish scale a brief introduction with just two or three directional lines around it. Reveal a blue eye high in the portrait frame on a second layer and keep its location consistent. Bring in transmitted light through a red tail fin last so attention moves through the composition in three clear steps.

**Action and timing**　Prepare the main event with an explicit cue. Arrange an original NereoMCP instrumental as a goldfish crosses an adult face, timing tail strokes and blinks to strong and weak beats. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Send bubbles up from the tail, reflecting a speck of blue across the pupil before leaving at the top.

**Framing**　Guide attention from a silver fish scale toward a blue eye high in the portrait frame along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Keep fins translucent over the eye and separate fish and face in depth to prevent hair and tail from merging.

**Light and contrast**　Use transmitted light through a red tail fin as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath soft plucked notes and droplets. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. The fin leaves and a red glint remains in the eye. Reduce secondary movement to one relevant detail and check orientation against the original view of a blue eye high in the portrait frame. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-59"></a>

## 59 · A Virtual Aquarium and Fish Nursery

This virtual aquarium focuses on raising young fish. A side view shows a fan-shaped tail, a spotted dorsal fin and translucent lower fins. The dark green water makes the outline of each fin easy to distinguish.

[@DeryaTR_ · View original post on X ↗](https://x.com/DeryaTR_/status/2131476340490580220)

[<img src="covers/2131476340490580220.webp" alt="A Virtual Aquarium and Fish Nursery" width="720">](https://x.com/DeryaTR_/status/2131476340490580220)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “A Virtual Aquarium and Fish Nursery”. Begin with a question of scale. Show fine rays in a juvenile fish’s tail without fully revealing the surroundings. Introduce plants at the back of a green tank so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give fine rays in a juvenile fish’s tail a brief introduction with just two or three directional lines around it. Reveal plants at the back of a green tank on a second layer and keep its location consistent. Bring in a silver line below the belly last so attention moves through the composition in three clear steps.

**Action and timing**　Prepare the main event with an explicit cue. Use a virtual clock for three growth stages as the same spotted fish passes a plant at different lengths. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Align the fish’s nose with the same notched leaf tip at each pass to compare tail positions.

**Framing**　Show a complete run with fine rays in a juvenile fish’s tail and plants at the back of a green tank in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　List simulated objects and their changing states, then advance them on a single clock. Keep stable identities through crossings, occlusion and offscreen time. Pick a visible quantity to track and synchronize its reading with motion. Pause positions and time together and resume from that point. Repeat twice to verify key moments and identify illustrative data as simulated rather than measured.

**Specific checks**　Keep the dorsal spot pattern across stages. Show growth with time skips and hold scale during each swim.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a silver line below the belly and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use a quiet aquarium filter trickle as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. Compare three simulated outlines on the tank wall with matching markings. Echo the initial view of fine rays in a juvenile fish’s tail while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-60"></a>

## 60 · Blender · Breakfast Comes Alive

A slice of toast becomes a character in this Blender breakfast scene. Wearing dark glasses, it peeks out of a red toaster. Blueberry pancakes and kitchen tiles give the little character a familiar scale.

[@argofowl · View original post on X ↗](https://x.com/argofowl/status/2131518117188919803)

[<img src="covers/2131518117188919803.webp" alt="Blender · Breakfast Comes Alive" width="720">](https://x.com/argofowl/status/2131518117188919803)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Blender · Breakfast Comes Alive”. Begin with a question of scale. Show dark glasses on a slice of toast without fully revealing the surroundings. Introduce pale green kitchen tiles so the relative sizes, directions and distances supply the answer.

**Opening frame**　Establish the broad silhouette with pale green kitchen tiles. Set dark glasses on a slice of toast against a clear tonal boundary. Allow a small local movement against still reference points. Confine a window reflected in a red toaster to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. Animate toast popping up in Blender with glasses slipping a moment later and a blueberry jolted loose. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　At the peak let the toast track the airborne berry and then notice its crooked glasses after the landing.

**Framing**　Find a composition that holds both dark glasses on a slice of toast and pale green kitchen tiles before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Pose preparation, the action peak and release so the intent reads in silhouette. Lead with a glance or small weight shift, then carry the movement into limbs and accessories. Maintain proportions, features, wardrobe and palette. Lock contacts and transfer weight through supports. Delay the return of flexible parts and leave just breathing or a blink at rest. Save expression changes for meaningful instants.

**Specific checks**　Clear the glasses through the slot, compress the toast at launch and delay the slipping frames until descent.

**Light and contrast**　Use a window reflected in a red toaster as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around a spring release followed by a bell. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Show the consequence clearly. The toast blinks its glasses back into place as the berry stops at the plate rim. Reduce secondary movement to one relevant detail and check orientation against the original view of pale green kitchen tiles. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

---

[01 – 20](#set-1)　·　[21 – 40](#set-21)　·　[41 – 60](#set-41)　·　[61 – 80](#set-61)　·　[81 – 100](#set-81)

<a name="set-61"></a>

<a name="video-61"></a>

## 61 · Stadium at Sunset · Blender

An aerial Blender view shows a stadium at sunset. Golden beams fan around the oval roof, with diagonal supports extending down the facade. Pale pink city blocks make the outline of the arena stand out.

[@AI_masaou · View original post on X ↗](https://x.com/AI_masaou/status/2131512759380828499)

[<img src="covers/2131512759380828499.webp" alt="Stadium at Sunset · Blender" width="720">](https://x.com/AI_masaou/status/2131512759380828499)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Stadium at Sunset · Blender”. Begin with a question of scale. Show crossed gold roof beams without fully revealing the surroundings. Introduce pink buildings at sunset so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give crossed gold roof beams and pink buildings at sunset separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, long shadows of diagonal braces, through the order in which the three become apparent.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Rise above an oval stadium in Blender to reveal seating blocks and the field as lights switch on from the far end. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Pass a nearby roof beam across the upper frame before revealing the whole field and track.

**Framing**　Guide attention from crossed gold roof beams toward pink buildings at sunset along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Block out the space in gray at three depths. Establish scale with a recurring feature and check the spacing in perspective. Read the silhouette at thumbnail size before adding wear and seams. Vary roughness slightly across broad surfaces and allow neighboring structures to cast shadows on each other. Reflections must belong to the environment and backlit faces must retain thickness.

**Specific checks**　Give seating sections exit aisles and adjust beam spacing along the ellipse to avoid overlaps at the ends.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with long shadows of diagonal braces and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Build an audible pulse around distant applause from open stands. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Show the consequence clearly. Settle over the roof opening as the ring of lights completes. Reduce secondary movement to one relevant detail and check orientation against the original view of pink buildings at sunset. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-62"></a>

## 62 · Higgsfield · The Hermit Crab

A Higgsfield character study brings the camera down to wet sand. A hermit crab’s eyes and red claws lead the way, with a large spiral shell behind them. A small wave curls around the shell beneath the reflected sunset.

[@higgsfield_ai · View original post on X ↗](https://x.com/higgsfield_ai/status/2131546833864610236)

[<img src="covers/2131546833864610236.webp" alt="Higgsfield · The Hermit Crab" width="720">](https://x.com/higgsfield_ai/status/2131546833864610236)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:540 landscape short for “Higgsfield · The Hermit Crab”. Show the crucial detail before the action and reserve the consequence for the ending. Use a droplet on a spiral shell twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Establish the broad silhouette with the tide line at sunset. Set a hermit crab’s eyestalks against a clear tonal boundary. Allow a small local movement against still reference points. Confine a droplet on a spiral shell to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. Frame a low Higgsfield close-up as a crab retreats from a wave and extends eyes before legs as it recedes. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Drop a grain of sand as the first eye emerges and turn the other toward the receding wave.

**Framing**　Let the action motivate framing. Observe a hermit crab’s eyestalks steadily until movement warrants a change. Give extra lead room and reduce reframing around the tide line at sunset. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Pose preparation, the action peak and release so the intent reads in silhouette. Lead with a glance or small weight shift, then carry the movement into limbs and accessories. Maintain proportions, features, wardrobe and palette. Lock contacts and transfer weight through supports. Delay the return of flexible parts and leave just breathing or a blink at rest. Save expression changes for meaningful instants.

**Specific checks**　Weight the shell toward the rear and plant feet before dragging it. Reflect both eyes in the retreating film of water.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a droplet on a spiral shell and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Build an audible pulse around foam breaking into tiny bubbles. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. Two sideways steps drag a shallow curve through wet sand. Bring back a droplet on a spiral shell as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-63"></a>

## 63 · Beach Ride in 4,091 Bytes

A 4,091-byte pixel animation follows a pelican cycling along the beach. Its red scarf matches the bike, whose wheels reflect in the wet sand. White flecks of surf, a setting sun and a palm silhouette complete the background.

[@janekm · View original post on X ↗](https://x.com/janekm/status/2131500507428524121)

[<img src="covers/2131500507428524121.webp" alt="Beach Ride in 4,091 Bytes" width="720">](https://x.com/janekm/status/2131500507428524121)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:540 landscape demonstration for “Beach Ride in 4,091 Bytes”. Begin with a question of scale. Show a red pixel bicycle fork without fully revealing the surroundings. Introduce the setting sun on the horizon so the relative sizes, directions and distances supply the answer.

**Opening frame**　Establish the broad silhouette with the setting sun on the horizon. Set a red pixel bicycle fork against a clear tonal boundary. Allow a small local movement against still reference points. Confine pixel reflections below the wheels to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Target 4091 bytes for a pelican ride and scroll the beach by the driven wheel’s travel per pedal cycle. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Scroll surf, sand and distant islands in three bands and break the wheel reflection at the tide line.

**Framing**　Show a complete run with a red pixel bicycle fork and the setting sun on the horizon in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Start with a minimal working program and verify behavior on sparse shapes before increasing sample density. Separate time, position and color. Drive animation by elapsed time so different refresh rates preserve the period. Favor equations and seeded sequences, keeping thin lines continuous when scaled. If the title gives a byte budget, build and measure the final file, list included assets and report any overrun. Treat an unmeasured size as a target.

**Specific checks**　Lock the pixel grid and palette, turn matching wheels at equal rates and count palette and sound in the size.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep pixel reflections below the wheels distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Build an audible pulse around a short square-wave interval. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　A palm hides the loop seam and restores the same pose. Align start and end phases and compare positions and velocities three frames either side of the seam. Run three cycles with no repeated frame or jump in speed. Retain pixel reflections below the wheels as a reference for the next change.

</details>

<a name="video-64"></a>

## 64 · A Boat in the Mist · Blender

A small boat enters a foggy passage between cliffs in Blender. The hull and mast stay sharp while distant rock faces dissolve into gray mist. A patch of light at the far end suggests where the boat is headed.

[@0xDeniAi · View original post on X ↗](https://x.com/0xDeniAi/status/2131534554733093182)

[<img src="covers/2131534554733093182.webp" alt="A Boat in the Mist · Blender" width="720">](https://x.com/0xDeniAi/status/2131534554733093182)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:720 square sequence based on “A Boat in the Mist · Blender”. Set the viewer where they can read a bow rope above the swell, using two cliffs in heavy fog for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give a bow rope above the swell and two cliffs in heavy fog separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, pale daylight from a narrow pass, through the order in which the three become apparent.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. In Blender send a boat through a gorge with gentle pitch and mist parting behind the stern. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Veer right beside a vertical fissure and sweep mist across the bow to uncover low rocks.

**Framing**　Use two cliffs in heavy fog as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare a bow rope above the swell before and after the change.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise.

**Specific checks**　Separate mist depths at the cliffs, preserve fine mast lines against pale fog and dissolve the wake into gray water.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep pale daylight from a narrow pass distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath a foghorn echoing between cliffs. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. A buoy appears beyond the narrowest point. Bring back pale daylight from a narrow pass as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-65"></a>

## 65 · The Center of the World

The Center of the World isolates a city intersection from above. Rooftop vents, crosswalks and storefronts resemble a scale model, with a red train crossing the foreground. The district ends against a dark background.

[@TedSpare · View original post on X ↗](https://x.com/TedSpare/status/2131498788670050444)

[<img src="covers/2131498788670050444.webp" alt="The Center of the World" width="720">](https://x.com/TedSpare/status/2131498788670050444)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:479 landscape demonstration for “The Center of the World”. Begin with a question of scale. Show a fan on a miniature rooftop without fully revealing the surroundings. Introduce two rows of shops beyond a corner so the relative sizes, directions and distances supply the answer.

**Opening frame**　Establish the broad silhouette with two rows of shops beyond a corner. Set a fan on a miniature rooftop against a clear tonal boundary. Allow a small local movement against still reference points. Confine a red signal beside a crosswalk to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. Send a red train through the crossing while traffic queues by lane and pedestrians wait for their signal. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Bring a miniature shopper with a yellow bag to the red light and cross to the shop on green.

**Framing**　Show a complete run with a fan on a miniature rooftop and two rows of shops beyond a corner in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　List simulated objects and their changing states, then advance them on a single clock. Keep stable identities through crossings, occlusion and offscreen time. Pick a visible quantity to track and synchronize its reading with motion. Pause positions and time together and resume from that point. Repeat twice to verify key moments and identify illustrative data as simulated rather than measured.

**Specific checks**　Change the crossing signal after the train clears. Leave the area beyond the miniature corner uncluttered.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a red signal beside a crosswalk distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath a pulsing railway crossing bell. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. Traffic resumes as the last pedestrian reaches the curb. Echo the initial view of a fan on a miniature rooftop while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-66"></a>

## 66 · Procedural Tree Editor · Three.js

A procedural Three.js tree editor puts the tree between a preset list and a panel of adjustable parameters. Follow the trunk out through smaller branches to see how clusters of leaves build up the shape of the canopy.

[@SamGCoder · View original post on X ↗](https://x.com/SamGCoder/status/2131500954109489213)

[<img src="covers/2131500954109489213.webp" alt="Procedural Tree Editor · Three.js" width="720">](https://x.com/SamGCoder/status/2131500954109489213)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:386 landscape moving-image piece titled “Procedural Tree Editor · Three.js”. Introduce the first fork of a trunk first, then show the spatial relationship with tree presets in the left panel. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Give the first fork of a trunk and tree presets in the left panel separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, pale background between leaf clusters, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Lock the random seed in a Three.js editor and adjust branch angle before canopy density to isolate each effect. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Sweep branch angle from 25 to 45 degrees and back while keeping the same low branch identifiable.

**Framing**　Show a complete run with the first fork of a trunk and tree presets in the left panel in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build working controls before recording the workflow. Bind selection, values and preview to one state and give feedback beside the control being used. Change one thing at a time with room to compare before and after. Typeset labels in the interface and verify glyphs and units. Distinguish selected and hover states. Empty clicks must leave the state alone. Repeat from the initial state and verify the same inputs give the same result.

**Specific checks**　Keep the root fixed, attach branches to parents and export the seed plus both slider values.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep pale background between leaf clusters distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath a slider passing scale marks. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. Undo density and export parameters so reloading restores the branch positions. Reduce secondary movement to one relevant detail and check orientation against the original view of tree presets in the left panel. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-67"></a>

## 67 · VERTICAL · Building a Tower

VERTICAL cuts away the facade of a skyscraper so players can inspect several floors at once. Rooms vary from level to level, with greenery on the roof. Figures appear above the tower and management controls below.

[@rpnickson · View original post on X ↗](https://x.com/rpnickson/status/2131504090370970072)

[<img src="covers/2131504090370970072.webp" alt="VERTICAL · Building a Tower" width="405">](https://x.com/rpnickson/status/2131504090370970072)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 675:1200 portrait demonstration for “VERTICAL · Building a Tower”. Begin with a question of scale. Show lobby elevator doors without fully revealing the surroundings. Introduce treetops in a rooftop garden so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give lobby elevator doors and treetops in a rooftop garden separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, warm windows on a new floor, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Use a virtual budget in a portrait management game to build an office and follow construction, occupancy and elevator traffic. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Hold the construction floor as its translucent preview becomes finished windows and the first tenant arrives by lift.

**Framing**　Show a complete run with lobby elevator doors and treetops in a rooftop garden in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build working controls before recording the workflow. Bind selection, values and preview to one state and give feedback beside the control being used. Change one thing at a time with room to compare before and after. Typeset labels in the interface and verify glyphs and units. Distinguish selected and hover states. Empty clicks must leave the state alone. Repeat from the initial state and verify the same inputs give the same result.

**Specific checks**　Charge construction once and credit rent after occupation. Match elevator stops to the office floor.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with warm windows on a new floor and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Build an audible pulse around an elevator arrival chime. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. Open the ledger to reconcile the cost, first rent and balance. Bring back warm windows on a new floor as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-68"></a>

## 68 · Wings in Monochrome

These wings use only black and white. Dense points of light gather in the middle and spread into translucent arcs toward either side. The tips almost disappear into the background, giving the wings a sense of curvature and depth.

[@sound4movement · View original post on X ↗](https://x.com/sound4movement/status/2131474322871255285)

[<img src="covers/2131474322871255285.webp" alt="Wings in Monochrome" width="720">](https://x.com/sound4movement/status/2131474322871255285)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “Wings in Monochrome”. Show the crucial detail before the action and reserve the consequence for the ending. Use a silver band along dense arcs twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give white points where the wings meet and tips dissolving into black separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, a silver band along dense arcs, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Spread two particle sets along opposing splines with the roots rising before the tips, entirely in grayscale. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Delay a few points near the root relative to the outer layer to form two distinct curvatures.

**Framing**　Show a complete run with white points where the wings meet and tips dissolving into black in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Start with a minimal working program and verify behavior on sparse shapes before increasing sample density. Separate time, position and color. Drive animation by elapsed time so different refresh rates preserve the period. Favor equations and seeded sequences, keeping thin lines continuous when scaled. Resolve line crossings by depth with smooth opacity transitions to preserve fine contours.

**Specific checks**　Use point density for shading and preserve central negative space. Avoid chromatic fringes and a full-frame haze.

**Light and contrast**　Use a silver band along dense arcs as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath a fine brush sweeping taut paper. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　The points form one central stroke before opening again on their paths. Align start and end phases and compare positions and velocities three frames either side of the seam. Run three cycles with no repeated frame or jump in speed. Retain a silver band along dense arcs as a reference for the next change.

</details>

<a name="video-69"></a>

## 69 · Eight Web Design Experiments

Eight web experiments appear in a two-row gallery. A sailing ship, abstract light trails, oversized type, a pixel game and a perfume presentation sit side by side. Each thumbnail takes a distinct approach to color, typography and composition.

[@nayuengin · View original post on X ↗](https://x.com/nayuengin/status/2131523629599068393)

[<img src="covers/2131523629599068393.webp" alt="Eight Web Design Experiments" width="720">](https://x.com/nayuengin/status/2131523629599068393)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “Eight Web Design Experiments”. Set the viewer where they can read the first sailing thumbnail, using a perfume study at the bottom right for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Establish the broad silhouette with a perfume study at the bottom right. Set the first sailing thumbnail against a clear tonal boundary. Allow a small local movement against still reference points. Confine a thin hover border to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Arrange eight original studies of sailing, light trails, type, jumping, vortices, knots, plants and perfume in two rows with distinct previews. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Move the ship with the cursor, settle letters in sequence and change the bottle lighting in the perfume study.

**Framing**　Show a complete run with the first sailing thumbnail and a perfume study at the bottom right in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build working controls before recording the workflow. Bind selection, values and preview to one state and give feedback beside the control being used. Change one thing at a time with room to compare before and after. Typeset labels in the interface and verify glyphs and units. Distinguish selected and hover states. Empty clicks must leave the state alone. Repeat from the initial state and verify the same inputs give the same result.

**Specific checks**　Give all eight studies different hover reactions and stop each on exit to prevent input conflicts.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a thin hover border distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Use eight pitched interface notes as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. Open the last study and return to the same focus and scroll position. Echo the initial view of the first sailing thumbnail while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-70"></a>

## 70 · Iced Americano · A Commercial in Code

A commercial coded for an iced Americano puts two ice cubes against a dark brown background. White highlights catch their edges, with bubbles and irregular textures visible inside. The vertical frame leaves room between the suspended cubes.

[@shenfanlaogou · View original post on X ↗](https://x.com/shenfanlaogou/status/2131550071242281022)

[<img src="covers/2131550071242281022.webp" alt="Iced Americano · A Commercial in Code" width="405">](https://x.com/shenfanlaogou/status/2131550071242281022)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 675:1200 portrait short for “Iced Americano · A Commercial in Code”. Show the crucial detail before the action and reserve the consequence for the ending. Use white strips on clear ice edges twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Establish the broad silhouette with a brown gradient behind a tall glass. Set bubbles trapped in an ice cube against a clear tonal boundary. Allow a small local movement against still reference points. Confine white strips on clear ice edges to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. Code two staggered ice drops into an iced Americano with a crown splash followed by coffee pressing against glass. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Focus on the rim at the second drop and follow one bead of coffee up and back before widening.

**Framing**　Let the action motivate framing. Observe bubbles trapped in an ice cube steadily until movement warrants a change. Give extra lead room and reduce reframing around a brown gradient behind a tall glass. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Choose a macro distance that resolves the material and check the silhouette in monochrome. Use a narrow soft source to describe curvature and a dark flag opposite it to control white edges. Bind tiny scratches, fibers or relief to the moving surface. Make one focus pull between two meaningful planes with a natural depth transition. Preserve color and texture even in the brightest region.

**Specific checks**　Displace coffee on entry and slow the cubes with buoyancy before resurfacing. Keep highlights continuous along the glass.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep white strips on clear ice edges distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Build an audible pulse around two distinct clinks against glass. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. Ice resurfaces and condensation runs past a blank label. Bring back white strips on clear ice edges as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-71"></a>

## 71 · Future City on a Rainy Night

Rain has soaked the street in this futuristic city. Warm shop windows sit below red and blue neon signs reflected on the pavement. Follow those reflections toward the distance to find walkways spanning the buildings.

[@nayuengin · View original post on X ↗](https://x.com/nayuengin/status/2131481616233193778)

[<img src="covers/2131481616233193778.webp" alt="Future City on a Rainy Night" width="720">](https://x.com/nayuengin/status/2131481616233193778)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “Future City on a Rainy Night”. Show the crucial detail before the action and reserve the consequence for the ending. Use blue neon diffused in rain twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give red signage reflected on wet paving a brief introduction with just two or three directional lines around it. Reveal a walkway above the street on a second layer and keep its location consistent. Bring in blue neon diffused in rain last so attention moves through the composition in three clear steps.

**Action and timing**　Allow a moment of anticipation before the action. Advance through a rainy street as a delivery cart turns out of an alley and splits the reflections. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Occlude the blue pavement light with the cart and catch the same sign in the window.

**Framing**　Guide attention from red signage reflected on wet paving toward a walkway above the street along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Lay out a continuous camera path with stable sight lines at departure, turn and arrival. Clear solid obstacles and let nearby objects briefly cover one side while keeping the route readable. Look toward the next destination before following it. Vary relative motion with distance so the background never slides as a single plane with the foreground. Ease to a stop and allow time to read the arrival.

**Specific checks**　Interrupt reflections on raised stone and extend them in puddles. Resolve near rain and soften distant contrast.

**Light and contrast**　Use blue neon diffused in rain as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath drops falling from an awning into a puddle. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. Water fills the tracks after the cart passes and the reflected walkway reconnects. Reduce secondary movement to one relevant detail and check orientation against the original view of a walkway above the street. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-72"></a>

## 72 · Night Drive · Blender

A low front-quarter angle frames a nighttime drive in Blender. Four round headlights face the camera and cast bright streaks on the wet road. The upper half of the vertical frame shows scattered lit windows above the car.

[@AmirMushich · View original post on X ↗](https://x.com/AmirMushich/status/2131539883302981912)

[<img src="covers/2131539883302981912.webp" alt="Night Drive · Blender" width="405">](https://x.com/AmirMushich/status/2131539883302981912)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 675:1200 portrait moving-image piece titled “Night Drive · Blender”. Introduce the outer lens of four round headlights first, then show the spatial relationship with scattered windows in tall buildings. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Locate the outer lens of four round headlights in the first frame and leave roughly one subject width of breathing room. Place scattered windows in tall buildings across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal two white streaks on wet pavement.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Track a car from a front quarter in Blender and let each passing streetlamp change the body reflections. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Fan spray along the front tire as it crosses a puddle and recover the lane reflection after the mist settles.

**Framing**　Show a complete run with the outer lens of four round headlights and scattered windows in tall buildings in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Use a continuous route and derive heading and speed from distance traveled. Show the approach, shift weight inward through the bend and straighten gradually. Conform contacts to the surface and compute wheel rotation from travel and diameter where applicable. Give the chase camera slight lag without losing the road. Derive speed, trails and timing from one simulation and clear the previous run on reset.

**Specific checks**　Hold tires against the road. Sweep lamps across the windshield and keep all four headlights at fixed spacing.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with two white streaks on wet pavement and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath tires hissing on a film of water. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. The car exits right and its reflection disappears a moment later. Reduce secondary movement to one relevant detail and check orientation against the original view of scattered windows in tall buildings. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-73"></a>

## 73 · The Old Summer Palace · Blender

This Blender reconstruction of the Old Summer Palace looks across the water from lotus height. Flowers overlap a stone bridge, and a central arch frames a red building on the far bank. The successive layers reveal the depth of the garden.

[@shenfanlaogou · View original post on X ↗](https://x.com/shenfanlaogou/status/2131538187952771177)

[<img src="covers/2131538187952771177.webp" alt="The Old Summer Palace · Blender" width="720">](https://x.com/shenfanlaogou/status/2131538187952771177)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:306 landscape moving-image piece titled “The Old Summer Palace · Blender”. Introduce lotus petals by a pond first, then show the spatial relationship with a red pavilion across the bridge. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Establish the broad silhouette with a red pavilion across the bridge. Set lotus petals by a pond against a clear tonal boundary. Allow a small local movement against still reference points. Confine reflected ripples under a stone arch to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Allow a moment of anticipation before the action. Create an interpretive Blender view of the Old Summer Palace and move past a lotus until an arch frames the roof. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Send a fish below the arch and disturb the reflected pavilion while the real building remains clear.

**Framing**　Use a red pavilion across the bridge as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare lotus petals by a pond before and after the change.

**Production**　Block out the space in gray at three depths. Establish scale with a recurring feature and check the spacing in perspective. Read the silhouette at thumbnail size before adding wear and seams. Vary roughness slightly across broad surfaces and allow neighboring structures to cast shadows on each other. Reflections must belong to the environment and backlit faces must retain thickness.

**Specific checks**　Pair arch and reflection into a near circle. Occlude the bridge with the lotus in depth and distort only the reflection with waves.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with reflected ripples under a stone arch and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath reeds whispering beside the pond. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. A petal crosses the bridge shadow as the eaves align with their reflection. Echo the initial view of lotus petals by a pond while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-74"></a>

## 74 · Bullet Time · A Three.js Reconstruction

A Three.js bullet-time reconstruction centers on a figure leaning backward. A reference inset sits above a timeline and comparison controls. The two views make differences in arm position and body balance easy to spot.

[@rpnickson · View original post on X ↗](https://x.com/rpnickson/status/2131531185922687160)

[<img src="covers/2131531185922687160.webp" alt="Bullet Time · A Three.js Reconstruction" width="720">](https://x.com/rpnickson/status/2131531185922687160)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:450 landscape sequence based on “Bullet Time · A Three.js Reconstruction”. Set the viewer where they can read a contemporary dancer’s raised wrist, using a grid on a rehearsal wall for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give a contemporary dancer’s raised wrist a brief introduction with just two or three directional lines around it. Reveal a grid on a rehearsal wall on a second layer and keep its location consistent. Bring in suspended highlights on droplets last so attention moves through the composition in three clear steps.

**Action and timing**　Show the central changes in their causal order. Design original Three.js choreography, slow a backward bend to one tenth speed and orbit halfway with a real-time inset. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Trace an arc with the wrist before the bend and reveal the widening gap between droplets and fingers in profile.

**Framing**　Guide attention from a contemporary dancer’s raised wrist toward a grid on a rehearsal wall along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Pose preparation, the action peak and release so the intent reads in silhouette. Lead with a glance or small weight shift, then carry the movement into limbs and accessories. Maintain proportions, features, wardrobe and palette. Lock contacts and transfer weight through supports. Delay the return of flexible parts and leave just breathing or a blink at rest. Save expression changes for meaningful instants.

**Specific checks**　Ground both feet securely. Use the same original movement data in the inset and main view at different playback rates.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep suspended highlights on droplets distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath a gradually stretched shoe contact. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. Resume normal speed as the dancer stands and align both timelines at the final pose. Bring back suspended highlights on droplets as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-75"></a>

## 75 · Spacecraft in Three.js and WebGL2

This Three.js and WebGL2 short looks forward from behind a spacecraft. Twin blue exhaust trails extend past detailed engine housings and wings. Dense metal structures ahead give a sense of how close the craft is flying to a larger installation.

[@RezAIT00 · View original post on X ↗](https://x.com/RezAIT00/status/2131537596882825381)

[<img src="covers/2131537596882825381.webp" alt="Spacecraft in Three.js and WebGL2" width="576">](https://x.com/RezAIT00/status/2131537596882825381)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:900 portrait demonstration for “Spacecraft in Three.js and WebGL2”. Begin with a question of scale. Show cooling fins on twin engines without fully revealing the surroundings. Introduce a circular orbital gateway so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give cooling fins on twin engines a brief introduction with just two or three directional lines around it. Reveal a circular orbital gateway on a second layer and keep its location consistent. Bring in twin blue-white plumes last so attention moves through the composition in three clear steps.

**Action and timing**　Prepare the main event with an explicit cue. Follow an original research vessel from behind in Three.js and WebGL2 as it banks through the station ring. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Pass portside through a docking light and transfer the wing shadow to the ring wall to reveal clearance.

**Framing**　Use a circular orbital gateway as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare cooling fins on twin engines before and after the change.

**Production**　Lay out a continuous camera path with stable sight lines at departure, turn and arrival. Clear solid obstacles and let nearby objects briefly cover one side while keeping the route readable. Look toward the next destination before following it. Vary relative motion with distance so the background never slides as a single plane with the foreground. Ease to a stop and allow time to read the arrival.

**Specific checks**　Keep visible clearance between vessel and ring. Convey outside motion through equipment vibrations heard in the cabin.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep twin blue-white plumes distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath a falling motor pitch inside the cabin. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. Dim the engines and coast into a bright docking bay. Reduce secondary movement to one relevant detail and check orientation against the original view of a circular orbital gateway. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-76"></a>

## 76 · Miss My Train · A Song by Astra

Miss My Train sets the song title against a huge setting sun. A train with illuminated windows crosses the city skyline as streaks of light pass overhead. Orange clouds fade into purple at the boundary between day and night.

[@Angaisb_ · View original post on X ↗](https://x.com/Angaisb_/status/2131526410712006656)

[<img src="covers/2131526410712006656.webp" alt="Miss My Train · A Song by Astra" width="720">](https://x.com/Angaisb_/status/2131526410712006656)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “Miss My Train · A Song by Astra”. Set the viewer where they can read warm lamps passing inside windows, using a giant sun behind the skyline for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Establish the broad silhouette with a giant sun behind the skyline. Set warm lamps passing inside windows against a clear tonal boundary. Allow a small local movement against still reference points. Confine an orange line along the rail to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Create an original score concept for Miss My Train, bringing the train in during the intro and matching the drums to the windows with a single title reveal. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Set the title in open sky before the train, then fade it as the first carriage brings in the light rhythm.

**Framing**　Guide attention from warm lamps passing inside windows toward a giant sun behind the skyline along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Pass evenly spaced windows by a station sign and typeset the title separately, using no existing lyrics or recordings.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with an orange line along the rail and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use wheels beating across rail joints as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Move from action into aftermath. The final car leaves an empty platform at dusk. Bring back an orange line along the rail as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-77"></a>

## 77 · Mecha Battle · A Code Animation

This coded mecha battle opens up the detail of a robot’s face in close-up. Cyan eyes glow between white armor panels beneath gold fins. Reflections and dark seams reveal how the pieces of the face fit together.

[@AiBattle_ · View original post on X ↗](https://x.com/AiBattle_/status/2131493531911090261)

[<img src="covers/2131493531911090261.webp" alt="Mecha Battle · A Code Animation" width="720">](https://x.com/AiBattle_/status/2131493531911090261)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Mecha Battle · A Code Animation”. Begin with a question of scale. Show panel seams on a white robot mask without fully revealing the surroundings. Introduce a red robot across an arena so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give panel seams on a white robot mask a brief introduction with just two or three directional lines around it. Reveal a red robot across an arena on a second layer and keep its location consistent. Bring in cyan eyes reflected on armor last so attention moves through the composition in three clear steps.

**Action and timing**　Allow a moment of anticipation before the action. Code two original competition robots contesting a luminous ball as one pivots to catch and the other slides across. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Turn white eye lights toward the incoming ball as the red robot shifts its footing and keep the ball visible.

**Framing**　Let the action motivate framing. Observe panel seams on a white robot mask steadily until movement warrants a change. Give extra lead room and reduce reframing around a red robot across an arena. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Map parent links, axes, travel and stops. Give the driving motion a visible cause and transfer displacement through the connected parts. Keep rigid shells constant in size while allowing cables and hanging pieces to lag. Slow into contact before applying load and leave slight play on return. Review the most complex motion in slow playback for intersections, gaps and unsupported rotation.

**Specific checks**　Curl fingers and retract elbows to convey weight. Count a score once after the ball passes fully through the hoop.

**Light and contrast**　Use cyan eyes reflected on armor as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath heavy joints locking in place. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. The ball enters a scoring hoop and the robots retract their hands and bow. Echo the initial view of panel seams on a white robot mask while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-78"></a>

## 78 · Rose Window · A Town in the Light

Rose Window looks down on a riverside town. Bridges link rows of steep-roofed houses on either bank. Red and blue light fall on opposite sides of the street and meet in stained-glass patterns on the water.

[@RezAIT00 · View original post on X ↗](https://x.com/RezAIT00/status/2131505461593792514)

[<img src="covers/2131505461593792514.webp" alt="Rose Window · A Town in the Light" width="576">](https://x.com/RezAIT00/status/2131505461593792514)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:900 portrait moving-image piece titled “Rose Window · A Town in the Light”. Introduce colored glass motifs on a bridge first, then show the spatial relationship with pointed roofs at the far end. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Establish the broad silhouette with pointed roofs at the far end. Set colored glass motifs on a bridge against a clear tonal boundary. Allow a small local movement against still reference points. Confine overlapping red and blue reflections to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. Fly over three bridges along a canal as a new row of windows lights up at each crossing. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Follow a lantern bearer across the bridge until the lamp overlaps a red pattern in the water from above.

**Framing**　Let the action motivate framing. Observe colored glass motifs on a bridge steadily until movement warrants a change. Give extra lead room and reduce reframing around pointed roofs at the far end. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Block out the space in gray at three depths. Establish scale with a recurring feature and check the spacing in perspective. Read the silhouette at thumbnail size before adding wear and seams. Vary roughness slightly across broad surfaces and allow neighboring structures to cast shadows on each other. Reflections must belong to the environment and backlit faces must retain thickness.

**Specific checks**　Use an arch, flat span and covered bridge. Let the river vary naturally and align the rose pattern from one angle.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with overlapping red and blue reflections and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use three bells at different distances as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. Look straight down at the last bridge as reflections briefly form a rose window. Reduce secondary movement to one relevant detail and check orientation against the original view of pointed roofs at the far end. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-79"></a>

## 79 · Pinball City

A giant glass marble sits in a neon street in Pinball City. Curved bands of light reflect from its surface while the buildings behind it appear distorted through the glass. Tiny pedestrians and vehicles establish its enormous size.

[@RezAIT00 · View original post on X ↗](https://x.com/RezAIT00/status/2131486393125700094)

[<img src="covers/2131486393125700094.webp" alt="Pinball City" width="576">](https://x.com/RezAIT00/status/2131486393125700094)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:900 portrait sequence based on “Pinball City”. Set the viewer where they can read scratches on a clear marble, using a domed neon building for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give scratches on a clear marble and a domed neon building separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, inverted pink lights inside glass, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Roll a giant marble down a curved street as reflections pass over the top and refracted buildings move inside. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Match a distorted lamp inside the marble to the real post at the rim and separate them as it rolls.

**Framing**　Find a composition that holds both scratches on a clear marble and a domed neon building before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Choose a macro distance that resolves the material and check the silhouette in monochrome. Use a narrow soft source to describe curvature and a dark flag opposite it to control white edges. Bind tiny scratches, fibers or relief to the moving surface. Make one focus pull between two meaningful planes with a natural depth transition. Preserve color and texture even in the brightest region.

**Specific checks**　Rotate scratches with the marble, vary reflections with angle and preserve the curved inverted view through it.

**Light and contrast**　Use inverted pink lights inside glass as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Use a glass ball rumbling over paving as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Move from action into aftermath. The marble rests in a socket and distorted lamps become still. Bring back inverted pink lights inside glass as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-80"></a>

## 80 · Dreamcast-Era Streets · Three.js

This Three.js walk evokes Dreamcast-era games. From behind the character, the view looks down a flight of steps toward trees and low houses. Angular roofs, grainy ground textures and simple character shapes give the street its period look.

[@alexfredo87 · View original post on X ↗](https://x.com/alexfredo87/status/2131530143692636231)

[<img src="covers/2131530143692636231.webp" alt="Dreamcast-Era Streets · Three.js" width="720">](https://x.com/alexfredo87/status/2131530143692636231)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “Dreamcast-Era Streets · Three.js”. Set the viewer where they can read an original number patch on a vest, using flat-roofed houses below the steps for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Establish the broad silhouette with flat-roofed houses below the steps. Set an original number patch on a vest against a clear tonal boundary. Allow a small local movement against still reference points. Confine low-resolution flecks of light to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Allow a moment of anticipation before the action. Build a retro low-poly Three.js district with a follow camera that shortens near walls as the player descends into shade. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Bend the knees at the final step and reveal an old car under a tree at left as a return landmark.

**Framing**　Show a complete run with an original number patch on a vest and flat-roofed houses below the steps in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Use an original walker and district with coarse paving and low-poly roofs. Keep nearby texture patterns stable.

**Light and contrast**　Use low-resolution flecks of light as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around old sneakers landing on stone steps. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. Look up at the corner rooftops with stable silhouettes and grainy textures. Echo the initial view of an original number patch on a vest while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

---

[01 – 20](#set-1)　·　[21 – 40](#set-21)　·　[41 – 60](#set-41)　·　[61 – 80](#set-61)　·　[81 – 100](#set-81)

<a name="set-81"></a>

<a name="video-81"></a>

## 81 · Tall Ship on a Stormy Sea

A tall ship crosses rough water at night. Heavy clouds almost merge with the waves, leaving the sails barely visible. A few warm cabin lights mark the position of the hull in the blue darkness.

[@nayuengin · View original post on X ↗](https://x.com/nayuengin/status/2131482349670166902)

[<img src="covers/2131482349670166902.webp" alt="Tall Ship on a Stormy Sea" width="720">](https://x.com/nayuengin/status/2131482349670166902)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “Tall Ship on a Stormy Sea”. Begin with a question of scale. Show taut seams on wet canvas without fully revealing the surroundings. Introduce the horizon below storm clouds so the relative sizes, directions and distances supply the answer.

**Opening frame**　Establish the broad silhouette with the horizon below storm clouds. Set taut seams on wet canvas against a clear tonal boundary. Allow a small local movement against still reference points. Confine faint yellow cabin windows to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. Crosswind fills the sail and the bow climbs a swell as spray parts outside the rails. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Let the bow obscure the horizon at the crest and reveal faint light through cloud behind the mast in the trough.

**Framing**　Use the horizon below storm clouds as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare taut seams on wet canvas before and after the change.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise.

**Specific checks**　Roll the mast with the hull, change sail curvature under tension and offset the timing of near and far crests.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep faint yellow cabin windows distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Build an audible pulse around strained ropes creaking. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. The ship descends into a trough and deck lamps return through mist. Bring back faint yellow cabin windows as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-82"></a>

## 82 · A Waterfall Made of Dots

A field of dots depicts a waterfall dropping from a high cliff. Sunset catches the narrow stream, turning it fiery orange against shaded rock. Pine silhouettes in the foreground help convey the height of the fall.

[@pritopian · View original post on X ↗](https://x.com/pritopian/status/2131487485473755181)

[<img src="covers/2131487485473755181.webp" alt="A Waterfall Made of Dots" width="720">](https://x.com/pritopian/status/2131487485473755181)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “A Waterfall Made of Dots”. Begin with a question of scale. Show windblown dots at a waterfall’s edge without fully revealing the surroundings. Introduce pines along the cliff top so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give windblown dots at a waterfall’s edge and pines along the cliff top separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, a line of orange water at sunset, through the order in which the three become apparent.

**Action and timing**　Allow a moment of anticipation before the action. Use stippled particles for falling water and spray while the sunlit band shrinks from the rim to halfway down. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Track the brightest dots down the fall, narrowing to a line and dispersing at a rock shelf.

**Framing**　Show a complete run with windblown dots at a waterfall’s edge and pines along the cliff top in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Start with a minimal working program and verify behavior on sparse shapes before increasing sample density. Separate time, position and color. Drive animation by elapsed time so different refresh rates preserve the period. Favor equations and seeded sequences, keeping thin lines continuous when scaled. If the title gives a byte budget, build and measure the final file, list included assets and report any overrun. Treat an unmeasured size as a target.

**Specific checks**　Build waterfall thickness with dot density, scatter spray and preserve cliff striations. Keep the orange reflective, not molten.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a line of orange water at sunset and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use a cascade reverberating through the valley as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. The last gold flecks disappear into a cool blue valley. Reduce secondary movement to one relevant detail and check orientation against the original view of pines along the cliff top. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-83"></a>

## 83 · A Tree-Lined Neighborhood · Blender

This Blender scene looks down through the treetops onto a winding residential road. Foliage hides parts of the roofs and casts shadows over the pavement. Beyond the cars and trees, hills rise behind the neighborhood.

[@leodev · View original post on X ↗](https://x.com/leodev/status/2131538684738421025)

[<img src="covers/2131538684738421025.webp" alt="A Tree-Lined Neighborhood · Blender" width="405">](https://x.com/leodev/status/2131538684738421025)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 675:1200 portrait short for “A Tree-Lined Neighborhood · Blender”. Show the crucial detail before the action and reserve the consequence for the ending. Use dappled road shadows twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give a nearby branch moving in wind and a hill beyond the neighborhood separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, dappled road shadows, through the order in which the three become apparent.

**Action and timing**　Allow a moment of anticipation before the action. Descend over a winding road in Blender and glimpse a car between successive tree crowns. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Ease a car out of a parking spot and show only a roof glint through the high canopy before revealing it again.

**Framing**　Let the action motivate framing. Observe a nearby branch moving in wind steadily until movement warrants a change. Give extra lead room and reduce reframing around a hill beyond the neighborhood. Even at the fastest instant a still frame should reveal the subject’s orientation and position.

**Production**　Lay out a continuous camera path with stable sight lines at departure, turn and arrival. Clear solid obstacles and let nearby objects briefly cover one side while keeping the route readable. Look toward the next destination before following it. Vary relative motion with distance so the background never slides as a single plane with the foreground. Ease to a stop and allow time to read the arrival.

**Specific checks**　Vary canopy height beside the road. Restore the car at the position reached during occlusion.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with dappled road shadows and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath leaves brushing together. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. The car stops at a fork and the camera clears the trees to reveal the roofs. Bring back dappled road shadows as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-84"></a>

## 84 · Character Rigging and Walk Cycles

Four characters appear side by side in this rigging and walk-cycle study. Clothing, packs and body proportions vary across the lineup. Comparing shoulders, arms and knees reveals how far each character leans into a step.

[@notf · View original post on X ↗](https://x.com/notf/status/2131508229654130951)

[<img src="covers/2131508229654130951.webp" alt="Character Rigging and Walk Cycles" width="720">](https://x.com/notf/status/2131508229654130951)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:328 landscape sequence based on “Character Rigging and Walk Cycles”. Set the viewer where they can read the sole meeting the floor, using a shared height scale for four walkers for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give the sole meeting the floor a brief introduction with just two or three directional lines around it. Reveal a shared height scale for four walkers on a second layer and keep its location consistent. Bring in a hip balance marker last so attention moves through the composition in three clear steps.

**Action and timing**　Prepare the main event with an explicit cue. Animate four original walkers in sync, empty-handed, backpacked, carrying a bag and tired, with an overlay of foot contacts. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Mark simultaneous right-foot contact and compare opposing shoulder and hip rotation on the next step.

**Framing**　Show a complete run with the sole meeting the floor and a shared height scale for four walkers in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　List simulated objects and their changing states, then advance them on a single clock. Keep stable identities through crossings, occlusion and offscreen time. Pick a visible quantity to track and synchronize its reading with motion. Pause positions and time together and resume from that point. Repeat twice to verify key moments and identify illustrative data as simulated rather than measured.

**Specific checks**　Share a ground ruler and beat grid. Bind the pack to the shoulders and reduce arm swing on the carrying side.

**Light and contrast**　Use a hip balance marker as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around four different footfall tones. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. Align them and freeze just before toe-off to compare weight distribution. Bring back a hip balance marker as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-85"></a>

## 85 · Snow on West Lake

A covered boat with warm lights passes a stone bridge on snowy West Lake. A red umbrella stands out on the bridge. Red blossoms in the foreground and a snow-covered pavilion beyond frame the cool blue water.

[@zhang_baoqing · View original post on X ↗](https://x.com/zhang_baoqing/status/2131515578599022765)

[<img src="covers/2131515578599022765.webp" alt="Snow on West Lake" width="720">](https://x.com/zhang_baoqing/status/2131515578599022765)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:405 landscape short for “Snow on West Lake”. Show the crucial detail before the action and reserve the consequence for the ending. Use a covered boat’s lantern reflected on water twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give a red plum blossom a brief introduction with just two or three directional lines around it. Reveal a snowy bridge and pavilion on a second layer and keep its location consistent. Bring in a covered boat’s lantern reflected on water last so attention moves through the composition in three clear steps.

**Action and timing**　Allow a moment of anticipation before the action. Guide a boat under a West Lake arch as a red umbrella crosses and snow slips from a branch. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Land a petal on the water and nudge it with the oar’s wake toward fading lamp reflections under the bridge.

**Framing**　Find a composition that holds both a red plum blossom and a snowy bridge and pavilion before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise.

**Specific checks**　Scale walkers to the parapet and light the underside of the bridge as the boat enters, fading as it departs.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a covered boat’s lantern reflected on water distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Use water dripping from a lifted oar as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　End on this image. Ripples carry the lantern color to shore after the stern passes. Echo the initial view of a red plum blossom while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-86"></a>

## 86 · Storm from Orbit · Three.js

This Three.js scene looks down from orbit. White cloud bands spiral into a distinct eye and spread across much of the visible ocean. The curved horizon and a thin blue atmospheric rim show the scale of the storm.

[@camperaigg · View original post on X ↗](https://x.com/camperaigg/status/2131507834009584072)

[<img src="covers/2131507834009584072.webp" alt="Storm from Orbit · Three.js" width="720">](https://x.com/camperaigg/status/2131507834009584072)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “Storm from Orbit · Three.js”. Set the viewer where they can read Earth’s thin atmospheric rim, using a distant star field for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Locate Earth’s thin atmospheric rim in the first frame and leave roughly one subject width of breathing room. Place a distant star field across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal a sunlit eyewall.

**Action and timing**　Show the central changes in their causal order. Glide tangentially in a Three.js orbital view with illustrative cloud bands rotating at distinct rates. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Maintain orbital speed over the eye and show the crossing through a change in cloud curvature.

**Framing**　Use a distant star field as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare Earth’s thin atmospheric rim before and after the change.

**Production**　Choose a scale of observation. Separate distant layers so near features show parallax and remote backgrounds respond mainly to orientation. Bridge scales with recurring shapes or direction without suddenly enlarging distant objects. Keep distinct inner and outer luminous regions without clipping the rim. Treat compressed time and scale in cosmic, mythical or microscopic imagery as interpretation and omit unsupported measurements.

**Specific checks**　Keep volume around the eye and compress distant clouds in perspective. Do not label the simulated storm as a real event.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a sunlit eyewall distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Use a quiet cabin ventilation hum as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. Center the eye as a coastline appears through a gap below. Reduce secondary movement to one relevant detail and check orientation against the original view of a distant star field. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-87"></a>

## 87 · Chongqing · A City on a Rubik’s Cube

Chongqing at night fits inside a Rubik’s Cube. Each tier contains illuminated buildings, storefronts and roads, with skyscrapers rising from the top. The stacked rows echo the changes in elevation across the hillside city.

[@mylifcc · View original post on X ↗](https://x.com/mylifcc/status/2131479165413245259)

[<img src="covers/2131479165413245259.webp" alt="Chongqing · A City on a Rubik’s Cube" width="720">](https://x.com/mylifcc/status/2131479165413245259)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:313 landscape moving-image piece titled “Chongqing · A City on a Rubik’s Cube”. Introduce a storefront on the lowest tier first, then show the spatial relationship with Chongqing towers on the top. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Establish the broad silhouette with Chongqing towers on the top. Set a storefront on the lowest tier against a clear tonal boundary. Allow a small local movement against still reference points. Confine warm traffic lights on ramps to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. Build an imagined three-tier hillside city and reconnect two ramps with a quarter turn of the middle layer. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Stop the bus at the line and let lights connect along both ramps before it moves.

**Framing**　Use Chongqing towers on the top as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare a storefront on the lowest tier before and after the change.

**Production**　Map parent links, axes, travel and stops. Give the driving motion a visible cause and transfer displacement through the connected parts. Keep rigid shells constant in size while allowing cables and hanging pieces to lag. Slow into contact before applying load and leave slight play on return. Review the most complex motion in slow playback for intersections, gaps and unsupported rotation.

**Specific checks**　Pause vehicles while the tier moves, reconnect only when roads align and keep buildings within their own blocks.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep warm traffic lights on ramps distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath a cube clicking into alignment. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. A minibus climbs from the bottom to a rooftop lookout. Bring back warm traffic lights on ramps as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-88"></a>

## 88 · A Coastal Golf Course

A coastal golf game puts the tee beside a cliff. A lighthouse across the inlet and a distant red flag give the player landmarks for lining up the shot. Swing controls sit beneath an unobstructed view of the course.

[@johnfurr538500 · View original post on X ↗](https://x.com/johnfurr538500/status/2131501203842371800)

[<img src="covers/2131501203842371800.webp" alt="A Coastal Golf Course" width="720">](https://x.com/johnfurr538500/status/2131501203842371800)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:467 landscape demonstration for “A Coastal Golf Course”. Begin with a question of scale. Show a white golf ball on grass without fully revealing the surroundings. Introduce a lighthouse across the bay so the relative sizes, directions and distances supply the answer.

**Opening frame**　Establish the broad silhouette with a lighthouse across the bay. Set a white golf ball on grass against a clear tonal boundary. Allow a small local movement against still reference points. Confine the long shadow of a red flag to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. Read the wind and release a power bar for a swing that sends the camera after the ball across coastal grass. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Silhouette the ball against the lighthouse and reveal its moving shadow over the landing patch.

**Framing**　Show a complete run with a white golf ball on grass and a lighthouse across the bay in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Hold the ball until impact, apply turf resistance on landing and derive distance from current ball and flag positions.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep the long shadow of a red flag distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath the crisp tap of club on ball. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. The ball bounces twice and stops as the distance to the flag updates. Reduce secondary movement to one relevant detail and check orientation against the original view of a lighthouse across the bay. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-89"></a>

## 89 · An Astronaut at the Edge of a Black Hole

An astronaut in yellow hovers above a platform with a turquoise glow underfoot. A bright ring outlines the black hole ahead, beside a broad sweep of luminous matter. Cables along the platform draw the eye into the sky.

[@ZSS_HK · View original post on X ↗](https://x.com/ZSS_HK/status/2131530287490486357)

[<img src="covers/2131530287490486357.webp" alt="An Astronaut at the Edge of a Black Hole" width="720">](https://x.com/ZSS_HK/status/2131530287490486357)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:338 landscape short for “An Astronaut at the Edge of a Black Hole”. Show the crucial detail before the action and reserve the consequence for the ending. Use cyan guide lines on a platform twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give the curved visor of a yellow suit and a distant black hole ring separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, cyan guide lines on a platform, through the order in which the three become apparent.

**Action and timing**　Allow a moment of anticipation before the action. Float an astronaut away from the deck as a tether extends and the reflected ring shifts with a turn of the head. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Start the ring reflection on the left of the visor and flatten it slightly toward the right as the astronaut turns.

**Framing**　Find a composition that holds both the curved visor of a yellow suit and a distant black hole ring before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Choose a scale of observation. Separate distant layers so near features show parallax and remote backgrounds respond mainly to orientation. Bridge scales with recurring shapes or direction without suddenly enlarging distant objects. Keep distinct inner and outer luminous regions without clipping the rim. Treat compressed time and scale in cosmic, mythical or microscopic imagery as interpretation and omit unsupported measurements.

**Specific checks**　Keep a fixed tether length with slack stored in an arc. Use an illustrative distant ring and preserve the astronaut’s scale.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with cyan guide lines on a platform and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use breathing inside a helmet and sliding webbing as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. The tether straightens and the astronaut catches the rail while the ring stays distant. Reduce secondary movement to one relevant detail and check orientation against the original view of a distant black hole ring. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-90"></a>

## 90 · Bell Below · Underwater Boss Battles

Bell Below stages an underwater boss encounter in side-view pixel art. A diver faces a tentacled creature among submerged ruins. Status bars above the scene and key prompts below frame the action.

[@PixelLabAI · View original post on X ↗](https://x.com/PixelLabAI/status/2131493969943220256)

[<img src="covers/2131493969943220256.webp" alt="Bell Below · Underwater Boss Battles" width="720">](https://x.com/PixelLabAI/status/2131493969943220256)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:720 square short for “Bell Below · Underwater Boss Battles”. Show the crucial detail before the action and reserve the consequence for the ending. Use blue spots along giant tentacles twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Give a lamp on a pixel diving suit and submerged stone columns separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, blue spots along giant tentacles, through the order in which the three become apparent.

**Action and timing**　Prepare the main event with an explicit cue. Build an original rhythm encounter where a diver rings three bells in the order shown by the creature to open a path. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Curl the tentacles into an arch after the third bell and light the carved ruins as the diver passes below.

**Framing**　Show a complete run with a lamp on a pixel diving suit and submerged stone columns in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Pair three bells with distinct patterns and allow a replay after an error. Use tentacles to signal rhythm.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep blue spots along giant tentacles distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Lay a quiet bed beneath three submerged bells resonating in order. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. A wreck opens and the diver swims onward as progress is recorded. Echo the initial view of a lamp on a pixel diving suit while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-91"></a>

## 91 · A City Sandbox in Rust

A city sandbox written in Rust follows a character from behind. Parked cars line the street and puddles reflect trees and sky. A small map connects the street-level view to the wider city layout.

[@Shekswess · View original post on X ↗](https://x.com/Shekswess/status/2131548775663435783)

[<img src="covers/2131548775663435783.webp" alt="A City Sandbox in Rust" width="720">](https://x.com/Shekswess/status/2131548775663435783)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “A City Sandbox in Rust”. Begin with a question of scale. Show a puddle by the player’s shoes without fully revealing the surroundings. Introduce a bus stop at the end of the block so the relative sizes, directions and distances supply the answer.

**Opening frame**　Give a puddle by the player’s shoes and a bus stop at the end of the block separate readable areas at the start. Check at phone width and change overlap or tonal separation if their edges merge. Lead the eye to a third point, leaves reflected on a parked car, through the order in which the three become apparent.

**Action and timing**　Allow a moment of anticipation before the action. Build a small Rust sandbox and walk around parked vehicles as the minimap reveals an alley. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Plant both hands on the box and check its ground contact from the side after moving beside the curb.

**Framing**　Show a complete run with a puddle by the player’s shoes and a bus stop at the end of the block in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Build a playable sequence around a single legible goal. Show the route and interactive elements together on entry and prompt the next action with position, light or motion. Respond immediately to input, then show a persistent environmental change. Test boundaries and corners, stopping or sliding at obstacles. Releasing input must leave a stable state. Let players inspect the result and restart with objects restored.

**Specific checks**　Make the box pushable to a floor mark. Save its location on exit and avoid spawning a replacement on return.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with leaves reflected on a parked car and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath steps changing from gravel to asphalt. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. Return to the start and find a moved box in its new position to show persistence. Reduce secondary movement to one relevant detail and check orientation against the original view of a bus stop at the end of the block. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-92"></a>

## 92 · An Alien Landscape in Bryce

A metal ring floats over still water in this alien landscape made with Bryce. Spheres hover above tall platforms, while a ringed planet rises in the distance. Reflections repeat the circular shapes below the horizon.

[@pleometric · View original post on X ↗](https://x.com/pleometric/status/2131527191280107545)

[<img src="covers/2131527191280107545.webp" alt="An Alien Landscape in Bryce" width="720">](https://x.com/pleometric/status/2131527191280107545)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “An Alien Landscape in Bryce”. Introduce a chrome ring above water first, then show the spatial relationship with a huge ringed planet. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Locate a chrome ring above water in the first frame and leave roughly one subject width of breathing room. Place a huge ringed planet across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal orange bands on black pillars.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. In an original Bryce-style landscape raise three metal spheres in sequence and turn the ring half a revolution. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Stretch the left sphere’s reflected spot as it rises and start the second lift at the first peak.

**Framing**　Use a huge ringed planet as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare a chrome ring above water before and after the change.

**Production**　Choose a scale of observation. Separate distant layers so near features show parallax and remote backgrounds respond mainly to orientation. Bridge scales with recurring shapes or direction without suddenly enlarging distant objects. Keep distinct inner and outer luminous regions without clipping the rim. Treat compressed time and scale in cosmic, mythical or microscopic imagery as interpretation and omit unsupported measurements.

**Specific checks**　Keep the planet nearly fixed with orientation. Join each platform reflection to its base with slight ripple displacement.

**Light and contrast**　Use orange bands on black pillars as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Use three ascending glass resonances as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Move from action into aftermath. The planetary rings touch the metal rim in perspective above twin reflections. Bring back orange bands on black pillars as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-93"></a>

## 93 · Higgsfield · A Corridor in the Dark

A circular fisheye view looks down a dim corridor in this Higgsfield video. Graffiti, exposed pipes and ceiling lights bend around the edge of the frame. A figure is barely visible where the light falls away.

[@higgsfield_ai · View original post on X ↗](https://x.com/higgsfield_ai/status/2131571521873379346)

[<img src="covers/2131571521873379346.webp" alt="Higgsfield · A Corridor in the Dark" width="720">](https://x.com/higgsfield_ai/status/2131571521873379346)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Make a standalone 720:540 landscape short for “Higgsfield · A Corridor in the Dark”. Show the crucial detail before the action and reserve the consequence for the ending. Use a patch of graffiti under the ceiling light twice as a visual thread, first to establish the environment and later to reveal what changed.

**Opening frame**　Establish the broad silhouette with a half-open door at the corridor end. Set a circular fisheye vignette against a clear tonal boundary. Allow a small local movement against still reference points. Confine a patch of graffiti under the ceiling light to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Design a continuous Higgsfield suspense shot past exposed pipes as a distant figure stoops to pick up a lost scarf. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Pause by the scarf to reveal a curved shadow on the wall before resolving the lifted fabric.

**Framing**　Find a composition that holds both a circular fisheye vignette and a half-open door at the corridor end before moving closer. Preserve the whole action path without jumping repeatedly between wide and close views. Carry its direction through any necessary transition.

**Production**　Lay out a continuous camera path with stable sight lines at departure, turn and arrival. Clear solid obstacles and let nearby objects briefly cover one side while keeping the route readable. Look toward the next destination before following it. Vary relative motion with distance so the background never slides as a single plane with the foreground. Ease to a stop and allow time to read the arrival.

**Specific checks**　Hold fisheye strength constant and bend wall lines mainly at the edges. Carry the scarf inside with the figure.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with a patch of graffiti under the ceiling light and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Use an intermittent ceiling lamp buzz as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. Warm light reveals a red scarf before the figure steps inside and closes the door. Reduce secondary movement to one relevant detail and check orientation against the original view of a half-open door at the corridor end. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-94"></a>

## 94 · The Siege of Carthage

The Siege of Carthage takes an aerial view of the fleet and port. Rows of ships gather offshore, with a circular inner harbor and narrow channel visible inside the city. The overhead angle shows the formation and street plan together.

[@cbot_build · View original post on X ↗](https://x.com/cbot_build/status/2131515350026260753)

[<img src="covers/2131515350026260753.webp" alt="The Siege of Carthage" width="720">](https://x.com/cbot_build/status/2131515350026260753)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “The Siege of Carthage”. Set the viewer where they can read red sails on a harbor model, using the circular inner harbor of Carthage for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Establish the broad silhouette with the circular inner harbor of Carthage. Set red sails on a harbor model against a clear tonal boundary. Allow a small local movement against still reference points. Confine broken gold on the sea to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. Guide a museum tour from merchant boats to streets along the shore, showing only urban form and daily life in a labeled interpretation. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Follow a returning merchant boat from the wooden display edge toward workers unloading cargo on the quay.

**Framing**　Guide attention from red sails on a harbor model toward the circular inner harbor of Carthage along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Block out the space in gray at three depths. Establish scale with a recurring feature and check the spacing in perspective. Read the silhouette at thumbnail size before adding wear and seams. Vary roughness slightly across broad surfaces and allow neighboring structures to cast shadows on each other. Reflections must belong to the environment and backlit faces must retain thickness.

**Specific checks**　Outline the basins and retain a wood display frame. Label only known areas and present details as illustrative.

**Light and contrast**　Organize shadows, midtones and highlights. Mark the focal point with broken gold on the sea and reduce detail by distance and importance. Brightness changes between frames must follow visible motion. Verify separation from the background in both darkest and brightest frames.

**Sound**　Lay a quiet bed beneath faint waves in a museum gallery. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Show the consequence clearly. Hold over the inner harbor as scale cues and place names appear. Reduce secondary movement to one relevant detail and check orientation against the original view of the circular inner harbor of Carthage. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-95"></a>

## 95 · Pixel Slices · Porsche 930

A red Porsche 930 separates into pixel slices above the road. Doors, roof and side panels spread outward while the wheels remain below. The silhouette stays recognizable even with gaps between the parts.

[@dwhitedesign · View original post on X ↗](https://x.com/dwhitedesign/status/2131530777359700018)

[<img src="covers/2131530777359700018.webp" alt="Pixel Slices · Porsche 930" width="720">](https://x.com/dwhitedesign/status/2131530777359700018)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “Pixel Slices · Porsche 930”. Introduce pixel spokes on a Porsche 930 first, then show the spatial relationship with direction arrows beside a flyover. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Establish the broad silhouette with direction arrows beside a flyover. Set pixel spokes on a Porsche 930 against a clear tonal boundary. Allow a small local movement against still reference points. Confine a highlight under the red door to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Prepare the main event with an explicit cue. Separate a parked car into pixel layers with the roof lifting and doors sliding outward above fixed wheels. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Uncover a seat with the door, lift the roof above the seat backs and raise the view to reveal gaps between slices.

**Framing**　Use direction arrows beside a flyover as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare pixel spokes on a Porsche 930 before and after the change.

**Production**　Map parent links, axes, travel and stops. Give the driving motion a visible cause and transfer displacement through the connected parts. Keep rigid shells constant in size while allowing cables and hanging pieces to lag. Slow into contact before applying load and leave slight play on return. Review the most complex motion in slow playback for intersections, gaps and unsupported rotation.

**Specific checks**　Move slices on local axes, keep the wheelbase and verify window lines and spoiler edges after assembly.

**Light and contrast**　Use a highlight under the red door as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around pixel blocks snapping together. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. Reverse the assembly until the highlight across the paint is continuous. Bring back a highlight under the red door as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-96"></a>

## 96 · A Ray-Traced Ruin in Three.js

A nearly monochrome Three.js scene uses ray tracing to depict ruins. Broken pillars surround a tiny cloaked figure, and angled light reveals the rough stone. Shadows separate the foreground rubble from the taller walls beyond.

[@lepadphone · View original post on X ↗](https://x.com/lepadphone/status/2131549915017032057)

[<img src="covers/2131549915017032057.webp" alt="A Ray-Traced Ruin in Three.js" width="720">](https://x.com/lepadphone/status/2131549915017032057)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape sequence based on “A Ray-Traced Ruin in Three.js”. Set the viewer where they can read a broken column’s rough face, using a high wall behind ruins for orientation. Tell one story with a visible transition and payoff. The last frame should agree spatially with the first.

**Opening frame**　Give a broken column’s rough face a brief introduction with just two or three directional lines around it. Reveal a high wall behind ruins on a second layer and keep its location consistent. Bring in a long shadow beneath a cloaked figure last so attention moves through the composition in three clear steps.

**Action and timing**　Show the central changes in their causal order. Ray trace monochrome stones in Three.js and walk a figure through a diagonal beam as bounced light reveals carvings. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Bring a palm toward the broken column and sharpen its shadow as the gap closes.

**Framing**　Guide attention from a broken column’s rough face toward a high wall behind ruins along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Block out the space in gray at three depths. Establish scale with a recurring feature and check the spacing in perspective. Read the silhouette at thumbnail size before adding wear and seams. Vary roughness slightly across broad surfaces and allow neighboring structures to cast shadows on each other. Reflections must belong to the environment and backlit faces must retain thickness.

**Specific checks**　Anchor rubble with contact shadows. Accumulate samples at rest and reset history on motion to prevent ghosting.

**Light and contrast**　Use a long shadow beneath a cloaked figure as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath shoes grinding over stone chips. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　End on this image. Stop between two columns as overhead light draws a circle on the floor. Echo the initial view of a broken column’s rough face while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-97"></a>

## 97 · The Liquid Silver Harp

Drops of liquid silver play this harp. One drop fills most of the cover, its curved surface reflecting the metal frame and a swirling pattern of light. Straight strings cross the dark background around it.

[@ZryMiller · View original post on X ↗](https://x.com/ZryMiller/status/2131553235622375444)

[<img src="covers/2131553235622375444.webp" alt="The Liquid Silver Harp" width="576">](https://x.com/ZryMiller/status/2131553235622375444)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:900 portrait demonstration for “The Liquid Silver Harp”. Begin with a question of scale. Show distorted string reflections in a silver drop without fully revealing the surroundings. Introduce a curved harp frame so the relative sizes, directions and distances supply the answer.

**Opening frame**　Establish the broad silhouette with a curved harp frame. Set distorted string reflections in a silver drop against a clear tonal boundary. Allow a small local movement against still reference points. Confine a spiral highlight inside the drop to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Allow a moment of anticipation before the action. Touch successive harp strings with virtual silver droplets following an original arpeggio and damp their vibrations after release. Build speed progressively toward the most visible change. Pause long enough to register its effect while secondary motion carries the residual momentum.

**Detail**　Stretch the second bead into an oval on a string and let it spring away without moving its neighbors.

**Framing**　Use a curved harp frame as a spatial reference for depth and displacement. Shift attention by changing one factor at a time, leading with motion and then tone while keeping framing calm. Make it possible to compare distorted string reflections in a silver drop before and after the change.

**Production**　Use original or authorized audio and mark attacks, sustains, phrases and rests. Drive the main changes from a clear part on strong beats, reserving weak beats for secondary motion. Continue motion over sustains and include a still interval with decaying sound. Check three sync points against sample time and recheck after frame-rate changes. Without a supplied recording use original phrases and save a beat map for replacement.

**Specific checks**　Deform drops only at contact and trigger one note per release. Let the final string outlast the visual pause.

**Light and contrast**　Check tonal values in monochrome before restoring color. Keep a spiral highlight inside the drop distinct in grayscale and preserve quiet shadow detail. Justify each luminance change and darken only affected regions during occlusion. Hold one midtone steady to prevent exposure pumping.

**Sound**　Use four rising harp notes as the sound motif. Start quietly, synchronize it with the strongest action and thin out other layers at the end. Keep it audible on headphones and ordinary speakers. Play smaller events softly and leave headroom.

**Ending**　Show the consequence clearly. The last bead rests by the soundboard and reflects the still strings. Reduce secondary movement to one relevant detail and check orientation against the original view of a curved harp frame. Compose the last frame as a standalone preview and never cut halfway through an action.

</details>

<a name="video-98"></a>

## 98 · 74 Sleds on a Snowy Mountain · Three.js

Seventy-four sleds line up behind a starting line in Three.js. Rows of colored helmets extend beyond the arch, with spectators on both sides. Snow-covered chalets and mountains give the race a village setting.

[@titepommee · View original post on X ↗](https://x.com/titepommee/status/2131545108344631735)

[<img src="covers/2131545108344631735.webp" alt="74 Sleds on a Snowy Mountain · Three.js" width="720">](https://x.com/titepommee/status/2131545108344631735)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Design and produce an original 720:405 landscape demonstration for “74 Sleds on a Snowy Mountain · Three.js”. Begin with a question of scale. Show the runners of the first sled without fully revealing the surroundings. Introduce chalets at the foot of the mountain so the relative sizes, directions and distances supply the answer.

**Opening frame**　Locate the runners of the first sled in the first frame and leave roughly one subject width of breathing room. Place chalets at the foot of the mountain across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal snow reflected on colored helmets.

**Action and timing**　Prepare the main event with an explicit cue. Give 74 sleds unique identifiers in Three.js and release rows after a countdown to fan out and kick up powder. Inspect anticipation, the moment of change and the immediate aftermath. Preserve the transitions between those three points and make the cause of any reversal legible.

**Detail**　Follow a purple helmet in the last row through a turn before rising to reveal the whole course.

**Framing**　Show a complete run with the runners of the first sled and chalets at the foot of the mountain in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Use a continuous route and derive heading and speed from distance traveled. Show the approach, shift weight inward through the bend and straighten gradually. Conform contacts to the surface and compute wheel rotation from travel and diameter where applicable. Give the chase camera slight lag without losing the road. Derive speed, trails and timing from one simulation and clear the previous run on reset.

**Specific checks**　Arrange seven rows of ten and a last row of four. Deduplicate by ID and count only actual gate crossings.

**Light and contrast**　Use snow reflected on colored helmets as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around the combined scrape of 74 pairs of runners. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　Move from action into aftermath. Look down as all sleds cross the first arch and count each exactly once. Bring back snow reflected on colored helmets as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

<a name="video-99"></a>

## 99 · A Canoe in a Thunderstorm · Three.js

A lone paddler in a yellow raincoat rides out a storm in Three.js. A small lamp casts warm light across the waves as rain obscures the hills. At water level, nearby crests rise almost as high as the canoe’s rim.

[@xoben · View original post on X ↗](https://x.com/xoben/status/2131569843677921670)

[<img src="covers/2131569843677921670.webp" alt="A Canoe in a Thunderstorm · Three.js" width="720">](https://x.com/xoben/status/2131569843677921670)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “A Canoe in a Thunderstorm · Three.js”. Introduce raindrops along a canoe gunwale first, then show the spatial relationship with a hillside hidden by rain. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Locate raindrops along a canoe gunwale in the first frame and leave roughly one subject width of breathing room. Place a hillside hidden by rain across the composition or deeper in the scene with an open sight line between them. Subdue competing highlights until the viewer settles, then reveal gold ripples from a bow lamp.

**Action and timing**　Reserve the first fifth for orientation, the middle three for change and the last fifth for consequences. In Three.js let a paddler in yellow shift weight with the swell and push water backward with a stroke. Lead with the cause and follow with the response. Keep the crucial contact visible without a flash, blackout or sudden enlargement.

**Detail**　Sweep rain across the bow and have the paddler change sides, correct course and look forward.

**Framing**　Guide attention from raindrops along a canoe gunwale toward a hillside hidden by rain along a consistent axis. Ease into any camera move and settle at steady speed. Keep the main action in frame and resume at a plausible point after occlusion. Retain a recognizable landmark across view changes.

**Production**　Separate the main current from local disturbances. Broad flow governs drift and smaller fluctuations affect nearby reflections, edges and debris. Give submerged objects inertia, with the leading end turning first and the tail following its path. Each contact leaves a spreading, fading trace. Reduce underwater contrast with distance and admit light from the surface. Vary particle depth and speed so they never look like screen noise.

**Specific checks**　Make foam at paddle entry and a fading eddy at exit. Lift coat and hull with the same waves.

**Light and contrast**　Use gold ripples from a bow lamp as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Build an audible pulse around dense rain on waterproof fabric. Place it at a visible cause, lower the background just before it and leave a short tail. Pan with the source, soften distant sounds and avoid repeating an identical cue for every change.

**Ending**　End on this image. The canoe reaches a sheltered patch and scattered lamp reflections become one line. Echo the initial view of raindrops along a canoe gunwale while preserving the consequences of the action. Hold the framing once motion resolves and leave time to read the result. Keep edges clean without added slogans or end logos.

</details>

<a name="video-100"></a>

## 100 · Track Lab · Mountain Racing

Track Lab places the camera just above the rear of a car on a mountain circuit. Other cars line up near the starting gantry and green arrows mark the route. A course map and speed readout keep the next turn and current pace in view.

[@wiggycorp · View original post on X ↗](https://x.com/wiggycorp/status/2131572605069213771)

[<img src="covers/2131572605069213771.webp" alt="Track Lab · Mountain Racing" width="720">](https://x.com/wiggycorp/status/2131572605069213771)

<details>
<summary>Expand reference prompt · Original interpretation of the card</summary>

**Creative brief**　Create an original 720:405 landscape moving-image piece titled “Track Lab · Mountain Racing”. Introduce reflections in an orange car’s rear window first, then show the spatial relationship with a starting gantry on the mountain road. Follow one visible change from cause to consequence so the story works with the audio muted.

**Opening frame**　Establish the broad silhouette with a starting gantry on the mountain road. Set reflections in an orange car’s rear window against a clear tonal boundary. Allow a small local movement against still reference points. Confine green guide arrows on the asphalt to a small region, then use surrounding lines to lead the eye to the coming action.

**Action and timing**　Show the central changes in their causal order. Start on a closed mountain circuit and follow the lead car through a straight and bends with map and speed derived from motion. Give the most detailed moment time to register so both the initial and changed states read clearly. Return attention to the main thread and offset secondary motion by half a beat.

**Detail**　Keep a white lead car visible from the first entry through the second exit and let it move into the neighboring lane.

**Framing**　Show a complete run with reflections in an orange car’s rear window and a starting gantry on the mountain road in one frame. Leave margins and keep state changes legible. Record actual execution, retain initial conditions and a restart path, and keep response delays visible.

**Production**　Use a continuous route and derive heading and speed from distance traveled. Show the approach, shift weight inward through the bend and straighten gradually. Conform contacts to the surface and compute wheel rotation from travel and diameter where applicable. Give the chase camera slight lag without losing the road. Derive speed, trails and timing from one simulation and clear the previous run on reset.

**Specific checks**　Require ordered checkpoints for a valid lap. Reset the next timer while keeping the result and ignore early returns.

**Light and contrast**　Use green guide arrows on the asphalt as a tonal reference. Establish broad base values before giving important edges local contrast. Reserve the brightest area for the main change and soften peripheral details. Keep edges intact without merging silhouettes in bloom.

**Sound**　Lay a quiet bed beneath a changing engine pitch during a shift. Keep the first occurrence clean and vary a reprise with distance or intensity. Decay naturally into the background and leave a brief quiet gap to signal completion.

**Ending**　Move from action into aftermath. Show the measured lap time at the line while staying behind the same car. Bring back green guide arrows on the asphalt as an orientation cue. Hold briefly so the viewer can reconstruct what happened. For a loop design a natural return path and check velocity and direction across the join.

</details>

---

**Volume 1**　·　[101–200 →](volumes/02.en.md)
