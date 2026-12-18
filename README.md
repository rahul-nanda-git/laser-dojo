# Laser Dojo: full-body AR game

**Created by Rahul Nanda** · Powered by [Nearbuystore.in](https://nearbuystore.in)

© 2026 Rahul Nanda. All rights reserved. See [LICENSE](LICENSE).

Play it here: https://rahul-nanda-git.github.io/laser-dojo/

Prop your phone up sideways and step back about 2 metres, so the camera sees you from head to knees. The game draws you as a glowing neon skeleton.

- **Lasers:** a dashed red line flashes as a warning, then the laser fires through the spot where you were standing. Duck under lasers at head height, step aside from vertical ones and lean away from diagonal ones. Each laser you avoid is worth 5 points.
- **Orbs:** punch the green orbs before their timer ring runs out to get 10 points. Gold orbs are worth 25. Punching orbs in a row raises a score multiplier, up to x4.
- **Lives:** you have 3. The game gets faster every 20 seconds, and from level 3 lasers start firing in pairs.
- **Touch mode:** drag a neon fighter with your finger instead. Its hands reach out for nearby orbs on their own.

Body tracking uses Google MediaPipe Pose Landmarker. It runs entirely on the device, so no video leaves the phone.

## Publish to the Play Store

Paste the link above into https://www.pwabuilder.com, choose **Package for stores → Android**, upload `assetlinks.json` to `/.well-known/` in this repository, and upload the `.aab` file to the Play Console. The app opens in landscape.
