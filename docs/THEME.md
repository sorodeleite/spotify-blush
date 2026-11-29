# Applying Spotify Blush

The repository includes `theme/color.ini`, a Spicetify-format color scheme.

## Current upstream capability

The Spicetify Android patches' **Theme colors** feature accepts a desktop Spicetify `color.ini` through Spotify's Spicetify settings. The user can paste the theme and select its color scheme. Android's theme patch requires Android 11 or later; some Spotify screens and hardcoded colors remain unchanged.

## Apply

1. Install a compatible Spicetify Android patch bundle through Morphe Manager.
2. Open Spotify → Settings and privacy → Spicetify → Appearance.
3. Choose **Paste a Spicetify theme**.
4. Paste the complete contents of `theme/color.ini`.
5. Select **Base** as the color scheme.
6. Apply and restart Spotify if prompted.

## Design intent

The Base palette is the light Blush theme: white main and sidebar surfaces, very light gray cards, near-black text, and muted blush-pink accents.

The Dark palette is included as a fallback if the user chooses a dark scheme. It is not the primary design target.

## Known limitations

This palette only changes color roles exposed by the patch. It cannot guarantee that every screen, dialog, icon, image, or hardcoded Spotify color will change. Validate the actual result on a supported Android device before calling the theme complete.
