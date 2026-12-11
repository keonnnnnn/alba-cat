# 🐱 알바캣 (Alba Cat)

A tiny Korean caf&eacute; part-time-job arcade: read each customer's ticket and serve it with the right key before the timer runs out.

**Play now:** https://keonnnnnn.github.io/alba-cat/

## How to play
- Read the order ticket, then tap one of the three POS keys: **☕ 아메리카노 / 🥐 크로아상 / 🧋 아이스라떼**.
- Some tickets are traps (**🔥 burnt beans / 💣 complaint / 🗑️ food waste**) — use the *clear / calm* key (or pass) instead of serving them.
- 3 hearts. A wrong serve, serving a trap, timing out, or letting a customer walk out costs one heart.
- Four shifts: morning open → lunch rush → afternoon slump → closing happy hour (2× tips).
- Your pay rate and tips are tallied into a **payslip receipt** at the end. Best record is saved in your browser.

Language switches between Korean and English at any time. Sound can be muted.

## Tech
One `index.html` with vanilla JS/CSS and a little Web Audio — no build step, no dependencies, no tracking, no external requests. Scales to phones and desktops (`data-wide` column layout).

## Credits
Made by **DaruLab** · art and code in this repository.
