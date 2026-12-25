# Hex • Make a sacrifice worth planning

Implementation brief for Claude · [Reviewed revision](https://github.com/AlexTcp/Hex/tree/885eef6954bde001e3aef954cd63ab8a646d2a9d)

## The decision

Build a playable tactical pass around the shrinking board. Can a player give up a valuable capture now to preserve a route, bring in a reserve or exploit a tile they invested in earlier? Keep the twelve battles, one enemy response and capture-all objective.

## 1. Explain danger before commitment

Trace HexBoard, PieceRules, EnemyPlanner, the danger helper and Scoring. The board already colours dangerous moves. Extend inspection of a destination to show which enemy threatens it, the attack line where applicable, and whether that coordinate is due to crumble before another useful move. Distinguish a possible response from a forced loss. Suppress projected responses after the winning capture. Include the current BossModifier and relevant protection such as Mercy Charter. Never consume live RNG to predict a tie.

Reuse selection caching and invalidate on the board stamp. Keep the allocation-free move buffers and Premium Slate presentation. Respect the existing tap-to-move flow with a deliberate inspection gesture on touch. Cancelling must leave selection, turn and reserve intact.

## 2. Build three repeatable dilemmas

Use actual legal board states at radii 2, 3 and 4, accessible through an opt-in practice entry with same-position retry. First, a tempting capture on a collapsing edge competes with saving a piece. Second, deploying a reserve now opens a safe line after the next response but spends the turn. Third, a purchased coordinate competes with a safer central line under an existing boss modifier. No career rewards or changes to the ordinary run.

Record legal alternatives using real turn order. Replay each line through the next two player actions or the end of battle. Show the actual consequence of a loss and how the response differed from a possible threat. Allow immediate retry. If one choice wins every fixture, change the positions before modifying rules.

## 3. Connect the shop to tactics

Preview which owned coordinates can appear at the next radius and how each offered tile effect triggers. Never reveal hidden enemy deployment. Compare matched runs using piece-heavy, reserve-aware and tile-investing policies. If a particular upgrade is consistently unusable, test one isolated pricing or offer correction using the shared economy path.

Run the current project build, documented headless harness, focused rule checks and rendered dev/uiflow scene. Cover all three bosses, promotion, Bishop Echo, a final capture on a threatened tile, pause/resume, battle 12 and preview RNG parity. Report money, surviving pieces, reserves deployed and paid tile activations over at least 30 paired seeds.

**Player question:** Could you explain which risk you accepted before moving?

## Delivery instructions for Claude

Implement the playable changes on a separate design-review-1 branch from the latest origin/main. Read current project instructions and the actual project SDK first. Check for newer work since the linked revision. Preserve existing fixes, unrelated changes and player saves. Use a clean worktree if necessary. Treat proposed scenarios and tuning as experiments. Reuse existing controls, art and test infrastructure. Avoid unrelated engine upgrades or system rewrites.

Work through all milestones, commit coherent changes and run relevant checks with isolated profiles. Compare the same seeds or input traces before and after. Fix regressions, inspect rendered gameplay where available and label unavailable checks. Keep unproven tuning reversible. Leave human feedback unfilled and continue with independent verification.

Commit DESIGN_REVIEW_RESULTS.md with the playable entry point, comparison instructions, actual commands and results, baseline versus changed measurements, limitations, and a five-minute playtest for the question above. Push the implementation branch only. Leave main and this brief intact.
