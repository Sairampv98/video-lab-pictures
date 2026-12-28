# Faces and hands, 28 December 2026

Pictures of the research in video-lab, branch research-face-hand, `docs/research/2026-12-28-face-hand/REPORT.md`. No real person: the face is a
random identity of our GNM head, painted by our own script.

| Picture | What | Made by |
|---|---|---|
| hand_v1_eight_movements_native.jpg, hand_v6_... | astra-hand's own renderer, versions 1 and 6, the example frame of all eight movements | `hand_frames.py ASTRA OUT 640 1 6`, then `ffmpeg -pattern_type glob -i 'v01/*/*.png' -filter_complex tile=4x2` |
| hand_v1_glb_in_godot.jpg, hand_v6_... | our skinned GLB (17 bones, our names) in Godot 4.8: rows = the eight movements, columns = frames 0, 24, 48, 72 | `hand_godot.gd` |
| hand_v1_eight_movements_loop.mp4, hand_v6_... | all 96 frames (4 s) of the eight movements from astra-hand's renderer, 320 x 180 each, top row wave rps snap squeeze, bottom flip roll pen walk | `hand_loops.sh ASTRA OUT 320 1 6` |
| face_gnm_testhead_films.jpg | the made-up GNM head as the films show it: turning, and five of the fourteen faces | `face_testhead.py OUT --only stills` with `TESTHEAD_GNM` |
| face_skill_rebuilt_photo_page_clay.jpg | face-3d-skill's own compare sheet: a frame no step used, the rebuilt head, its clay, its outline over the frame | `face3d.py compare` |
| face_skill_moods_film_vs_model.jpg | its moods sheet: film, rebuilt head, clay front and side, for each face | `face3d.py moods` |
| face_skill_head_glb_in_godot.jpg | the rebuilt head as our GLB in Godot: calm, jawOpen + left blink, then the 11 moods | `face_glb.py`, `face_godot.gd` |

The test films, models and Python packages to repeat everything are in the release `research-face-hand-2026-12-28` of this repo
(`setup_research.sh` in the research folder fetches them).
