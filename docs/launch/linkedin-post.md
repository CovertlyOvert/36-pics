# LinkedIn post drafts for 36 Pics

Post these after the site is live at `https://36pics.toormai.com`. LinkedIn suppresses reach on posts with links in the body, so put the link in the **first comment** and say "link in comments".

**Image:** a carousel of 4 screenshots works best (PDF or multi-image). Use `store-assets/ios/` files 01_home, 03_gallery, 04_developing, 06_home_darkroom. Or a single image: 03_gallery.

---

## Draft A (builder story, recommended)

I built a camera app that only lets you take 36 photos. Then it makes you wait to see them.

It's called 36 Pics. Load a roll, shoot up to 36 exposures, and the roll has to "develop" before you can look at a single frame. You pick the wait, from 15 seconds to a week. No retakes, no deleting the blurry one.

Why? My phone has thousands of photos I never look at. When a shot costs nothing, I stop choosing.

A few things I cared about:
→ Three film looks (Classic, Noir, Faded '70s) baked into each photo as you shoot
→ No accounts, no ads, no analytics, no internet permission
→ iPhone and Android from one Flutter codebase

The security person in me made privacy the first design decision rather than the last. If the app never has your data, there is nothing to leak.

I built it with an AI coding assistant doing the heavy lifting on release signing, store assets and compliance paperwork. The taste calls were mine.

Looking for 10 to 15 friends to beta test before it hits the App Store and Google Play. Comment or DM if you want in.

Link to the full story in the comments.

#buildinpublic #flutter #privacy #indiedev #photography

**First comment:** The story, screenshots and privacy policy: https://36pics.toormai.com/blog/one-roll-36-shots/

---

## Draft B (short, punchy)

Shoot 36 photos. Then wait.

I built 36 Pics, a camera app that gives you one roll and makes it develop before you can see it. No accounts, no ads, no tracking.

Beta testers wanted (iPhone and Android). Comment "roll" and I'll send you the invite.

Link in comments.

---

## Draft C (security angle, if you want to land the privacy point for your network)

A privacy policy should be able to say "we don't collect your data" and be true.

For my side project, a film-style camera app, I made that a build constraint:
→ no accounts or servers
→ no third-party SDKs
→ release builds request no internet permission
→ photos stay in private app storage until the user taps Save, and the app asks for add-only access to the photo library

Result: the App Store privacy label and Google Play data safety form both read "data not collected", and the full privacy policy fits on one screen.

Data you never collect can't be breached, subpoenaed or sold. It's the cheapest control there is.

App is 36 Pics. Beta testers wanted. Link in comments.

---

## Before you post
- Add one personal line in Draft A about why you wanted this (for example a trip, a disposable camera you remember). Real detail beats the generic hook.
- Check the site is live and that `privacy@` and `support@` actually forward.
- Don't promise a launch date. "Beta now, store launch after" is safe.
- Tag nobody unless you mean to. Disclosing the AI-assisted build is your call; Draft A does, delete that paragraph if you'd rather not.
