# Mixamo Animation Batcher

A Godot 4 editor plugin that batch imports Mixamo FBX animations and exports them as `.res` files with automatic `SkeletonProfileHumanoid` retargeting and bone renaming.

## Requirements

- Godot 4.6.2 (tested)
- Mixamo FBX animations with the following download settings:
  - **Format:** FBX Binary (.fbx)
  - **Pose:** No Character
  - **Frames per Second:** 30
  - **Keyframe Reduction:** none

## Installation

1. Copy `addons/mixamo_animation_batcher/` into your project's `addons/` folder
2. Open **Project Settings → Plugins** and enable **Mixamo Animation Batcher**
3. The plugin is accessible via **Project → Tools → Mixamo Animation Batcher...**

## Usage

1. **Source** — select the folder containing your Mixamo FBX files or pick individual files
2. **Export Folder** — select where the `.res` animation files should be saved
3. Click **Start Batch Import**
4. The plugin processes each file and exports `.res` animations into the chosen folder
5. The window closes automatically when done

> **Tip:** Create a dedicated subfolder per animation pack (e.g. `res://Animations/Rifle/`) to avoid overwriting animations from different packs.

## License

MIT — see [LICENSE](LICENSE)
