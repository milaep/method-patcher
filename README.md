# method-patcher

A web page that rewrites the container of H.264 + AAC MP4 files, without re-encoding the video.

**Open it: https://milaep.github.io/method-patcher/**

## How to use it

1. Drop one or more `.mp4` files on the page.
2. Keep the default settings, or change them.
3. Press the patch button. Each patched file saves as `<name>_patched.mp4`.

If your browser asks whether the page may download multiple files, allow it.

## Good to know

- Files are processed in your browser and are never uploaded. The page only loads its fonts from Google Fonts.
- Each file needs one H.264 video track and one AAC audio track. Anything else gives an error and no output file.
- Your original file is not changed.
- The tool only changes the file's structure. It makes no promise about how any platform treats the result.
