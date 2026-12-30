# Batch 67: detail3d, step 1 (30 December 2026, video-lab cloud-batches 285dc2e)

- `walker_six_closeups.png`: the CC0 walker's close-ups from `detail3d.py views` (colour.png of each, 768 px, shown at half
  size): face, left hand and right hand (seen from outside), shirt, trousers, shoes. The magenta is the background an
  image model must keep. Each close-up also has albedo, outline, part, depth, normals, camera.json and request.txt.
- `check_face_accepted_and_refused.png`: `detail3d.py check` on the face close-up. From the left: the close-up; a copy with
  fine noise and a fine pattern drawn over it and 3% brighter (ACCEPTED); the same face moved 8 px right (REFUSED: outline
  moved, shapes moved); the eyes, nose and mouth moved 10 px down inside the same outline (REFUSED: large shapes moved).
  These returned pictures are drawn stand-ins; no image model ran.
