# Thirty-Two Green Checks

*My son said the enemy hive in his space game had stopped working. All 32 of its checks passed. He
was right, and one of those checks had been written to protect half of the problem.*

Squad Leader: Frontier is a space game I build with and for my boys. On 23 December it got a new
enemy: the Rival Hive, a big base in a far corner of the map that sends out a swarm of small ships.
You thin the swarm, the hive is stunned for ten seconds, and you hit it. Beat it, and it rebuilds
after five minutes of play.

As with my other projects, an assistant wrote the code from my direction. My part here was taking
the report seriously, guessing at the cause, saying yes to the fix, and running the public deploy
myself.

---

## 1. The report

Three days later, on 26 December, I sent this:

> My son is telling me the enemy hive is no longer working. Can you check to confirm what he's
> talking about? He may be destroying the hive before it grows.

The first part was his. The second was my guess.

## 2. Everything passed

The copy he plays matched the copy on my computer, so nothing had broken on its way online. The
hive's own two test scripts, 32 checks in all, passed on the live game.

It would have been easy to stop there and tell him it was working.

## 3. The first bug: it wouldn't come back

Reading the hive's rules turned up something odd. A beaten hive would not return while the player
was close to its spot. That was on purpose, so it could never pop up on top of someone. But nothing
in the game said so.

So the check that mattered was to do what a kid would do: beat the hive, then wait right there for
the rematch. The countdown reached zero and nothing happened. After fifteen minutes of game time it
still hadn't come back. Flying away brought it back at once.

One of the 32 checks was called "never comes back on top of you." It moved the clock past the five
minutes, confirmed the hive was still gone, and passed. It was testing the rule exactly as written.
The rule was the bug.

At that point I was told my guess was only partly right: a strong player could beat the hive in
about 17 seconds, but the fight itself worked.

## 4. The second bug: one bump

It didn't work, and my guess was better than that. While fixing the first bug, the assistant
checked what happens when a ship touches the hive, so its return couldn't hurt anyone. One line of
code handles bumping into ordinary enemies: you take a small dent, and the enemy is destroyed.
Bosses and a few big ships are excused from that line. The hive had been left off the list.

One bump destroyed a hive at full health, for about one point of damage to the player. Then the
five-minute wait began, and if you stayed nearby, it never ended.

Thirty-two checks had missed it for a simple reason. The tests kept the ship at a distance and
knocked out the swarm and the hive by command, to see what came next. They followed the fight the
way it was designed. None of them ever flew into it.

## 5. The fix

- The hive is solid now. Bumping it dents your ship and stops you at its wall. You have to beat it.
- When the five minutes end, it comes back even if you're sitting there. You get a warning and a
  five-second countdown, and it can't hurt you as it appears.

Ten new checks cover both. They bump the hive more than sixty times and wait for it at four
distances, including right on top of its spot. The old game fails them on both problems. The fix
went live at 22:37 the same night, and all ten passed again on the public copy.

I can't say which of the two bugs he hit first. Each one makes the next look worse, and from where
he sat they were the same thing: the hive was broken.

## What I took from it

**A passing test answers its own question.** These asked, "Does the hive work when you play it as
planned?" He was asking, "Why is it gone?"

**A test can protect a mistake.** "Never comes back on top of you" sounded like a safety feature.
Nobody had asked what it felt like to the person waiting.

**Test it the way a kid plays.** Bump it, sit on it, wait for it, leave and come back. Those are the
first things a child tries and the last things a plan mentions.

**Believe the report first.** He couldn't tell me what was wrong in the code, and he didn't need to.
He knew what the game was supposed to do, and it wasn't doing it.

It's the same in class. When a student says, "This doesn't make sense," I can point to the
instructions and show that they're correct. Or I can ask what they tried. The second one is how you
find the part that was never written down.

---

*Times are from git and the ship kit's records (Eastern time). Counts are from the test logs. The
fifteen minutes and the 17 seconds are game time, measured in a simulated browser playing the live
copy. The boys haven't yet told me how the fixed hive feels to fight.*
