# Batch 69: anim3d, step 1 and the foot rule (video-lab cloud-batches 2be3103)

The recorded motion here is a stand-in: 12 Mesh2Motion clips (CC0) on the shelf male, because the cloud machine has
none of the laptop's 36 recordings. Mesh2Motion's clips are made on the spot, so the feet are judged as if the body
went forward at the clip's own speed.

- `feet_slide_before_after.png`: how far the standing left foot slides on the ground since it came down, in mm, for
  zombie_walk, walk_happy and walk. Grey = the foot stands. Red = as recorded (up to 38 mm). Blue = after the foot
  rule (it stays put).
- `feet_overlaid_frames.png`: the left leg on the skinned character, every standing frame laid over the others, side
  and front, before (top) and after (bottom), for zombie_walk and walk_happy. Where the frames line up the foot is dark
  blue; the difference is small to the eye, the plot above shows it better.
- `feet_report.json`: the numbers for each clip (slide before and after, the largest jump when the foot is let go over
  8 frames, how much the knees moved, frames where the leg was at full reach).
