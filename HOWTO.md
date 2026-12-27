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
3. Before uploading, confirm the live files equal your last copy. After, wait a minute or two, compare the live files with the local ones and open the page.
4. Only AVIF animation files are live. Very old devices will not show the moving parts.

## Buttons and scroll movement (settled after trying more)
Glowing, looping shine, wobble, dot bursts, cards sliding in from the sides, a drifting receipt and a top progress bar were all tried, then removed: together they looked generic. What stayed:
- Buttons rise 2px on hover (`translate:0 -2px`) and press to `scale:.97`. Colors change in .15s.
- Green buttons get ONE quick shine on hover (a `::after` stripe moving across in .5s). Nothing runs on its own.
- Sections fade up 12px once as you scroll (`.rv` then `.in`, added by script so the page shows without it).
- Hover effects sit inside `@media(hover:hover)`; everything is off with reduced motion.

## Scroll scene speed
On `building.html` the `PACE` map sets each scene's height. About 5 wheel scrolls (70% of the screen height) per thing shown felt right: not rushed, not slow.

## Contact form with no server (free)
1. A Google Apps Script web app (deployed by the owner: run as me, access Anyone) receives the form, emails the business inbox and sends the writer a fixed confirmation.
2. The page checks the phone format and that the email's domain can receive mail (`https://dns.google/resolve`).
3. A hidden trap field catches simple bots.
4. A switch "Online / Physical store" shows a required store-location box.
5. After editing the script: Manage deployments, then New version, or the old code keeps running.
6. A text alert through a phone carrier's email-to-text address never arrived in testing. Rely on email.
Say on the Privacy page where the form data goes.

## Checking for a generic look (unslop)
1. List the signs on every page, show them with a short direction, and wait for a yes.
2. Keep the brand colors, font and section order.
3. Read the words too: grammar, repeated lines, and claims that are not true yet.

## Names on the price plans
The top plan is "Interactive website". "Preview" means only the free look before paying, so no plan is called that. Use the same plan names on the home page, Terms and any document a customer gets.

## What the pages should be like
- One sale first; monthly care is always optional.
- Simple sites get clean, smooth animations; the top plan goes all out.
- Colors: navy, white, lime highlights.
- Every business website gets Terms and Privacy pages linked in the footer.
- Never invent reviews, numbers or logos.

## Working with the owner
Short, plain answers, one step at a time. Numbered steps, the exact prompt to paste, and show which picture to attach. Free tools only. Show changes in a preview first. If the owner asks for an effect that may look generic, say so plainly and let them choose.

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
