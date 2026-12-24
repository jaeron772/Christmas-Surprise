# Christmas Surprise — GitHub Pages

A romantic, cinematic Christmas page with a live countdown to **December 25, 2026 at 12:00 AM Philippine time (UTC+8)**. At midnight, the letter and video section unlock automatically.

## Personalize it
1. Open `index.html` in a text editor.
2. Replace `[Name]` in the letter heading.
3. Edit the letter text inside the `letterBody` element.
4. Replace `[Your name]` in the signature.
5. Add your video in this folder and name it exactly `christmas-video.mp4`.
   - MP4 (H.264 video + AAC audio) is recommended.
   - Keep the file reasonably compressed so the page loads quickly.
6. Save your changes.

## Publish with GitHub Pages
1. Create a new GitHub repository (for example, `christmas-surprise`).
2. Upload `index.html`, `README.md`, and `christmas-video.mp4` (if ready) to the repository root.
3. In the repository, open **Settings → Pages**.
4. Under **Build and deployment**, choose **Deploy from a branch**.
5. Select branch **main** and folder **/(root)**, then save.
6. Wait for GitHub to publish the site. Your URL will look like:
   `https://YOUR-USERNAME.github.io/christmas-surprise/`

## Important
- The countdown uses the explicit `+08:00` timezone offset, so it targets Philippine midnight regardless of the visitor's timezone.
- The page unlocks based on each visitor's device clock. A visitor with an incorrect device clock may see it unlock early or late.
- GitHub Pages is public. Anyone with the link can view the page and download public repository assets, including the video. Do not upload anything you want to keep private.
- If you upload a large video, GitHub Pages may load slowly. Compress it first; GitHub recommends keeping Pages deployments within its published size limits.
