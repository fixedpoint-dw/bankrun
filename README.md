# The Bank Run Game

A browser-based, mobile-friendly classroom experiment based on **Garratt & Keister (2009), "Bank runs as coordination failures: An experimental study," _Journal of Economic Behavior & Organization_ 71, 300–317.**

Students play depositors who each have $1 in a bank. Leaving it in pays $1.50 if the bank survives the round; withdrawing returns $1 while the vault has cash. Too many withdrawals drain the vault and everyone still deposited gets $0. The instructor toggles the paper's two treatments — random forced withdrawals ("liquidity shocks") and one vs. three withdrawal opportunities — and watches runs snowball in real time.

Everything lives in a single `index.html`. Firebase Firestore is the shared state; the **instructor's browser is the game engine** (it assigns groups, draws forced withdrawals, closes each opportunity, and settles payoffs), so keep the admin tab open while playing.

## Setup (one time)

1. **Firebase console** (project `bankrun202607`, already configured in `index.html`):
   - Build → **Firestore Database** → Create database (production or test mode, any region).
   - Firestore → **Rules** → paste and publish:

     ```
     rules_version = '2';
     service cloud.firestore {
       match /databases/{database}/documents {
         match /games/{game} {
           allow read, write: if true;
         }
         match /games/{game}/{sub=**} {
           allow read, write: if true;
         }
       }
     }
     ```
     (Open rules are fine for a low-stakes classroom game; lock down or delete the project after the semester.)

2. **GitHub Pages**:
   - Create a repo, add `index.html` (and this README) to the root.
   - Settings → Pages → Deploy from branch → `main` / root.
   - Your game URL is `https://<username>.github.io/<repo>/`.

## Running a class session

1. Open the URL, sign in under **Instructor sign-in** with password `arbitrageur`. Leave the session-code box blank to create a new session — you get a 4-letter code (e.g. `GOLD`). Project this screen.
2. Students open the same URL on their phones, enter the code and their name.
3. In the **Control room** tab, pick the treatment and press **Start round**:
   - **Withdrawal opportunities:** 1 (one-shot game) or 3 (decide, observe your bank's withdrawals, decide again — the paper's dynamic treatment).
   - **Random forced withdrawals:** off, or on. With 1 opportunity the draw is 0/1/2/3 forced per bank with probabilities ⅛, ⅜, ⅜, ⅛; with 3 opportunities each opportunity has a 50% chance one remaining depositor is forced (the paper's calibration — same cumulative distribution).
   - **Bank strength:** liquidation rate 0.60 (absorbs 2 withdrawals) or 0.80 (absorbs 3) — the paper's stage 1 vs. stage 2 payoffs.
   - Group size, decision timer, and a "practice round" toggle (payoffs shown but not banked).
4. Groups are reshuffled randomly every round. Rounds run themselves: the timer closes each opportunity, feedback is shown, and payoffs are settled. Use **Live groups** to watch each bank's vault drain, and **Results & charts** to show the class the voluntary-withdrawal-rate and bank-run charts.
5. **End game** freezes everything and shows students their final balance. To resume a session later, sign in with the password and the session code.

## Suggested lesson arc (mirrors the paper)

1. 1–2 practice rounds, shocks **off** → the class coordinates on the good equilibrium; no runs.
2. Shocks **on**, **1 opportunity**, fragile bank → occasional unlucky runs, little contagion.
3. Shocks **on**, **3 opportunities** → students watch withdrawals mid-round; exposure to a run makes them run earlier next time — the snowball from Fig. 2 of the paper.
4. Switch to the **sturdy bank** (0.80) → runs calm down: liquidity buffers as policy.

Discussion hooks: Diamond–Dybvig multiple equilibria, why observing a queue outside the bank is destabilizing when motives are private information, Bayesian updating (a student who wasn't forced should infer forced withdrawals are *less* likely than they look), deposit insurance and lender-of-last-resort as equilibrium selection.

## Notes

- The admin password is checked client-side (`arbitrageur` in `index.html`) — this is a classroom convenience, not security.
- If the admin tab sleeps (phone lock, laptop lid), the round pauses; reopen the tab and it catches up.
- Works for any class size; leftover students are folded into groups of ±1 around the target size, and the payoff math scales.
