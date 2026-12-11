# aiSuited poker glossary

[English](glossary.en.md) · [Español](glosario.es.md) · [Português](glossario.pt.md)

The 178 terms in the aiSuited desktop app, in alphabetical order. [Start with the basics](basics/glossary.en.md).

[0–9](#09) · [A](#a) · [B](#b) · [C](#c) · [D](#d) · [E](#e) · [F](#f) · [G](#g) · [H](#h) · [I](#i) · [K](#k) · [L](#l) · [M](#m) · [N](#n) · [O](#o) · [P](#p) · [Q](#q) · [R](#r) · [S](#s) · [T](#t) · [U](#u) · [V](#v) · [W](#w)

## 0–9

- **3-bet**. A reraise over the first raise. In the usual preflop naming, the big blind counts as the first bet.
- **4-bet**. The next raise after a 3-bet.

## A

- **ABI**. Average buy-in across your tournaments, with an explicit convention for fees and re-entries.
- **Action**. Whose turn it is to act, or the betting activity in a hand or a game (“the action is on you”, “a lot of action”). The meaning depends on context.
- **Add-on**. An extra chip purchase the tournament allows at a set time or under set conditions.
- **AF**. Aggression factor: usually bets plus raises divided by calls, under the stated convention.
- **AFq**. Aggression frequency: uses a different denominator from AF, so the two aren’t interchangeable.
- **Air**. A hand with little showdown value in that specific spot; it doesn’t mean exactly zero equity on every street.
- **All-in adjusted**. Replacing certain all-in results with their equity value, as the software defines it; it doesn’t remove all variance.
- **Alpha**. The fold frequency at which a zero-equity bluff breaks even, in a defined risk-reward model.
- **Ante**. A forced contribution separate from the blinds. Depending on the rules, everyone pays it or a single seat covers it for the table.

## B

- **Backdoor**. A draw that needs help on both remaining streets, like two running cards of the same suit.
- **Balance**. Organizing your actions and ranges to limit your opponent’s profitable responses; it doesn’t mean using equal frequencies.
- **Barrel**. A bet on a later street as part of an aggressive line; double and triple barrel mean you keep firing street after street.
- **bb/100**. Big blinds won per hundred hands. Not to be confused with big bets in limit games.
- **Best response**. The strategy that gets the most out of a fixed opposing strategy.
- **Bet**. The first wager of a betting round, when the action lets you open it.
- **Big blind ante**. The whole table’s ante, paid by the big blind. Check the room’s rules for what happens when that player is short.
- **Blind**. A forced bet posted before anyone sees their cards. Small blind and big blind are also the names of those two positions.
- **Block bet**. A small bet that tries to set the price or get thin value. The name alone doesn’t make it the right play.
- **Blocker**. A card in your hand that removes relevant combos from your opponent’s range. Depending on what it removes, it can make an action better or worse.
- **Bluffcatcher**. A hand that beats the bluffs in question and loses to the relevant value range.
- **Bomb pot**. A hand where everyone puts in a set amount and the action starts differently, often straight on the flop; it needs its own rules.
- **Bootstrap**. Resampling to study the distribution of an estimate; it has to respect the relevant dependence structure.
- **Bounty**. A prize for knocking out a player, according to the event’s rules.
- **Bring-in**. The forced opening bet in some stud games, assigned by the upcards according to the game’s rules.
- **Bubble**. The point just before the money or a significant pay jump. How much pressure it creates depends on every stack and the payouts.
- **Bubble factor**. The ratio between the money you stand to lose and to gain in comparable scenarios; not a personal constant.
- **Button**. The marker for the nominal dealer. It sets the order of play, but it isn’t automatically last to act in every game or spot.
- **Buy-in**. The cost of entry. In tournaments, separate the part that goes to the prize pool from the fee and any other components.

## C

- **Call**. Matching the amount owed, capped by your stack if you’re all-in.
- **Cap**. A limit: on rake, on the number of bets in a round, or on the most a player can risk. Always say which one you mean.
- **Capped range**. A range missing some of the strongest hands because of the line taken or the model; that doesn’t automatically make it weak.
- **Card removal**. The drop in possible combinations caused by cards you know about.
- **Cash game**. A game where the chips stand for real money at the value the table’s rules set.
- **CFR**. Counterfactual regret minimization: a family of algorithms that learn strategies in extensive-form games by minimizing counterfactual regret.
- **Check**. Passing the action without betting when there’s no bet to call.
- **Check-raise**. Checking, then raising another player’s bet in the same round.
- **Chip EV / cEV**. Expected value measured in chips, without converting it non-linearly into prize money.
- **Chip leader**. The player with the most chips in a given scope: the table or the tournament. Not necessarily the same person.
- **Cold call**. Calling a raise without having already put voluntary money into the pot. Check the exact stat definition your tracker uses.
- **Collusion**. Improper cooperation between players who should be competing independently.
- **Combo draw**. A hand with several ways to improve, like a flush draw plus a straight draw; shared outs don’t count twice.
- **Connected board**. A texture whose ranks make straights or close draws easy; it’s a matter of degree, not a yes-or-no label.
- **Continuation bet**. A bet on the next street by the previous street’s aggressor, under the conditions your analysis or tracker defines.
- **Counterexploit**. A response that takes advantage of the weakness an opponent opens up by deviating.
- **Counterfactual regret**. A measure of what you lost by not taking an alternative action, with a specific counterfactual weighting.
- **Counterfeit**. A card that makes your holding less useful, especially in low games and in hands that relied on one specific component.
- **Coverage**. Being able to bust an opponent because your stack is big enough to cover theirs; it’s a relationship between two players.

## D

- **Datamining**. Collecting histories of hands you didn’t play, or other broad data extraction; never assume it’s allowed.
- **Dead card**. A known card that can no longer appear in any relevant future deal.
- **Dead money**. Chips already in the pot that are up for grabs. It doesn’t mean money with no owner, or that nobody paid for it.
- **Deal**. A prize split the event allows. To value it you need the prizes, the stacks and the full terms.
- **Delayed c-bet**. A continuation bet held back a street: the aggressor checks the first street available and bets a later one.
- **Dominated hand**. A hand whose winning chances overlap badly with another’s, like an ace with a worse kicker.
- **Donk bet**. A lead by a player who wasn’t the previous street’s aggressor, before that aggressor acts on the new street.
- **Double gutshot**. Two different gaps that can complete a straight, subject to card removal and to how clean the outs are.
- **Draw**. A hand that needs to improve to a specific hand. Whether it’s profitable depends on the price, how clean the outs are and the action still to come.
- **Drift**. A change over time in a distribution, in behavior or in the playing conditions.

## E

- **Effective stack**. The most two players can win from or lose to each other: the smaller of their two stacks. Multiway, there isn’t always a single effective stack that works for every pot.
- **Equity**. Your expected share of the pot at showdown, given defined ranges, cards and rules.
- **Equity realization**. How much of a reference equity a hand actually captures once the betting plays out; state the exact definition you use.
- **EV**. Expected value: the weighted average of the possible outcomes under a model.
- **Exploit**. A deliberate deviation to take advantage of an identified mistake or pattern in an opponent, at the risk of a wrong read or of them adjusting.
- **Exploitability**. How much a strategy loses to the best possible counter-strategy; how it’s defined and normalized depends on the game.

## F

- **FGS**. Future game simulation: plays out upcoming positions, blinds and decisions before applying a final valuation.
- **Float**. Calling with the plan of taking the pot on a later street; it doesn’t necessarily mean you have zero equity right now.
- **Flush draw**. A draw to a flush. Say whether it’s the nut draw and how many hole cards the game makes you use.
- **Fold**. Giving up the hand, and any chance of winning the pots you were in.
- **Fold equity**. The part of your EV that comes from opponents folding; it isn’t a number of outs.
- **Freeroll**. Either a tournament with no money entry fee, or a strategic spot with extra upside and no matching downside; they’re different meanings.
- **Freezeout**. A tournament where you can’t buy back in once you bust, unless the event’s rules use the term differently.
- **Frequency lock**. Locking aggregate frequencies without necessarily fixing every combo.

## G

- **Game integrity**. The practices and controls that protect independent competition and compliance with the rules.
- **Geometric sizing**. Betting the same fraction of the pot on each street so the pot grows along a set path.
- **Ghosting**. Someone else making decisions for an account or a player during play, in the usual sense of the term.
- **GTO**. The usual label for equilibrium-oriented strategies; say which game, which approximations and which accuracy metric.
- **Gutshot**. An inside straight draw: only one rank fills the gap, in the standard Hold’em sense.

## H

- **Hand history**. The record of a hand, with its actions and any other data available; the format and permissions depend on the platform.
- **Holdout**. Data set aside to test a hypothesis, which wasn’t used to pick or design it.
- **HUD**. Stats shown at the table during play, only usable where the rules allow it.

## I

- **ICM**. Independent Chip Model: puts a money value on chips through the odds of each finishing position based on the stacks, under specific assumptions.
- **Implied odds**. The expected value of future winnings that aren’t in the pot yet.
- **Indifference**. When two actions are worth the same for a given type of hand within a model.
- **Information set**. The set of situations a player can’t tell apart with the information they have.
- **Isolation raise**. A raise meant to play a good pot against one specific player; it doesn’t guarantee you end up heads-up.
- **ITM**. In the money: the share of entries that reach the prizes. On its own, it doesn’t tell you whether you’re profitable.

## K

- **Kicker**. A side card that breaks ties between hands of the same category when it plays in the best five.

## L

- **Leakage**. Accidentally using evaluation or future information while building the model or the hypothesis.
- **Leveling**. Thinking about what someone thinks you think. Without evidence, it can turn into an empty chain of guesses.
- **Limp**. Entering the pot by just calling the big blind when nobody has raised.
- **Linear range**. A range picked roughly in order, from the strongest hands down to weaker ones for that spot.
- **Lowball**. A family of games where low hands win under a specific ranking; ace-to-five and deuce-to-seven aren’t the same.

## M

- **Makeup**. The contractual balance of losses still to be recovered from future profits; what it does depends on the contract, not on a casual definition.
- **Markup**. A multiplier on the face cost of a share being sold; it doesn’t guarantee the buyer positive EV.
- **MDA**. Mass data analysis: aggregate study of a large set of hands or decisions, with a defined population and methodology.
- **MDF**. Minimum defense frequency: in a simplified model, how often you need to continue so certain bluffs don’t profit automatically. Not a universal obligation to call.
- **Merged range**. A betting range that includes a broader, continuous band of hands with relative value.
- **Metagame**. The context of expectations, history and adjustments that changes how strategies are read or chosen.
- **Min-cash**. The smallest prize in a payout structure.
- **Mixed strategy**. Using several actions with set probabilities. It doesn’t mean making random decisions with no structure.
- **Money EV / $EV**. Expected value in money, for example after putting a value on a tournament’s finishing positions.
- **Monotone**. A flop with all three cards of the same suit.
- **Multi-accounting**. Using several accounts in ways the operator prohibits.
- **Mystery bounty**. A format where some knockout prizes are revealed through a mechanism the tournament defines.

## N

- **Nash equilibrium**. A set of strategies where no player can do better by changing only their own while everyone else’s stays fixed.
- **Nodelock**. Locking the strategy at one or more nodes before re-solving the responses.
- **Nut advantage**. Having relatively more of the very strong or nut hands that matter for the pressure in that spot.
- **Nut potential**. A hand’s ability to make the nuts on future runouts, separate from its current strength.
- **Nuts**. The best possible hand given the known cards and the rules at that moment; it can lose that status on a later street.

## O

- **Off-policy evaluation**. Estimating how a policy performs using data produced by a different policy, under demanding assumptions.
- **Open-ended straight draw**. A straight draw that can complete at either end; not every one of its outs is necessarily a winner.
- **Open-raise / RFI**. The first voluntary raise in a pot nobody has raised yet (raise first in).
- **Opportunity**. A spot where an action could have happened; it sets the denominator of a frequency.
- **Overlimp**. Calling behind one or more limpers without raising.

## P

- **Paired board**. A board with at least one rank showing twice.
- **Pat hand**. A hand a player keeps without drawing any cards in a draw round.
- **Pay jump**. The increase in prize money from one finishing position to the next.
- **PFR**. Preflop raise: how often you raise preflop, depending on the denominator used.
- **PKO**. Progressive knockout: part of each bounty can be added to the bounty on the head of the player who won the hand.
- **Polarized range**. A betting range concentrated on strong hands and bluffs, with less weight on medium hands.
- **Pot odds**. The extra cost to continue compared with what you can win; on a call that closes the action, it gives you an equity threshold.
- **Probe**. Betting a later street after the previous aggressor checked. For stats, pin down the position and the sequence.
- **Push/fold**. A model or strategy that limits certain decisions to all-in or fold.

## Q

- **QRE**. Quantal response equilibrium: a model where players respond probabilistically to the payoffs, with a sensitivity parameter.
- **Quartering**. Getting roughly a quarter of a pot by splitting one half and losing the other, in a standard split.

## R

- **Rainbow**. A flop with three different suits, so there’s no immediate two-card flush draw in Hold’em.
- **Raise**. Increasing a previous bet. The minimum raise and whether the betting reopens depend on the rules and on the size of the last raise.
- **Rake**. The house’s cut of the game. Its structure varies by format, pot size and room.
- **Range**. The weighted set of private hands a player can hold given the information and the actions, not just an unweighted list.
- **Range advantage**. One range being stronger than another by some metric; on its own, it doesn’t tell you the best bet size.
- **Re-entry**. A new entry under the event’s conditions after your previous entry is over.
- **Rebuy**. Buying more chips under specific conditions. Not necessarily the same thing as a re-entry.
- **Redraw**. An extra way to improve a made hand, or to get back in front after your opponent improves.
- **Reshove**. Going all-in over a previous open or bet.
- **Reverse implied odds**. The risk of losing more later when an apparent improvement is still dominated or leads you to pay off.
- **Reversion trigger**. A condition set in advance for scaling back or dropping an exploit when the evidence changes.
- **Risk premium**. The extra equity you need beyond the chip price because results are valued non-linearly, when the spot is defined that way.
- **Robust exploit**. An adjustment that still performs acceptably against several plausible reads on your opponent.
- **ROI**. Profit divided by investment. Spell out how you count fees, re-entries, prizes and the time period.
- **RTA**. Real-time assistance: help deciding plays while you play. Check the applicable rules for whether it’s banned and how far that goes.
- **Run it twice**. Dealing the rest of the board twice to split a pot that’s already set, where it’s allowed and agreed.
- **Runout**. The community cards still to come. In analysis it can mean a single card or the whole rest of the board.

## S

- **Satellite**. A qualifier whose prize can be an entry or a seat, often paying several qualifiers the same.
- **Scoop**. Winning every relevant part of a split pot.
- **Seat equity**. The probability or value of winning one of those seats, under a model.
- **Selection bias**. Distortion caused by how observations get into the sample, like studying only hands that were shown down.
- **Short stack**. A small stack relative to the blinds, the other players or the structure; there’s no universal cutoff.
- **Shot-taking**. A controlled try at a higher stake or a bigger game, with set criteria for moving up and for stepping back.
- **Shrinkage**. Pulling estimates toward a reference, especially useful with small samples or many segments.
- **Side pot**. A separate pot contested only by the players who matched that level of contribution.
- **Simpson’s paradox**. An overall association that changes or flips once you split by subgroup, because of how the subgroups are made up.
- **Snow**. Representing a strong hand in a draw game with a line like standing pat on a hand that can’t win at showdown.
- **SPR**. Stack-to-pot ratio: the remaining effective stack divided by the pot, measured at a given point in the hand.
- **Squeeze**. A reraise after an open and at least one call.
- **Stab**. An opportunistic bet after the action checks to you. Different tools don’t share a single stat definition for it.
- **Staking**. Funding someone’s entries or play in exchange for a share of the results, under an agreement.
- **Standard deviation**. The square root of variance, in the same units as the result you’re measuring.
- **Standard error**. The uncertainty of an estimate such as an average, under sampling assumptions; it isn’t how swingy a single hand is.
- **Stop-loss**. A loss limit you set in advance; it doesn’t change the odds of the next card.
- **Straddle**. An extra blind bet. Where it can be posted and how it changes the action depend on the table’s rules.

## T

- **Table selection**. Legitimately choosing favorable game conditions within the rules of the environment.
- **Table stakes**. You play only with the chips you have on the table for that hand; you can’t add money in the middle of it.
- **Tilt**. Worse decisions tied to emotions or to losing self-control; not every strategic mistake is tilt.
- **Tracker**. Software that organizes hand histories and calculates results or stats.
- **Tree abstraction**. Cutting down the set of actions or states the game tree represents; it can change the solution.
- **Two-tone**. A flop with two cards of one suit and one of another.

## U

- **Unblocker**. Not holding a card, which keeps the opponent combos you want in play, like bluffs when you’re calling.
- **Uncalled bet**. The part of a bet nobody called. It normally goes back to the bettor and isn’t counted as a win against anyone.
- **Upcard**. One of a player’s own cards dealt face up for everyone to see, in games like stud.

## V

- **Variance**. How spread out results are around their average; it isn’t the same as bad luck or a strategic mistake.
- **VPIP**. Voluntarily put money in pot: how often you put chips in preflop by choice, as the software defines it; forced blinds on their own usually don’t count.

## W

- **Weighted combo**. A card combination multiplied by how often it reaches that spot or takes that action.
- **Wheel**. A2345. Its value depends on the game: a five-high straight, or the best possible low in certain variants.
- **Winrate**. How much you win per unit of volume, usually bb/100 in cash games.
- **Wrap**. An Omaha draw where several combinations of your hole cards give you lots of ways to make a straight.
- **WTSD**. Went to showdown: how often you reach showdown out of a defined set of hands, usually the ones that saw the flop in Hold’em.
- **WWSF**. Won when saw flop: how often you win the hand among the ones where you saw the flop, with implementation details that vary.

Source: WikiPoker, volume 17, edition 1.1. English definitions adapted and translated by aiSuited. [Definitions as shipped in aiSuited](https://github.com/fastestShipper/aisuited/blob/8dd09acacb156b6d9a4f0708dca985926e898f18/ui/estudio/glosario.en.json) · [CC BY-SA 4.0](LICENSE.md).
