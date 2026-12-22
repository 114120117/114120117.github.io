# Portal Tap v1.2 (English)

Tap the floor to place a door → behind it is your own 3D scene → walk in → tap things in the scene and they react.
**You cannot tap things inside from outside the door.** Walk in first.

Everything is set in the 8th Wall Desktop **Inspector**. No coding.

---

## 1. Add the component to a project (once)

1. Create a new (blank) project in 8th Wall Desktop.
2. Copy `src/portal-tap.ts` into the project's `src` folder.
3. Copy the samples in `src/assets/` into the project's `src/assets/`:
   - `sample-tap-scene.glb`: sample scene (lanterns, signboard, chest, star, crystal)
   - `sample-sound_bell.wav`, `sample-sound_pop.wav`, `sample-sound_sparkle.wav`: sample sounds
   - `sample-card-image.png`: sample info-card image
4. Select the **Camera**: XR type **World**, phone **AR**.
5. Add an empty object (e.g. `Portal Tap`) → **Add Component → portal-tap**.
6. Build → open on a phone (needs HTTPS, e.g. GitHub Pages).

> Only one portal-tap per scene. It is a separate component from portal-door; don't put both in the same scene.

It works with no changes: the sample scene loads by default, and the lanterns, signboard, chest and crystal flash when tapped from inside.

---

## 2. Your own 3D scene (Blender)

| Rule | Notes |
|---|---|
| Doorway at the origin | Press numpad **1** (front view) and build **into the screen** (Blender +Y = behind the door) |
| Floor at height 0 | So visitors "stand" on your floor |
| 1 unit ≈ 1 metre | Keep tappable things 2–5 m behind the door so people can reach them in a classroom |
| Export | glTF Binary **.glb**, one file, **no Draco compression**, ≤ 20 MB, textures ≤ 2048 |
| **Every tappable thing is its own object with a clear name** | Letters, numbers, underscores, e.g. `Lantern_L`, `Chest`, `Star` |

> The name is the **object name in the Outliner**, not the mesh or material name.
> If an object has children, use the parent's name; tapping any child counts.

Don't know a name? In the Inspector turn on **Advanced → Show debug info**, walk in and tap something: the screen shows "Tapped: name".

---

## 3. First decide: how many things can be tapped?

The very first Inspector field is **Interactive objects** (0–32, default 4).

- Choose **N**: only the fields for Interaction 1 to Interaction N appear. One interaction = one (or one group of) tappable thing(s).
- Choose **0_view_only**: visitors can walk in and look around, but tapping does nothing. Lesson step, tap feedback and all interaction fields are hidden, and the inside hint becomes "Have a look around!".
- Lowering the number doesn't delete interactions you filled in; they're just unused, and come back when you raise it again.

> v1.2: up to 32 interactions (one per painting in a gallery, see `artroom/`); only one interaction sound plays at a time: tapping something else stops the previous clip, and so does walking out of the door.

> Upgrading from v1: v1 always had 5 interactions; v1.1 defaults to 4. If you filled in Interaction 5, set the number to 5.

## 4. Four lesson steps

With 1 or more, a second field appears: **Lesson step**, which unlocks fields and features up to that step (later steps include the earlier ones).

### Step 1: Tap feedback `1_feedback`
Goal: know that you hit something.
1. **Tap feedback** section: pick an effect (flash, hop, spin, pulse, none), the flash colour, and the beep.
2. **Interaction 1–N** sections: type the object name from your model in **Object name**.
   - Several objects: `Lantern_L, Lantern_R`
   - Everything that starts the same: `Lantern*`
   - Upper/lower case doesn't matter
3. Build → walk in → tap.

> The tap effect is shared by all interactions; one interaction can include several objects.

### Step 2: Sound `2_sound`
Goal: each thing makes its own sound.
- Each interaction gets a **Sound** field. Pick a .wav / .mp3.
- Example: Interaction 1 (lanterns) → `sample-sound_bell.wav`; Interaction 4 (crystal) → `sample-sound_pop.wav`.
- Volume is in "Door sounds → Volume" and applies to all sounds.

### Step 3: Info card `3_card`
Goal: tapping shows an explanation.
- Each interaction gets **Card title, Card text (line breaks OK), Card image (optional)**.
- If any of them is filled in, tapping opens a card; close it with "Close" or by tapping outside the card.
- Example: Interaction 2 (signboard) already has a title and text.

### Step 4: Reveal `4_reveal`
Goal: tapping makes a hidden thing appear (treasure hunts, puzzles).
- Each interaction gets **Object to reveal**. That object is hidden at the start and pops in when you tap.
- Example: Interaction 3 (`Chest`) → reveals `Star`. To make the star tappable after it appears, set Interaction 5's object name to `Star`.
- You can chain them: A reveals B, B reveals C, and so on.
- "Place again" hides revealed things again for the next visitor.

---

## 5. Troubleshooting

| Problem | Fix |
|---|---|
| Nothing happens when I tap | Make sure you **walked through the door** and Interactive objects isn't 0; turn on debug info and check "tapN … ✓" or "✗ not found" |
| An interaction's fields are missing | Interactive objects is too low; raise it at the top of the Inspector |
| "✗ not found" | The name is misspelled, or it's a mesh/material name; tap with debug info on to see the real name |
| I hit the thing behind | Something in front is in the way; only the first visible thing counts |
| Small things are hard to tap | Tapping inside a small object's bounding box counts; if still hard, make it bigger |
| No sound | Turn off silent mode; sound is allowed after the first tap that places the door |
| The colour flashes and goes back | That's the tap feedback; each object has its own materials, so nothing else changes |
| Model fails to load | Must be .glb without Draco compression |

---

## 6. For teachers

- Add `?debug=1` to the URL to turn on debug info (handy on phones).
- Option values differ between the Chinese and English versions (`1點擊回饋` / `1_feedback`), but the component accepts both, so switching language versions doesn't reset a project.
- How it works: door, occluders, doorway crossing, model clipping and the sky come from portal-door v2.1. Tapping uses a Raycaster on the model meshes. If the ray goes through the doorway first (tapping outward from inside), it hit the real world and is ignored.
- `tools/make_tap_scene.py` builds the sample scene and `tools/make_samples.py` builds the sample sounds and image (both can be re-run).
