# One roll, 36 shots: a camera app that makes you wait

**3 December 2026** · Ankit Anurag

The first point-and-shoot camera I ever got was a gift from my parents, and it was very special to me. I remember it took a roll of 36 exposures.

That limit is what made it valuable. I knew I would never get a 37th, so every frame had to be something I truly wanted to keep as a memory.

Today we pull out our phones for anything and everything. Most of those photos end up in a graveyard of pictures and videos we rarely go back to. On my recent trips I've felt it: I take far more pictures than I actually wanted, and they just sit in my gallery.

36 Pics is that old roll as an app. You load a roll, shoot up to 36 exposures, and then the roll has to develop before you can look at a single photo. It started as a side project, mostly for me.

## How it works

- **Load film.** Name the roll and pick a film stock.
- **Shoot.** A plain viewfinder with tap to focus, pinch to zoom, flash and a front or back camera. A frame counter shows what you have left.
- **Develop.** When the roll is done, it is sealed. You choose how long the wait is, from 15 seconds to a week, and the countdown keeps running while the app is closed.
- **Relive.** A developed roll opens as a grid of polaroid prints. Save them to Photos if you want to keep them.

There is no retaking or deleting a single frame. A blurry shot stays in the roll, which is part of the point.

## The look is baked in

Three film stocks: **Classic** (warm and contrasty), **Noir** (black and white, deep shadows) and **Faded '70s** (low contrast, a warm cast). The look is applied to each photo as you take it, not as a filter afterwards, so you can't undo it. You can switch stock halfway through a roll, and the roll is then labelled Mixed.

There are two themes as well: Vintage, cream and brown like a photo album, and Darkroom, near-black with a safelight red.

## Private by design

My day job is security, so the privacy design came first. The safest data is the data you never collect.

- No accounts, no ads, no analytics, no third-party SDKs.
- The release builds ask for no internet permission, so there is nothing to send even by accident.
- Photos live in the app's private storage. They only reach your Photos library when you tap **Save to Photos**, and the app asks for add-only access, not for permission to read your library.
- The only other permission is the camera.

That is why the App Store privacy label and the Google Play data safety form both say the same thing: data not collected. The full policy is short enough to read: [privacy policy](../../privacy/).

## How it was built

36 Pics is written in Flutter, so one codebase ships to both iPhone and Android.

## What's next

I'm running a small beta with friends and family before the App Store and Google Play launches. If you would like to try it, or you have feedback, get in touch through the [support page](../../support/).

The point of the app is to take fewer photos and look at them properly.
