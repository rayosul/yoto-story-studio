# Yoto Story Studio

One web page that puts a finished story on a [Yoto](https://yoto.dev) Make Your Own card: narration, cover, and the 16 by 16 picture shown on the player.

Live at https://rayosul.github.io/yoto-story-studio/

- Everything runs in the browser. There is no server, and no passwords or secrets are stored here.
- You sign in on Yoto's own login page. The sign-in stays in that browser until you sign out.
- Yoto's own narrator reads the story. If it is ever unavailable, the page falls back to the free [Kokoro](https://huggingface.co/hexgrad/Kokoro-82M) voice, which runs on your device.
- All stories join one playlist called "Story Card", newest first, so the card is linked once.

## Running your own copy

1. Register a *public client* at https://dashboard.yoto.dev with your page's address as the allowed callback URL and the `user:content:view`, `user:content:manage`, `user:icons:manage` and `offline_access` permissions.
2. Put its client ID in `CONFIG.clientId` in `index.html`. The ID is not a secret.
3. Host `index.html` anywhere that serves https, such as GitHub Pages.

A personal tool. Not made by or affiliated with Yoto.
