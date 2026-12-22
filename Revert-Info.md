# True Fortress 2012 — Revert Log

True Fortress 2012 recreates Team Fortress 2 as it was just before the Mann vs. Machine update (**cutoff: August 15, 2012**).
This is the list of everything the mod changes back to how it was at that time.

> [!NOTE]
> Dates in **[brackets]** are when Valve made the change that the mod undoes.
> Items marked *(approximate)* could not be confirmed exactly from 2012 sources; their values are the closest documented estimate.

## Contents

- [General gameplay](#general-gameplay)
- [2012 glitches (intentionally restored)](#2012-glitches-intentionally-restored)
- Classes: [Scout](#scout) · [Soldier](#soldier) · [Pyro](#pyro) · [Demoman](#demoman) · [Heavy](#heavy) · [Engineer](#engineer) · [Medic](#medic) · [Sniper](#sniper) · [Spy](#spy)
- [Items and cosmetics](#items-and-cosmetics)
- [Visuals and models](#visuals-and-models)
- [Maps](#maps)

---

## General gameplay

- Weapon switch time is **0.67 s** again (was 0.5 s).
- Random damage spread is on again (`tf_damage_disablespread 0`).
- Dead players drop the old ammo packs shaped like their weapon; dropped weapons can't be picked up.
- Weapon inspecting is disabled [added Oct 2015].
- Health kits aren't used up at full health just to put out fire or stop bleeding [Oct 9 2012].
- Spy runs at **300** speed again; no damage reduction while cloaked.
- Spies can't re-disguise instantly (no 0.5 s quick disguise); the reload key in the disguise menu no longer switches teams.
- Medics don't regenerate faster after healing hurt teammates [Tough Break, Dec 2015].
- No voice lines when your team loses a control point.
- Taunt sliding works again (`tf_allow_sliding_taunt 1` by default).
- Falling damage plays no scream.
- Huntsman, Gunslinger and Ubersaw taunt kills make no stun sound.
- The "whoosh" sound while blast jumping stays (it was added June 27 2012, before the cutoff).
- Rocket Jumper and Sticky Jumper self-blasts still play the hurt sound and show the red damage indicator, even though they deal no damage.
- Taunt items (High Five!, Director's Vision, Schadenfreude, Meet the Medic) go in the action slot and are used with the action key [Love & War, June 2014].
- The taunt camera zooms back into first person at the old, slower speed.
- Damage pushes players during the pre-round freeze again (rockets, stickies, airblast); walking stays blocked [Meet Your Match, July 2016].
- **Item set bonuses are back** [removed July 10 2013]:
  - Special Delivery: +25 max health
  - Tank Buster: -20% damage from sentries
  - Gas Jockey's Gear: +10% move speed, +10% bullet damage vulnerability
  - Croc-o-Style Kit: immune to headshot deaths
  - Saharan Spy: quieter decloak, 50% shorter cloak blink
  - Medieval Medic: +1 health regen per second
  - Hibernating Bear: -5% critical damage taken
  - Expert's Ordnance: -10% fire damage taken
- Classic rendering: no radial fog, no bicubic lightmaps.
- Servers use the classic Speex voice codec by default.

## 2012 glitches (intentionally restored)

- **Gunslinger crit storing (Gunslinger only)**
  - Punching **teammates** counts toward the three-hit combo, so two teammate punches make your third punch a guaranteed crit [fixed Mar 12 2015].
  - If you put the Gunslinger away (PDA or picking up a building) while the third punch is swinging, the crit is saved for your next Gunslinger punch [fixed Oct 20 2017]. The saved crit is lost when you die.
- **Rocket Jumper + Kamikaze**
  - A Soldier with the Rocket Jumper equipped survives his own Equalizer / Escape Plan Kamikaze taunt [added Sep 15 2011, fixed Dec 20 2013]. The explosion still kills enemies normally.
- **Stacked buildings (stuck teleporters, "stuck fly")**
  - Buildings can be placed right above or below another building on stairs and slopes, like in 2012 (a later update added a check that blocked this). A teleporter entrance built over its exit can trap teleporting teammates inside the entrance, and getting stuck between a stacked entrance and exit while the building is picked up and you take knockback can launch you (the Engineer "stuck fly"). Buildings still can't overlap each other.

---

## Scout

- **Force-A-Nature** — shows the -60% clip size text from before Sept 4 2012 (still a 2-shot clip).
- **Shortstop** — no increased knockback taken, no airblast vulnerability, no alt-fire shove [Gun Mettle, July 2015].
- **Soda Popper**
  - Hype builds up while you run instead of from damage dealt.
  - At full Hype you automatically get mini-crits on all weapons for 8 s.
  - No extra mid-air jumps; no alt-fire activation [Smissmas 2013].
- **Baby Face's Blaster** [Two Cities, Nov 2013]
  - 6-shot clip, -30% damage, -35% move speed.
  - Boost builds from damage dealt and raises move speed; any jump resets Boost.
  - Boost isn't lost when you take damage.
- **Bonk! Atomic Punch** — no slowdown after the effect ends.
- **Crit-a-Cola** — +25% move speed and you take mini-crits while active; attacking doesn't mark you for death [Jungle Inferno, Oct 2017].
- **Mad Milk** — extinguishing teammates doesn't reduce its recharge [Tough Break].
- Jarate, Mad Milk and the Flying Guillotine hit enemies right away (no grace period passing through teammates).
- **Winger** — no jump height bonus [July 2013].
- **Pretty Boy's Pocket Pistol** [Gun Mettle]
  - +15 max health and no falling damage while equipped.
  - 25% slower firing, +50% fire damage vulnerability.
- **Flying Guillotine** — always crits stunned targets, mini-crits after 1 s of flight, crits don't reduce its recharge [Jungle Inferno].
- **Sandman** [Jungle Inferno]
  - Ball stuns on any hit; a moonshot (maximum distance) is a full stun.
  - Ball recharges in 15 s.
- **Fan O'War** — -90% damage; mini-crits don't turn into crits [Gun Mettle].
- **Wrap Assassin** [Tough Break]
  - -70% damage, 15 s recharge.
  - The ornament only shatters on a direct enemy hit (no splash); otherwise it bounces like a baseball.
- **Atomizer** [Jungle Inferno]
  - Triple jump whenever it's equipped (the third jump deals 10 damage to you).
  - 30% slower swing, -20% damage vs players, no slower switch-to.
  - Doesn't mini-crit airborne targets.
- **Sun-on-a-Stick** — no fire resistance while active [Meet Your Match, July 2016].

## Soldier

- **Cow Mangler 5000**
  - 5 shots per clip, -10% damage, 5% slower reload.
  - Can't deal critical hits at all: Kritzkrieg, other crit boosts and end-of-round crits give it no crits, and they don't turn into mini-crits either (no "crits become mini-crits").
- **Righteous Bison** [Meet Your Match]
  - 16 damage per hit.
  - Old damage over distance: 125% at point blank, 100% at 256 units, 75% from 400 units on (critical hits too). Servers can turn this off with `tf_energy_ring_old_damage_mechanics 0`.
  - Sonic damage, so bullet resistance (for example the Vaccinator's) doesn't reduce it.
  - Shots light a friendly Sniper's Huntsman arrow.
- **Liberty Launcher** — full damage, -25% clip size (3 rockets), +40% projectile speed; no reduced blast-jump damage.
- **Black Box** — +15 health for each enemy hit by a rocket (no overheal) [Gun Mettle].
- **Beggar's Bazooka**
  - Normal explosion radius [Tough Break].
  - A misfire puts the rocket back in the clip [July 2013].
  - With no reserve ammo, rockets wait until you let go instead of misfiring.
  - Can't take ammo from dispensers.
- **Concheror** — no passive health regen; the buff doesn't give a speed boost [July 2013].
- **Battalion's Backup**
  - No max health bonus.
  - Rage builds from damage you take (350 damage to fill).
  - The buff gives a flat 35% damage resistance, including against sentries.
- **Buff Banner** — description without the rage line (as before July 2013).
- **Reserve Shooter**
  - 3-shell clip, +15% faster switch speed for all weapons.
  - Mini-crits any airborne target for 3 s after switching to it.
- **Mantreads** — no airblast resistance, no extra air control while blast jumping, no "stomp" text above the victim.
- **Market Gardener** — normal swing speed [Tough Break].
- **Equalizer / Escape Plan** — blocks all healing while active (no Medic calls); the Escape Plan doesn't mark you for death [July 2013 / Gun Mettle].
- **Disciplinary Action** — hitting a teammate gives them 3 s of speed.

## Pyro

- **Flamethrowers (all)**
  - The old flame system: flames spawned per shot, pre-Tough Break damage falloff and particles.
  - The old airblast: plain push and the old larger hit box.
  - Afterburn deals 3 per tick for a flat 10 s; it doesn't stack and doesn't reduce healing.
  - No "+20 health on extinguish" [Tough Break].
- **Backburner** — crits from behind, +150% airblast cost.
- **Degreaser** [Tough Break]
  - Faster weapon switch for all weapons.
  - -10% damage, -25% afterburn damage.
  - Normal airblast cost.
- **Phlogistinator**
  - -10% damage; 225 damage fills Mmmph.
  - The Mmmph taunt instantly refills your health to full (no overheal) and gives 75% damage resistance for 3 s (no invulnerability).
- **Manmelter**
  - 20% slower firing (hidden).
  - Description says the projectile can't be deflected.
- **Scorch Shot** [Gun Mettle]
  - -50% damage, no guaranteed mini-crits vs burning targets.
  - Knocks back every target it hits, harder at long range *(approximate knockback curve)*.
- **Detonator** [Gun Mettle]
  - No damage penalty, +25% self damage.
  - Explosion radius 92 units.
  - Detonations don't mini-crit burning targets.
- **Axtinguisher / Postal Pummeler / Festive Axtinguisher** — always crits burning players, -50% damage vs non-burning players, no random crits [Jungle Inferno].
- **Third Degree** — kills make normal ragdolls (no ash) [Sept 4 2012].
- **Powerjack** — +75 health on kill (it can overheal you, up to your normal overheal limit), +20% damage taken from melee while active [Gun Mettle].
- **Sharpened Volcano Fragment** — description fixed ("increasing their portability").

## Demoman

- **Grenade Launcher / Stickybomb Launcher** [Smissmas 2014]
  - Explosion radius 159 units.
  - Old damage spread.
  - Blast jumps use the full radius.
  - Direct-hit grenades don't get automatic full damage; damage depends on how close the blast is to the target's feet or center, as before Dec 22 2014.
- **Loch-n-Load**
  - +20% damage, -60% clip size, +25% self damage.
  - Normal explosion radius; grenades tumble.
- **Ali Baba's Wee Booties / Bootlegger** — +100% turning control while charging; no charge refill on kill and no extra speed with a shield.
- **Chargin' Targe**
  - +40% explosive damage resistance.
  - The charge becomes a full crit in the last third of the meter *(approximate)*.
  - Impact damage only near the end of a charge: 50 + 10 per head (max 5 heads).
  - Charging doesn't remove debuffs [Tough Break].
- **Splendid Screen** — impact damage at any point of the charge, +15% explosive resistance, normal recharge rate.
- **Stickybomb Launchers** — stickybombs can be detonated while taunting [Sept 2014].
- **Sticky Jumper** — up to 8 stickybombs out.
- **Scottish Resistance** — 2012 range for detonating bombs under your feet.
- **Swords** — no slower switch speed. Eyelander heads give +8% speed and +15 health each (max 4).
- **Half-Zatoichi**
  - On kill: heals you up to 100% of your max health (no overheal).
  - Can't be put away until it gets a kill, with no damage taken when you do.
  - Normal melee range (not a sword).
  - Random critical hits.
  - Alt-fire doesn't taunt.
- **Scotsman's Skullcutter** — -15% move speed whenever equipped (not only while active).
- **Persian Persuader** — ammo pickups give health instead; normal ammo capacity; faster charge recharge.
- **Claidheamh Mòr** — -15 max health; no charge refill on kill, no extra damage taken while active.
- **Ullapool Caber**
  - Explosion deals 100 base damage with full close-range ramp-up.
  - The explosion is explosive damage, not melee damage, and ignores damage and radius attributes, as in the August 2012 game files.
  - 35 melee damage; normal swing speed and switch speed [Tough Break].

## Heavy

- **Minigun** — full damage and accuracy from the first second of firing [Love & War, June 2014]; the firing sound keeps its normal pitch.
- **Natascha** — slows targets by 60% up close, easing to 40% at 1500 units (no falloff to zero); no damage resistance while spun up.
- **Brass Beast** — +20% damage, 50% slower spin-up, -60% move speed while deployed; no damage resistance while spun up.
- **Tomislav** — +10% faster spin-up; no accuracy bonus.
- **Huo-Long Heater** [Meet Your Match]
  - No damage penalty, no bonus vs burning targets.
  - The ring of fire deals 15 damage and uses 6 ammo per second.
- **Family Business** — +40% clip size; no firing speed bonus.
- **Dalokohs Bar / Fishcake** — heals 15 per bite with no overheal; can't be thrown; no cooldown.
- **Buffalo Steak Sandvich** — you take mini-crits while the effect is active, which lasts 15 s; 2012 speed boost.
- **Eviction Notice** — +50% firing speed, -60% damage; no speed boost on hit, no max-health drain.
- **Gloves of Running Urgently** — +30% move speed while active, marked for death while active and 3 s after switching away, -25% damage.
- **Warrior's Spirit** — +30% damage, -20 max health; no extra damage taken, no health on kill.
- **Fists of Steel** — -40% ranged damage taken and +100% melee damage taken while active, 20% slower switch-to; no healing penalties.

## Engineer

- **Wrench and buildings** [Gun Mettle]
  - Wrench hits speed up construction as in 2012.
  - Redeployed buildings build twice as fast (all buildings), as in 2012.
  - Repairs use 2012 rates.
  - Carrying a building slows you by 25%.
  - Switching to a different melee weapon destroys your buildings.
  - Teleporters cost 125 metal.
  - No double upgrades during setup.
- **Gunslinger** — mini-sentries build in 2.625 s at full health; they can't be repaired or sped up by wrench hits, and their gibs give metal.
- **Wrangler** — the shield doesn't slow repairs or ammo; wrangled sentries fire perfectly accurately [July 2013]; sentries come back on 1 s after you stop wrangling.
- **Sentry Gun**
  - Minigun damage resistance is 20% at level 2 and 33% at level 3 [Gun Mettle].
  - A sapped sentry deals 34% damage to the sapping Spy.
- **Widowmaker** — no bonus damage vs your sentry's target [Meet Your Match]; hitting disguised Spies still gives metal.
- **Pomson 6000**
  - The beam passes through enemies and deals 16 damage per tick.
  - Drains Über and cloak at any distance.
  - Old damage over distance: 125% at point blank, 100% at 256 units, 75% from 400 units on (critical hits too). Servers can turn this off with `tf_energy_ring_old_damage_mechanics 0`.
  - Sonic damage, so bullet resistance (for example the Vaccinator's) doesn't reduce it.
  - Shots light a friendly Sniper's Huntsman arrow.
- **Short Circuit**
  - Fires a short-range electrical field: 5 damage per hit, 35 metal per shot.
  - The field destroys enemy projectiles in front of you *(approximate reach)*.
  - No alt-fire orb.
  - No continuous spark stream while holding fire.
  - A lightning arc shoots from the arm to every projectile or enemy the field hits.
- **Jag** — +30% construction speed, -25% damage; normal swing speed, repair rate and damage vs buildings.
- **Teleporters** — players don't get a glow outline after teleporting [July 2023]; no teleporter bread.
- **Eureka Effect** — Alt-Fire teleports you to spawn and resupplies you; can't pick up buildings; normal construction speed, metal pickups and teleporter cost.

## Medic

- **Medi Gun** — no 3x Übercharge rate during setup [Tough Break].
- Only the Quick-Fix lets you match a faster heal target's speed.
- **Crusader's Crossbow**
  - Fires an arrow with a healing trail.
  - Crossbow heals don't build Übercharge.
  - Doesn't reload while holstered.
  - About 1.4 s per shot.
- **Overdose** — -10% damage; up to +10% move speed at full Übercharge [Meet Your Match]. The description says +10% again.
- **Quick-Fix**
  - +25% Übercharge rate, can't overheal; can capture points while Über'd.
  - Mirrors only Soldier and Demoman blast jumps; no Detonator / Scorch Shot jumps [July 24 2013].
  - Healing a charging Demoman raises your max speed, but you aren't pulled along at full charge speed [Feb 7 2014].
- **Vita-Saw** — keeps up to 20% Übercharge when you die (no organs, no Organs meter), -10 max health.
- **Amputator** — Bonesaw damage, no health regen; the healing taunt doesn't build Übercharge; alt-fire doesn't start the taunt (taunt key only) [Tough Break, Dec 17 2015].
- **Solemn Vow** — normal firing speed.

## Sniper

- You can jump right after a scoped shot again [Aug 27 2014].
- **Huntsman** — releasing a shot in mid-air fires when you land; old draw speed.
- **Sydney Sleeper** — scoped shots after 1 s zoomed apply Jarate for a flat 8 s; no headshot mini-crits; doesn't extinguish teammates.
- **Bazaar Bargain**
  - Scoped headshots give a head (max 7); scoped body shots or misses lose one.
  - Charge rate changes with heads, including the doubled -20% penalty bug from before July 2013.
- **Hitman's Heatmaker** — Focus turns on automatically when the meter is full, and speeds up the rifle's charge by 25%.
- **Cleaner's Carbine** — 3 s of crits on kill, -20% clip size, 35% slower firing.
- **Razorback** — blocks one backstab, then it's gone until you respawn or resupply; no overheal penalty.
- **Darwin's Danger Shield** — +25 max health.
- **Cozy Camper** — +1 health per second, no flinching while aiming, -20% knockback, -80% move speed while aiming.
- **Jarate** — extinguishing teammates doesn't reduce its recharge [Tough Break].
- **Bushwacka** — crits whenever it would mini-crit; +20% fire damage taken whenever equipped; normal random crits.

## Spy

- **Dead Ringer**
  - Feign death lasts 6.5 s with 90% damage reduction.
  - No speed boost or afterburn immunity while feigning.
  - +80% cloak regen, +60% cloak drain; ammo refills cloak (35% max per pickup).
  - No feign screen overlay.
- **Cloak and Dagger** — +100% cloak regen; ammo gives no cloak.
- **Ambassador** — headshots crit at any range with no crit damage falloff.
- **L'Etranger** — +15 cloak on hit, -20% damage; normal cloak duration.
- **Your Eternal Reward / Wanga Prick** — backstab kills disguise you as the victim, silent kills; you can't disguise normally.
- **Conniver's Kunai** — -65 max health; backstabs absorb the victim's health up to 180.
- **Enforcer** — +20% damage while **undisguised**; doesn't pierce resistances.
- **Big Earner** — +30% cloak on kill, -25 max health; no speed boost on kill.
- **Diamondback** — sapper kills give crits (not backstab kills) [Dec 2013].
- **Spy-cicle** — becomes fireproof for 2 s when hit by fire (no Über screen overlay); no afterburn immunity; silent killer.
- **Sapper / Red-Tape Recorder** — breaks into 3 gibs when destroyed. Removed from a Dispenser, each gib gives 3 metal; otherwise they can't be picked up [Mar 12 2013].
- Debuffs no longer wear off faster while cloaked [Gun Mettle].

## Items and cosmetics

- Only items released before August 15 2012 are available; newer items are hidden from your inventory.
- Only the Unusual effects, qualities and Strange parts that existed in 2012.
- Strange weapons are limited to those obtainable by August 2012: the Strange weapons from crates #19–#46, the 2011 Festives and the Spirit of Giving. Botkillers are hidden.
- **HazMat Headcase** — Pyro only. **Salty Dog** — Soldier only, one style. **The Hat With No Name** — Soldier only.
- **The All-Father** — Soldier and Heavy only, Classic style only (no Thunderstruck style).
- No Killstreaks, Australium, War Paints, Festivizers, spells, Collector's or Decorated items.
- The in-game store and crafting are display-only.
- **Sticky Jumper / Rocket Jumper** — the description says "Wearer cannot carry the intelligence briefcase" (no "or PASS Time JACK"; PASS Time came out in 2017).

## Visuals and models

- 2012 first-person weapon models and class arms for stock, Upgradeable, Festive and Botkiller weapons, Natascha, the Red-Tape Recorder, Flying Guillotine, Ambassador and Enforcer.
- The Lugermorph, Iron Curtain (including the reissues), Pretty Boy's Pocket Pistol and the Winger use their 2012 models.
- The Ambassador, Big Kill, L'Etranger, Enforcer and Diamondback use the old (pre-Love & War) Spy revolver reload animation.
- 2012 third-person models for the stock Shotgun, Pistol and PDAs.
- 2012 main menu characters, loading tips and HUD.
- The death cam shows the killer's health as the health cross only, without the number.
