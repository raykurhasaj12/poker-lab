# Poker Lab

A free, browser-based No-Limit Hold'em trainer with a live coach. No sign-up and nothing to install: open the page and play. Works on phones and computers.

**Play it here:** https://raykurhasaj12.github.io/poker-lab/

## What's inside

- **Play hands:** heads-up against a bot, with a coach showing your equity, pot odds and the reason behind each recommendation.
- **Full table:** 6-max, with everyone back to 100bb every hand.
- **Cash game:** 6-max where stacks carry over between hands, with side pots and re-buys.
- **Preflop drill:** opening ranges for every seat, plus defending the big blind and the button. The 6-max 100bb charts are simplified from published solver charts, and hands that solvers play two ways accept both answers. Hands you get wrong are saved to a list.
- **Odds drill:** practise counting outs and comparing them with the price.
- **Spot trainer:** postflop decisions with the button against the big blind, graded by how many big blinds each option costs.
- **Peek:** click the eye on any opponent's seat to see their cards mid-hand, even after they or you fold.
- **AI profiles:** play against different styles (nit, tight-aggressive, loose-aggressive, calling station, maniac or balanced). Choose a style for each player (it stays with them as the dealer button moves) or press Random mix, weighted like a typical table: balanced 30%, tight-aggressive 20%, nit 18%, calling station 17%, loose-aggressive 10%, maniac 5%. Press Hide profiles to practise reading players you know nothing about, and Show profiles to check. While shown, the coach adjusts its advice and grades to match. Off by default.
- **Review your session:** import your PokerStars hand history files or the .zip from GGPoker's PokerCraft (No Limit Hold'em cash games and tournaments) after you finish playing. Review your last session, one or more dates, or every session combined to see your results, stats, biggest leaks and a grade for each decision. Stacks of 8 to 40 big blinds are graded with their own preflop charts, which count chips only, not prize money. The files are read in your browser and never uploaded.
- **History:** your sessions, a stats dashboard (VPIP, PFR, 3-bet, c-bet and more), a breakdown of where your chips go, hand replays and "Retry this spot".
- **Study guide and Library:** plain-English maths, and passages from public-domain poker books.

Keyboard: F fold · C check/call · R raise · A all-in · 1–9 pick any option · Enter next hand.

## Your progress is private

Everything you play is saved only in your own browser, using local storage. Nothing is sent to a server, and nobody else can see your history. If you clear your browser data or switch to another browser or device, you start fresh.

## Notes

- The bots follow fixed preflop charts and simple postflop frequencies. They're solid, but they don't play optimally and they don't adapt to you.
- Grades and costs are estimates from equity against a likely range and the price you're getting. This isn't a solver.
- For learning only. No real money is involved.

The whole app is a single `index.html` file with no dependencies apart from Google Fonts.
