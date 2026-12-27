# video-lab-pictures (private)

SAI's reference pictures for [video-lab](https://github.com/Sairampv98/video-lab). That repo is public, so the pictures are kept here.
Keep this repo private.

The folders are laid out like video-lab. To put the pictures back into a clone of it, without overwriting anything (Git Bash,
both clones side by side):

    cp -rn video-lab-pictures/studio video-lab-pictures/dl video-lab/

| Folder | What |
|---|---|
| `studio/projects/cc0_zoo/pictures` | doctor, mannequin, police, woman and the other CC0 test characters |
| `studio/projects/lion_and_rabbit/pictures` | the pictures of the example project |
| `studio/samples/sheet3d` | the sample subjects of sheet3d (what video-lab already has in public is left out) |
| `dl/sheet3d_tests/animator` | the lion (bhasuraka) and the hare (shashaka), with the `script.json` that holds their heights |
| `dl/sheet3d_tests/sheets` | character sheets, among them the second person (`two_legs_new`) |
| `dl/sheet3d_tests/styles`, `cc0_pictures`, `first_gemini_test` | the picture tests: styles, CC0 subjects, the first sheets |
| `dl/godot_plugin_tests` | pictures of the Godot plugin's tests: the cyclops with clothes made piece by piece (`cyclops/pictures`: each garment alone, with its mask), and a face whose shapes move with a dent and a beard (old above, new below) |
| `dl/sheet3d_tests/repaint`, `generators`, `blender`, `models` | pictures of the repaint, generator and Blender tests |
| `reviews/` | pictures and videos made for SAI to look at, from the project's shared folder, under the same paths as there (cloud-studio, phase2, story-channel, youtube-dsa, sheet-to-model, pictures and the rest). Card frames, raw Godot frames, lossless .mkv files and files over 100 MB are left out |
| `cloud-plugin/` | review pictures and test shots of the cloud-plugin batches of video-lab (43 to 48) |

Only pictures and their prompts and notes are here: no models, no renders of the test rounds (`round31` to `round34`, `tools/ab`).
Those can be built again with `sheet3d/devtools` of video-lab.

## The five big story videos (zipped)

GitHub takes no file over 100 MB, so these five videos were made smaller with ffmpeg (H.264, CRF 28, the same size and length)
and zipped, one zip each, under `reviews/story-channel/`:

| Zip | Video inside | Size of the original |
|---|---|---|
| `long1/delivery/long1_1920x1080.zip` | 79 MB | 378 MB |
| `long1/delivery/long1_1280x720.zip` | 37 MB | 213 MB |
| `long1/renders/stage7/long1_stage7_review_720p.zip` | 38 MB | 252 MB |
| `pilot/delivery/firefly_1080x1920.zip` | 6 MB | 119 MB |
| `pilot/delivery/ride_1080x1920.zip` | 8 MB | 118 MB |

Each zip is under 95 MB, so none had to be split. Unzip with any zip tool (Windows Explorer, 7-Zip, or `unzip` in Git Bash).
If a zip is ever split into parts (`name.z01`, `name.z02`, ..., `name.zip`), put all parts in one folder and open `name.zip`
with 7-Zip, or join them first with `zip -s 0 name.zip --out joined.zip`.

