# Batch 81: one character through the whole chain (video-lab 6d41547)

`python -I tools/chain3d.py shot walker.glb --layout samples/scene_builder/alley.layout.json --out DIR --standin`

- `walker_alley_shot.mp4`: the CC0 walker (kit hands) after asset_parts, material3d, detail3d and anim3d, in the alley of batch 65,
  10 s: it walks 4 m towards the camera at the slow walk (0.87 m/s) and stands. Godot on lavapipe, 960x540.
- `shot_frames.png`: the film at 0.5, 2.5, 4.5 and 8 s.
- `shot_check.png`: shot_check's findings as they are: one fault, "lamp floats above the ground" for the whole shot (the lamp hangs on
  the right wall by the layout's lift_m, which shot_check does not know; the lamp is not in the picture).
- `detail3d_shirt_closeup_and_standin.png`: the shirt's close-up and our drawn stand-in for the image model's picture (fine stripes):
  detail3d's close-ups in this film are stand-ins, not an image model's.
