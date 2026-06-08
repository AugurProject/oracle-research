# Zoltar Forks Should Not Cancel Escalation Games

![image](images/escalation_game_fork.png)

When Zoltar, the colored coin core, forks, Sisyphean Exchange currently cancels all escalation games built on top of it. All sides are refunded.

This is a problem.

A user who is losing an escalation game can trigger a Zoltar fork (with a cost of Zoltar Burn), cancel the game, and recover their stake. This delays market resolution and robs winning users of the gains they should have earned. Triggering the fork is also profitable if the attacker is about to lose more in escalation games than the Zoltars burn is (optimistic attack).

Augur V2 has a similar issue, but it was harder to exploit. There, the escalation game causing the fork had to already be in progress before the games targeted for cancellation began. With Zoltar, a fork can happen at any time, so a losing user can trigger one immediately.

## Fix

The obvious fix is: do not refund escalation games when Zoltar forks. Instead, carry them through the fork.

That means the REP locked in escalation games must also be handled across fork universes. There are two possible approaches.

### REP Migration

In this approach, REP locked in an escalation game must migrate to one fork universe.

The problem is deciding who gets to migrate it.

The natural choice is the user who deposited the REP. But if that user is losing the escalation game, they have no incentive to migrate honestly. They can refuse to migrate, grief the other side, or migrate into a lie universe. They may even be able to steal value from migrating open interest.

So REP migration does not work cleanly. We cannot identify a rightful party to control migration of REP that is already committed to an unresolved escalation game.

### REP Duplication

The better approach is REP duplication.

REP locked in escalation games is duplicated into every fork universe. If Zoltar splits into `REP_yes` and `REP_no`, then the active escalation game continues in both universes: one version using `REP_yes`, and one version using `REP_no`.

This avoids the migration problem. No one gets to choose where the REP goes, and the escalation game is not canceled.

The downside is that REP used in escalation games cannot also secure Sisyphean Exchange vaults at the same time, as the REP in escalation games are unable to pick sides. Because of this, escalation-game REP probably should not receive system fees.

This creates a tradeoff. Users need REP available for escalation games, but they may prefer to deposit all of it into fee-earning vaults and hope someone else defends the system.

One possible mitigation is that Sisyphean Exchange already requires users to deposit at least `Security Multiplier` times more REP than the value of open interest. This excess REP could be allowed to participate in escalation games. That way, users could still earn fees while not being locked out of escalation games.

However, if vault REP can also be used in escalation games, the `Security Multiplier` should be increased. Some of the REP in the vault would no longer be exclusively securing the system, so the required collateral buffer needs to be higher.

#### Example
1. Escalation Game A is created with:
   * 100 `REP_genesis` on side A1
   * 200 `REP_genesis` on side A2
2. Zoltar forks into two universes: B1 and B2.
3. Escalation Game A is duplicated into both universes:
   * In universe B1, the game continues using `REP_B1`
   * In universe B2, the game continues using `REP_B2`
4. The balances remain the same in each universe:
   * B1 version: 100 `REP_B1` on side A1, 200 `REP_B1` on side A2
   * B2 version: 100 `REP_B2` on side A1, 200 `REP_B2` on side A2
