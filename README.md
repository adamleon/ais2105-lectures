# AIS2105 lectures

Lecture slides for AIS2105 – Mekatronikk og robotikk, built with
[Lysark](https://github.com/adamleon/lysark).

**Lectures:** https://adamleon.github.io/ais2105-lectures/

Each lecture is a folder in `lectures/` with a `slides.md`. Every push to `main` rebuilds the
lectures that changed and publishes them, each as one HTML file that works offline and as a PDF.

## Editing

- **Quick fix from any computer:** press `.` on this repo's GitHub page to open it in the
  browser editor (github.dev). Edit, then commit from the Source Control view. The site updates
  about two minutes later; press F5 in the lecture tab to see it. The address keeps the slide
  number, so you stay on the same slide.
- **From a phone:** open the file on github.com and use the pencil icon.
- **With the Lysark extension (github.dev or VS Code):** accept the offer to install it when the
  repo opens, open a lecture's `slides.md`, and click ▷ in the editor's title bar (the first time,
  click **Load** when asked about the course's site). The panel beside the text shows the lecture,
  follows the cursor, and updates when you press Ctrl+S. To set a 3D camera view, move the camera
  with the mouse, click in it and press V (or click the panel's camera button); the view is written
  into that slide's `camera:`. (Needs engine v2.3.1.)
- **Setting up a computer for the preview,** in github.dev or in desktop VS Code with a clone:
  see [SETUP.md](SETUP.md).

## Images

Put images in the lecture's folder, for example `lectures/baneplanlegging/images/`, and use them
in `slides.md` the normal Markdown way: `![Robot cell](images/cell.png)`. Paths are relative to
`slides.md`; images shared by several lectures can go in `assets/` (`../../assets/kuka.png`).
The build copies every image into the lecture file, so it still works offline. A missing image
or a web address stops the build with a message naming the slide. (Needs engine v2.1.0.)

## Models

A 3D scene can show a part from a CAD program. Export it as a binary STL (or a GLB from
Blender), at most 5 MB, and put it in the lecture's folder, for example
`lectures/baneplanlegging/models/`, or in `assets/` when several lectures share it. Then add it
as an object to the lecture's scene file, `scenes/agilus.yaml` beside `slides.md` (if the
lecture has none, create it with `base: agilus` as its first line):

```yaml
base: agilus

objects:
  del:
    model: ../../assets/del.stl   # from slides.md, as for images
    unit: mm                      # what the file is measured in; without it, metres
    up: z                         # the axis that is up in the file; without it, y
    at: [0.8, 0, 0]               # metres, y up: on the floor beside the robot
```

Every slide with `scene: agilus` shows it. SolidWorks writes millimetres with z up, as above.
To move it, press M in the editor panel and drag its ring; letting go writes `at` into the
scene file. The path's letter case must match the names on disk exactly (`del.STL` if that is
how it was saved), because the lectures are built on Linux. Commit the file to git itself, not
with Git LFS: the build doesn't fetch LFS files. More in the engine's
[scene files guide](https://github.com/adamleon/lysark/blob/main/docs/scene-files.md#models).
(Needs engine v2.13.0.)

## When something breaks

A commit that breaks a lecture doesn't take it down: that lecture keeps its previous version,
the other lectures still publish, and the run is marked with a red ✗ in the Actions tab. To
publish again without a new commit, use **Run workflow** on "Publish lectures" in the Actions
tab rather than re-running an old run.

A green run can still show a "No artifacts named …" error. GitHub was slow to list the upload,
and the run tried the publish again and got it out. Only a red ✗ means something didn't publish.

## Changing the engine version

The engine version is pinned in `package.json` and `package-lock.json`. Editing the version in
`package.json` alone has no effect. To change it, open the Actions tab, pick **Update engine**,
press **Run workflow**, and type the version tag (for example `v2.1.0`).
