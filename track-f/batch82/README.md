# Batch 82: lips and faces in the shots (video-lab 223a8fa)

GNM's average head (numpy only, no GNM package) says "Maybe the bear will bring my mother some plums." in Kokoro's am_michael,
with the face cue `neutral; surprised, 0.6 @1.0; happy @2.6`, drawn by Godot through the shot spec's face curves (face_player.gd).

- `talking_head.mp4`: the shot with the voice, 3.7 s.
- `head_frames_labeled.png`: neutral at 0.21 s; the m of "my" at 1.67 s under the surprised cue (lips shut); the a after it (open);
  happy after the line.
- `lips.json`: the gap between the lips at the middle of every m, b, p and a, on the mesh, at the exact time and at the nearest
  frame: at most 0.93 mm on all 9 m, b, p (shut is under 1.5; 0.52 at rest), 9.3 mm on the a.
The plain look draws the eyes white (the head has no eye textures). The surprised face moves the brows only a little.
