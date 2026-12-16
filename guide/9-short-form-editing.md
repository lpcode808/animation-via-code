# Short-form editing with agents

A short-form edit is a video cut mostly from footage that already exists: a talk, a recording, clips from other pieces, b-roll. It is different from a code-drawn explainer, where every frame is drawn from scratch. This page maps one public short-form stack onto the pipeline in this repo, and describes a **template folder** of liked edits that agents can reuse for both the stack and the style.

Idea credit: [Riley Brown on X, 2026-12-16](https://x.com/rileybrown/status/2133261625843233143). He wrote that he reached his default stack "by using AI to edit over 200 videos", and that "when I like how a video is edited I add that video to my template folder so my agents can reuse the stack and style." His stack is in an image on that post. Here it is in our words; see the post for the image.

## Riley's stack, mapped to ours

His image says the video used "Python, OpenCV, and FFmpeg — no Remotion."

| Layer in Riley's stack | What it does there | What we use here | Already doing it? |
|---|---|---|---|
| Python + OpenCV: editing | Cut and arrange footage in code | ffmpeg cuts and joins; Python scripts drive them (`template/`, demos) | Yes, mostly with ffmpeg instead of OpenCV |
| Python + OpenCV: cutaways | Drop b-roll over the main shot | Real footage laid into a `renderAt(t)` page with keyframes ([3. Build the scene](guide/3-scene.md#lessons), [edit your own video](prompts/06-edit-your-own-video.md)) | Yes, as overlays in the scene |
| Python + OpenCV: color grading | Match the look of shots | Only color-space conversion (for example BT.709) so far | No. Worth adding only when a piece mixes footage from different cameras |
| Python + OpenCV: animated charts | Charts and graphics drawn in code | Code-drawn scenes are the core of this repo | Yes |
| Python + OpenCV: captions | Captions burned into the frame | Caption rules in [7. Make it legible](guide/7-craft.md); word-synced captions for talks | Yes |
| NumPy + SciPy: music mixing, sound design | Music and effects made and mixed in code | [4. Sound and mix](guide/4-sound.md): numpy synthesis, cues from the picture | Yes |
| NumPy + SciPy: audio ducking | Lower music under voice and effects | Duck music about 6 dB under effects, and under a recorded voice ([4. Sound and mix](guide/4-sound.md)) | Yes |
| FFmpeg: encoding and final export | Encode, mux, export | `template/mux.sh`, `demos/build.py` | Yes |
| "No Remotion" | One plain code stack | This repo already picks one renderer per piece ([2. Pick a renderer](guide/2-renderer.md)); Remotion is one option, not a requirement | Not a conflict |

Two differences worth keeping:

- **Assets from around the internet.** Riley gave his agent API access to fetch clips. Ours only uses assets we made or that have a license that allows reuse. Record the source and license of any outside clip.
- **Footage-first vs drawing-first.** Our house default stays: one authoring surface (`renderAt(t)`, Remotion or HyperFrames), headless capture, then ffmpeg. A footage-first edit can use ffmpeg and Python directly, as long as the cut list and timings live in one file the agent can change.

## Template folder: liked edits

Riley's habit is the new part: keep the finished edits you liked, not just the lessons learned from them, so the next agent can copy the stack and the style.

Convention: [`templates/liked-edits/`](templates/liked-edits/). One folder per liked edit, with a `README.md` that holds:

1. **Final video**: a link to the published video, or a path to it in the repo that holds it.
2. **Stack used**: renderer, capture, audio, encode, and any footage tools.
3. **Style notes**: pacing, captions, type, color, sound, transitions. What made it liked.
4. **Source**: where the scene, timeline or slot files live, so an agent can start from them.
5. **Reuse**: what to copy for a new piece, and what not to copy.

Add an entry only when the edit is one you would be happy to see again. Keep it short: an agent should be able to read one entry and start.

Rules for entries:

- No names of students, private people or private workspaces.
- Don't copy other people's videos or screenshots into the folder. Link to them.
- Lessons still go in the guide. A template entry points at a finished piece; it doesn't replace the lessons.

This repo's existing [`template/`](template/) is a starter kit (a blank pipeline), and [`EXAMPLES.md`](EXAMPLES.md) lists pieces by renderer. Neither keeps finished liked edits with their style notes, which is what `templates/liked-edits/` is for.
