- Fix drag & drop that switches items instead of inserting

- uvx distribution -> uvx zv anywhere
    - Migrate to nanobind -> stableABI after Python 3.12+ (still need wheels for Python 3.10/3.11)
    - CI to build the wheels when making a new release
    - CI to upload that to Pypi

- Fix macOS layout when opening very large images

- Refresh current file shortcut

- Check the anti-aliasing situation -> need a mipmap?

- Propose a custom layout (columns x rows)

- File monitoring mode

- Lazy window updates to avoid eating CPU/GPU when not necessary

- Rework "modifiers" -> support more classical annotations as an extra layer that is only baked on save
    - Maybe save them as a separate json metadata? That would also make it easy to generate. Could be a separate file metadata or even in the image metadata?

- Rework resize -> just specify the size

- Rework crop. Should be a button/command that triggers a selection rectangle

- Same for the annotations -> line, etc. Should trigger a mode where the user draws the line

- Then how do we support moving them?

- Add color manipulation tools (like xv + main daltonlens modes + highlight)

- Revisit the client/server mode

- Revisit the python mode