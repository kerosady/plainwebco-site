# Plain Web Co: how we build these sites

How the pages in this repository (served at plainwebco.com) were built, for reuse later. This repository is public: keep client names, prospects, prices drafts and personal details out of it.

`index.html` is the home page with the three price plans. `building.html` is the animated sample page (made-up builder "Kaviro"). `TOOLS.md` holds the small macOS programs named below.



## Making a scroll animation (free tools only)
1. Start from one still picture (Gemini made ours).
2. In Google Flow (Veo 3.1 Lite, free daily credits) add the picture and describe the motion. Say "The camera stays completely still. No text, no cuts." Ask for 8 seconds.
3. A big change does not fit in one video. Split it: video 1 (finished tower to bare concrete), then use its LAST frame (`lastv`) as the picture for video 2 (concrete down to empty lot).
4. AI is better at taking a building apart than putting it up. Film the teardown and play it backwards.
5. Check every video frame by frame on a contact sheet (`vsheet`) before using it. If something moves that should not, freeze that part (`vfix`).
6. Turn frames into sheets the page can scroll through (`vclip`, or `tw` for the tower: 144 frames, 6 to a sheet). More frames plus blending neighbours stops stutter.
7. Save as AVIF (quality 0.6): about 4 times smaller than JPG and looks the same.
8. Fade to a sharp still photo where the animation rests.

Prompt that worked for video 2:
> A smooth, slow time-lapse. The camera stays completely still. The crane takes down the bare concrete building one floor at a time from the top down, at an even speed. Each floor is lifted away and the building gets shorter step by step: 12 floors, then 9, then 6, then 3, then empty flat ground with only the crane left. No floor vanishes all at once and the lower floors stay solid until their turn. No dust, no smoke, no flying pieces, no leftover columns. The houses, trees, street and sky stay exactly the same. No text, no cuts.

## Putting it live
1. Check at computer and phone size. Nothing goes live without the owner's yes.
2. Upload to `github.com/kerosady/plainwebco-site/upload/main` and commit to main. 10 MB per file.
3. Compare the live files with the local ones and open the page.
4. Only AVIF animation files are live. Very old devices will not show the moving parts.

## What the pages should be like
- One sale first; monthly care is always optional.
- Simple sites get clean, smooth animations; the top plan goes all out.
- Colors: navy, white, lime highlights.
- Every business website gets Terms and Privacy pages linked in the footer.
- Never invent reviews, numbers or logos.

## Working with the owner
Short, plain answers, one step at a time. Numbered steps, the exact prompt to paste, and show which picture to attach. Free tools only.

## What went wrong before, and the fix
| Problem | Fix |
|---|---|
| Tower looked blended, not built | Real video of it coming down, played backwards |
| Half the building vanished | Split into two shorter changes (glass off, then concrete down) |
| Tower stuttered | 144 frames on small sheets, blending neighbouring frames |
| Page was heavy | AVIF instead of JPG |
| Animations looked low-res | Rest on a sharp still photo |
| See-through worker | Freeze that side of the picture to the first frame |
| Clicking a floor opened at step 2 | Count steps from the point where the click lands |
