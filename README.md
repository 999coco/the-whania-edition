# The Whania Edition — final update

## Open and play
1. Extract `the_whania_edition_FINAL.zip`.
2. Open `the_whania_edition/index.html` in Chrome, Edge, Firefox or Safari.
3. Whania's starter private code is `WHANIA2026`; she can change it in Profile & Settings.

## Changes in this update
- Ball speed stays at the original starting speed up to 20 points, then ramps up gradually.
- Whania has three lives; Others has one chance and no visible three-heart/lives counter.
- Others get a large, clear live score display and an easy-to-read all-time high score.
- Bigger, more legible game labels, buttons and touch targets for mobile play.
- Mobile layout uses a large responsive play field and touch-friendly paddle movement.
- The game object is restored to a round, bouncy, glossy red superhero-face orb with white eyes and web detailing. All five mask choices use the same red spherical Spidey-inspired design family, with different red/web/eye variations rather than unrelated colors or shapes.
- Afaq is the creator; the game is made for Whania. Coco is the cow's first-person cheerleader voice.
- Earlier features remain: Whania profile, opponent selection, mask selection, three Whania lives, Coco encouragement, varied Whania win/apology screens, real flower bouquet images, Others quick play/result screen, optional photo upload/crop up to 10 MB, and top-ten leaderboard.

## Current limitations
- All profile details, photos, Whania's stats and the top-ten leaderboard are stored locally in the current browser/device. They do not sync across phones/computers. Online synchronization requires a cloud database and secure authentication/rules.
- Real rose/peony bouquet images are loaded from external image URLs and require an internet connection.
- The five red sphere/mask choices are original SVG illustrations generated in the game page, not separate photorealistic 3D image files.
- No paid plan or billing integration is configured. External free tiers and terms can change.


## Latest gameplay tuning update
- Points / PTS HUD is significantly larger and more legible.
- Game court is taller and more portrait-oriented rather than simply wider.
- Paddle is shorter (16% of court width) and the collision zone matches the new paddle size.
- Ball speed increases by 10% for every 10 points: 10 points = 1.1×, 50 = 1.5×, 100 = 2× (100% faster than the initial speed), 200 = 3×, and continues increasing without a cap.


## Latest ball appearance and speed update
- All five selected game orbs now use the same deep dark crimson-red shell, black web pattern, and bright white eye lenses.
- The five options differ through their eye expressions rather than unrelated color schemes.
- Speed remains at 1× through 9 points. At 10 points it jumps to 2×. Every additional 10 points adds another 0.1×: 20 points = 2.1×, 50 = 2.4×, 100 = 2.9×, and it continues increasing without a cap.
- Paddle collision uses a swept crossing check to improve hit registration as the orb accelerates.


## Latest refinement
- Speed is now interpolated continuously point by point: 1× at 0 points, 2× at 10 points, then +0.01× per point (equivalent to +0.1× every 10 points). This removes abrupt speed jumps at score milestones.
- Coco's speech bubble is narrower, smaller, lighter, and clamped to two lines so it covers less of the play field.


## Latest correction: live game orb and global high score
- The actual moving object during gameplay (for both Whania and Others) now uses a dedicated in-game SVG renderer with a clearly saturated dark-red Spider-Man-inspired shell, black web pattern, glossy red highlights and white eyes. It no longer relies on the selection preview rendering.
- Whania's personal best is now included when calculating the all-time high score displayed to Others. The global value is the maximum of Whania's best and the best score in the Others top-ten list.
- Footer wording is now exactly: “Made with love for Whania ♡”.


## Latest mobile/Safari layout update
- The Others name-entry form is top-aligned on phones instead of being vertically centered low on a tall page.
- Gameplay uses the dynamic iPhone Safari viewport (`100dvh`) and fits the header, score and play field into one visible screen.
- The play field takes the remaining height instead of retaining a 540px/78svh minimum that pushed the lower game off-screen.
- Removed the duplicate Others live-score card on phones; the larger PTS badge remains the single live counter.
- Compact mobile scoreboard, header, high-score line, cow bubble and paddle proportions.
- Separate compact landscape-phone rules. Desktop layout is preserved outside the mobile breakpoints.


## Latest thumb-safe phone-game controls
- Mobile scoreboard is compressed into an Instagram-inspired horizontal arrangement: player scores sit beside their avatars, with VS centered.
- A dedicated lower touch rail accepts thumb movement. The visible paddle is positioned above the rail, so the thumb no longer covers the paddle / landing target. It works identically for Whania and Others.
- The paddle now stays aligned with its real collision area on both touch and desktop layouts; ball release remains tap-to-start.
- Whania's result screen now uses ten one-line victory messages and ten one-line apology messages. The selected line is not repeated in a second note box, and the same line is not selected twice consecutively.


## Phone interaction notes
- On iPhone Safari, place the thumb on the slim rail at the bottom of the play area and slide left/right. The paddle stays visible above the thumb and shows the actual landing position.
- Tap the play area once to release the mask. After release, use the lower rail to steer.
- For laptop play, move the mouse across the play area as before.
- Whania's win/loss message is a single short line. There is no repeated copy in the note panel.
