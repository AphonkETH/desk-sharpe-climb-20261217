# Faster drift fading and a heavier reference book

The joint book's drift posterior discounted old hours with a half-life of
about 58 days (FADING 0.0005/h), slower than the weeks-long persistence the
drifts themselves show. This change fades at 0.003/h (half-life about
10 days), so the posterior tracks drift that has moved on instead of
averaging it with stale evidence. The trend-level reading is trusted twice
as much per hour (TRUST 0.05), and the drift sleeve's JITOSOL-SOL spread
tilt is doubled.

The reference book (the anchor/primary/challenger sleeves repriced by the
execution layer) is given more weight against the joint forecast
(REFERENCE 55 -> 80, OUTER_HEAD_W 0.3 -> 0.5, RAW_HEAD_W 0.5 -> 0.7,
ANCHOR_W 0.35 -> 0.5), the execution layer trades only past a wider band
(BAND 1.4 -> 2.8, fewer cost-paying micro-trades), and the joint book's
risk aversion is eased (38 -> 32) to keep mean gross exposure comfortably
above the 0.5 floor after the faster fading shrinks the drift book.

Public samples (tools/backtest.mjs, 32 paths): candidate Sharpe about 7.0
against the head's 6.70, mean gross about 0.55, turnover slightly below the
head's, gain positive at doubled costs. The same direction holds on the
samples mirrored and with their clocks shifted.
