Welcome ! this page intends to give a plain text description of what is different in the Sovra mod compared to the original.
the changes from RA mod in OpenRA release-20231010 to SovRA mod release-27092024 are:

General Changes  
added a third Soviet faction: Belarus  
Belarus has got the M.A.D. Tank as its special unit, and an Air Drop power.  

Tooltips tried to get some sanity applied to them, will list build limit at begin instead of  
somewhere in the middle. The Strong/Weak vs. bit, and the Special ability: text got an  
empty line added before it, so that it can better stand out.  

Colorpicker adjusted to be more lax, and given MP housecolors from original TD and RA.  

Reduced unit veterancy ranks to 3 from 4. Self-healing gets obtained at Rank 3 instead.  
With veterancy ranks Aircraft reload their ammo faster instead of increasing rate of fire.  

Changed default starting money to 10k  
BuildTimeSpeedReduction set to 100, 90, 80, 70, 60, 50 for every production type.  

added ERCC Refinery as a tickbox option, that is by default ticked on.  
a version of the thing implemented with changes:  
-did not turn around the Harvester while unloading for no reason.  
-does not have weird transparency mechanics attached.  
-wtf is that hitshape ?! reverted to use regular Refinery hitshape instead.  
-fixed the footprint to actually correspond to the graphic, one impassable was placed into the bottom row instead of the second row begin and so on.  

add the Country bonuses from original RA as Country Tech, with the important change to affect only Units instead of the whole arsenal.  
The Country Tech first requires a Tech Center to be built in order to get activated.  
Those are the available ingame bonuses for each MP selectable country:  
-England: +10% increased durability.  
-France: +10% faster rate of fire.  
-Germany: +10% increased firepower.  
-Russia: +10% cheaper production costs.  
-Ukraine: +10% faster movement speed.  
-Belarus: +10% faster production speed.  

updated the GPS dot, Ships and Subs are distinguishable,  
Badgers use their own icon, Mammoths, Giant Ants got their own.  
the old naval icon is used to denote naval production structures.  
  
Transport type units got their own armor type Medium, which is durability-wise somewhere  
between Light and Heavy.  
Units with Medium armor will suffer less damage than Light, but more than Heavy.  

The Crate got enabled its missing nuclear explosion.  

Building changes  

General  
Tech Tree is initially more open, can make Power Plant, Barracks or Refinery right away.  
QOL change: all structure animations pause while during placement.  
QOL change: normalized the speed of structure animations like flags waving, fans rotating.  
The cloaked units detection of defenses get universally paused on lowpower.  
Tech Structures leave behind a husk that can be restored.  

Missiles of land units will get blocked by Concrete Walls.  
Those are:  
Anti-Ground Missiles of Destroyer, and the Phase Vehicle,  
Rocket pods of Mammoth,  
the AT rocket of Rocket Soldier,  
Chrono Tank rockets.  

Slow down the buildup animation across all structures.  
Structures will not change power consumption while during build-up.  
Stealth detection not available during build-up.  
Production waits for build-up to finish before commencing.  

added a husk frame for all base buildings to be used for WithDeathAnimation  
exceptions: Anti-Air Gun, Silo and Kennel, GAP Generator, Iron Curtain, Chronosphere, Missile Silo  
(havent found any for those, sorry)  

Construction Yard  
Now generates 50 Power, allowing more initial freedom.  
Can be built also at the Structure queue, with the same requirements as a MCV.  
Production cost set to 2500$ however builds as if priced 2000$  

Barracks  
Can be made right away, not requiring a Power Plant.  
Gained a healing aura, enabling infantry in surrounding cells to self-heal.  

Kennel  
Disabled as Attack Dogs are now getting built at Barracks.  

Ore Refinery  
Can be made right away, not requiring a Power Plant.  
Build price increased to 1500$  
Selling an Ore Refinery gives a full 500$ refund.  
This is to ensure together with the Harvester price changes,  
will be getting the correct amount.  

War Factory  
Prerequisite changed to a Power Plant and a Barracks, from only a Ore Refinery.  
Added a second exit cell for production.  

Service Depot  
Building footprint shape changed to be a square instead of a plus.  
Power consumption reduced to -20 from -30 power.  

Naval Yard and Submarine Pen  
Prerequisite changed to a Power Plant and a Barracks.  
This means it becomes available at the same time as a War Factory.  
The hitpoints of Submarine Pen reduced to 80k from 100k.  

Helipad  
Prerequisite changed to War Factory from Radar Dome.  
This change would mean that Transport helicopter aka Chinooks can be obtained faster.  
Removed the bib below the structure, size changed to 2x2 as a result.  

Airfield  
Prerequisite changed to Power Plant and Barracks, it will become available at the same time  
as a War Factory.  
While the Airfield can now be built earlier to begin charging Paratroopers right away,
it wont able to produce anything other than a Transport helicopter until later structures are  
getting built, such as a Radar Dome or Soviet Tech Center.  
The Airfield can build both Helicopters and Planes.  
visual: added a bib below the structure.  
Production cost increased to 600$ from 500$  

Radar Dome  
Prerequisite changed Power Plant and Ore Refinery, from only a Ore Refinery.  
Production cost decreased to 1200$ from 1500$  
Can detect mines when not on low power.  

Allied Tech Center  
visual: the doors on the ground infront of it dont get erroneusly teamcolored during Sattelite launch.  

Soviet Tech Center  
Can be built with either War Factory or Airfield and after a Radar Dome is built.  
Production cost increased to 2000$ from 1500$  
Power consumption increased to -120 from 100  

Chronosphere  
Power consumption reduced to -150 from -200  

Iron Curtain  
Power consumption reduced to -150 from -200  
Structure footprint changed to a 2x2 structure  

GAP generator  
Production cost swapped with Mobile GAP generator, becoming 1000$  
GAP generation gained +1 tile radius.  

Sand Bag and Wire Fence  
Requires a Barracks to be built in order to become available.  
Production cost increased to 50$  

Concrete Walls  
Requires a Tech Center instead of a Radar Dome.  

Pillbox  
Production cost decreased to 500$ from 600$  
Detects cloaked units only when manned.  

Camo Pillbox  
Prerequisite changed to Radar Dome from only a Barracks.  
Production cost decreased to 700$ from 750$  
Detects cloaked units only when manned.  
Cannot cloak while affected by Invulnerability.  

Gun Turret  
Prerequisite changed to War Factory from only a Barracks.  
Gun Turret can shoot detected submarines with Depthcharges.  

Flame Tower  
Prerequisite changed to War Factory from only a Barracks.  
Cannot harm Flamethrowers(but can get harmed in turn!)  
Became capable of firing over Walls.  
Weapon obtained +1 range.  
Power consumption increased to -30 from -20  

Tesla Coil  
Prerequisite changed to Soviet Tech Center, from only a War Factory.  
This means it has moved up a Tech tier.  
Power consumption decreased to -80 from -100  

SAM Site  
reduced the maximum range limit of Anti-Air missile to 9c512 from 11c0.  

Fake Structures  
Build cost changed to be 1/4 of their normal version.  
They now follow the tech tree, with notable exceptions at the very begin.  
added fake versions of Ore Refinery, Helipad, Airfield, Soviet Tech Center, Iron Curtain, Soviet Barracks.  
Among the new fake structures added, Ore Refinery and Helipad fakes are buildable.  

Wall Gates  
implemented, and are functional but disabled from getting built.  
they can be rotated using the Toggle Variant key(default: V) during placement.  

Hospital  
visual: updated for better teamcolor.  

Infantry changes  
General  
The Technician and Scientist that appears when a structure gets sold can  
be ordered to enter a Construction Yards for a 10$ refund.  

Shrink down the Infantry to Tiberium Dawn size.  
added missing animation definitions where found within Infantry sequences  

Commando type units cannot be crushed, or one-shotted using an Attack Dog.  
Infantry detection radius increased to 1c512 from 1c0  

Grenadier  
Prerequisite changed to a Service Depot.  
Price reduced to 150$ from 160$  
Will never explode when dying to Bullets, or Tesla weapons.  

Rocket Soldier  
Prerequisite changed to a War Factory.  
Linked the Anti-Air and Anti-Ground attacks to prevent ignore attack cooldown when switching air and ground targets.  
reduced the maximum range limit of Anti-Air missile to 9c512 from 11c0.  

Flamethrower  
Prerequisite changed to a Soviet Tech Center.  
Tech level increased to High from Medium.  
Flamethrowers are immune to each other(and Flame Towers)  
Reduced the range of Flamethrower weapon by 1c0.  
visual: given it a gas mask.  
Hitpoints increased to 4500 from 4000.  
Explosion is a functional one, dealing damage when not reloading.  
Does not explode on getting shot with Bullets, or Tesla weapons.  

Engineer  
Prerequisite changed to a Ore Refinery from nothing at all.  
Production cost increased to 500$ from 400$  
Can restore destroyed Tech Structures.  

Tanya  
Production cost reduced to 1200$ from 1500$  

Medic  
Prerequisite changed to a Radar Dome from nothing at all.  
Tech level increased to Medium from Low.  
Production cost increased to 300$ from 200$  
Enabled to self-heal, via setting hospital heal to be on at all times.  

Mechanic  
Production cost reduced to 450$ from 500$  
When is being carried in a transport will repair that from within.  

Attack Dog  
Prerequisite changed to a Radar Dome.  

Spy  
The seperate unit definition of Spy.British got removed. The faction discount gets handled on the Spy unit definition itself through various  Multiplier traits instead.  
Production cost increased to 600$ from 500$  
Veterancy from infiltration made timed, lasts for 3 minutes.  
Can infiltrate tech centers to unlock Tank Destroyer for production.  
Has become amphibian, capable of entering Water.  
Can infiltrate Naval production structure to enable veterancy for ships.  

Thief  
Prerequisite changed to a Service Depot.  
Production cost reduced to 450$ from 500$  
Hitpoints increase to 7500 from 5000.  
Has become amphibian, can move into Water.  
Can hijack ships, submarines too but only when they are surfaced.  

Shock Trooper  
Prerequisite changed to only Soviet Tech Center, no longer requires also a Tesla Coil.  
Price increased to 450$ from 350$  
Hitpoints increase to 6000 from 5000.  
Deals damage to when being run over by a Vehicle.  

Volkov (NEW)  
added as Soviet commando unit.  

Sniper (NEW)  
added as England faction specific unit.  
This lethal infantry unit with a hefty price tag of 950$ attached  
is capable of one-shotting any other infantry over long range.  

Technician  
Can shoot out of Pillboxes.  

Vehicle changes  
General  
QOL change: Artillery type units display a Range circle when selected.  

Tanks get slowed on crushing Infantry, or Walls. The speed reduction of 30% lasts only 50 frames.  
This change intends to make it harder to plow rows of infantry using columns of Light Tanks or APCs.  

certain Large units got their hitshape increased in diameter to better match their visuals, and to become more easily targettable.  
This change supposedly also impact their capability of getting affected by splash damage.  

D2K style inaccuracy for Cannons  
All Tank Cannons get more inaccurate over the Distance, this also applies to the Gun Turret and Gunboat.  

A seperate Light husk with reduced hitpoints defined to be used by Light Tank and Mobile GAP Generator husks.  

visual only: Vehicle husks explode on expiration, instead of poof disappearing.  

Vehicles that can spawn a husk when they got destroyed on a Ore Refinery or Service Depot will not spawn a husk.  
This is to ensure those two structures cannot be blocked using vehicle husks.  

MCV  
Production cost increased to 2500$ from 2000$  
Production time set to 2000$  
Hitpoints increased to 75k from 60k.  

Harvester  
Production cost reduced to 1000$ from 1100$  

Armed Ore Truck (NEW)  
Soviet side builds armed harvesters that got machineguns for defense.  
Their machineguns got a shorter burst compared to that of Jeeps and APCs.  

Ranger Jeep  
The jeep can detect Cloaked units close-by when carrying Infantry.  
The radius of detection is the same as Infantry on foot.  

Mobile Flak  
Linked the Anti-Air and Anti-Ground attacks to prevent ignore attack cooldown when switching air and ground targets.  
Move speed increased to 128 from 113.  

Armored Personnel Carrier  
As a Prerequisite is needed a Barracks to become available.  
Production cost reduced to 800$ from 850$  
Armor type set to Medium.  

Light Tank  
visual: barrel is shorter.  
visual: icon edited to not feature the missile pod on the side, appears more flat at icon.  
restored the Light Tank husk.  
Hitpoints to 25k from 26k.  

Medium Tank  
visual: barrel is longer.  
Hitpoints to 45k from 46k.  

Heavy Tank  
visual: adjusted turret to not clip into the hull.  

Mammoth Tank  
Prerequisite changed to only Soviet Tech Center, no longer also requires a Service Depot.  
Production cost reduced to 1800$ from 2000$  
Cannons gain extra range, up to 5c512 from 4c768  
Turret turn rate increased to 10 from 8.  

V2 Rocket Launcher  
added a secondary targeting helper weapon that helps it stay at range while reloading instead of driving up to target.  
added a visual in the form of a depleting bar to indicate reload time.  

Supply Truck  
Prerequisite changed to require a Ore Refinery to be built before becoming available.  
Can only deliver to Construction Yards.  
This change is to make it harder to transfer funds in teamgames to feed one player to aid  
that one in monobuilding stuff like defenses. Besides i do think there should be a risk factor  
involved with using this option in the form of caravans getting snipeable as they travel to  
another players Construction Yard.  
The Supply Truck does not get affected by Country Tech bonuses.  

Minelayer  
Has become Amphibian, capable of entering Water tiles.  
Mines can be laid on Water tiles too.  
Rearming time on the Service Depot decreased to 1.5sec from 2sec to reload one Mine.  
visual: Mines changed to have the same apperance for both factions.  
visual: the red pixel of Mine flashes like the soviet tank antennae.  

Mobile GAP Generator  
This unit has been made available for every Allies faction.  
Production cost swapped with GAP generator, becoming 800$  
Consumes -10 Power  
Can be toggled off via the Powerdown command.  

Mobile Radar Jammer  
This unit has been made specific to England faction.  
Prerequiste has been changed to only a Radar Dome from Allied Tech Center,  
effectively getting lowered a Tech tier to Medium from High.  
visual: the spinner does not fully rotate, instead fully sways from one side to the other.  
When a hostile MRJ comes within the missile jamming distance,  
it gets disabled for both until one of them moves away.  
Became amphibian, capable of entering water to provide jamming for ships.  

Phase Transport  
Reduced amount of passengers to 3 from 5.  
Weaponry changed to be the same as Destroyer missiles.  
As a result of this change can now also attack Aircraft.  
visual: given a slightly different chassis for easier identification.  
Cannot cloak while affected by Invulnerability.  
Armor type set to Medium.  

Tesla Tank  
Prerequisite changed to not require a Tesla Coil in addition to a Soviet Tech Center.  
Attack changed to use AttackTesla, this came attached with bugs however as the change  
has broken their target acquisition outside of range.  
Became amphibian, capable of entering water and combatting ships.  
visual: orb changed to Beta appearance.  

M.A.D. Tank  
Prerequisite changed to only Soviet Tech Center, no longer also requires a Service Depot  
While thumping the ground:  
affects Infantry, causing them to go prone.  
affects Vehicles, reducing their speed.  
If the unit had Invulnerability on at moment of deployment, then will lose it.  

Demolition Truck  
Hitpoints increased to 3500 from 2800  

Tank Destroyer (NEW)  
Available for every Allied faction after a Spy has infilrated a rival tech center.  
A mobile anti-tank platform that has got a long ranged gun that is good against heavy armor.  
Its armament got a rather long reload time however. Durability wise its about Medium Tank, and  
moves rather fast like the Artillery.  
Priced at 1350$  

Naval changes  
General  
Made certain terrain tiles not block ships.  
Template id 247 until 252 on Temperate and Snow,  
Template id 600 until 605 on Desert.  
those tiles have been made passable by both Naval and Ground units.  
Submarines cannot submerge while on those tiles.  
If there was a Mine on those tiles, the crossing Naval units will trigger it normally.  

Set capsule type hitshapes for Ships and Submarines.  
This means they have two points for targeting purposes, one lead and one rear.  

Submarines cannot submerge when targeted by Invulnerability until it expires.  

All Ships changed to use their own Armor type, Steel. (with the exception of LST)  

Naval Transport  
Cargo capacity upgraded to 8 from 5  
Vehicles take 2 space in transports up from only 1  
APC, Phase Transport, Mammoth Tank, and M.A.D. Tank take up 4 space  
Harvester, Supply Truck, Demolition Truck, Mobile GAP Generator, Mobile Radar Jammer, Minelayer, Tesla Tank take up 3 space  
MCV take up 5 space  
Production cost set to 900$ from 700$  
Armor type set to Medium.  

Gunboat  
Speed set to 128 from 142.  
Turn rate got reduced.  
Damage of 2 Inch gun increased to 3200 from 2500.  

Destroyer  
Linked the Anti-Air and Anti-Ground attacks to prevent ignore attack cooldown when switching air and ground targets.  
visual: fixed the derpy missile pod at icon.  
Depthcharge gained burst 2.  
Turn rate got reduced.  

Cruiser  
Production cost reduced to 2000$ from 2400$  
the Facing of the rear turret set to backwards.  

Submarine  
Gained a secondary weapon in the form of a Grenade launcher to be used only against ground  
The addition of this secondary armament allows Submarines to attack land units and structures.  
Prerequisite changed to Radar Dome, effectually moving up a Tech tier.  
Production cost reduced to 850$ from 950$  
Torpedoes gained a minimum range of 2 cells.  
Torpedoes cannot get jammed by a Mobile Radar Jammer.  

Sea Scorpion (NEW)  
Have got added as a low tier naval unit for Soviet now that Submarines moved up a Tech tier.  
This unit acts like a mobile flak at sea, with one key difference being that it attacks frontally instead  
of being turreted, meaning the whole body needs to turn to face target. This is to keep with the  
WW-intended asymmetry between the factions.  
While the fast moving unit is useful as anti-air or fast attack, it cannot detect submarines.  

Missile Submarine  
Production cost set to 1650$ from 2000$  
Movement speed and turn rate set to be the same as the regular Submarine.  
remove the Anti-Air weapon of Missile Submarines.  
Detection radius increase by 1 against other Submarines.  

Engineer Boat (NEW)  
Acts like an Engineer at sea. Can be sent into a friendly Naval Yard/Submarine Pen to do instant repairs.  
Can capture enemy naval production structures. This is always done externally and does not consume the Engineer Boat.  

Aircraft changes  
General  
Helicopters can resupply at Airfields too.  
All contrail effects made non-player coloring.  
Reduce the ammo pip count to better correspond to the number of  
attack runs the aircraft will make prior to having to return for resupply.  

Chinook  
visual: given it a three-bladed rotor graphic.  
made available for both sides. Soviets get it built at the Airfield.  
Hitpoints to 15k from 14k.  
Armor type set to Medium.  

Longbow  
Prerequisite changed to a Radar Dome instead of a Tech Center.  
Production cost reduced to 1400$ from 2000$  
This unit has effectively moved down a Tech tier, being the primary unit of Allies airforce.  
Added range limited capacity of Submarine detection.  
visual: given a slightly different rotor  

Blackhawk  
Prerequisite changed to an Allied Tech Center.  
Production cost increased to 1800$ from 1500$  
Does not appear on enemy Radar.  

Hind  
made available to build with a Soviet Tech center.  
Price set to 1550$  
Secondary weapon turned into Anti-Air.  
Increased hitpoints to 12000 from 10000.  

Yak Attack Plane  
Prerequisite changed to a Radar Dome.  
Combined with the Airfield changes this makes them not spammable too early.  
Production cost reduced to 1150$ from 1350$  
This means one Yak costs the same as one Heavy Tank.  
Yak plane weaponry changed to do a strafing run.  

MiG Attack Plane  
Price reduced to 1800$ from 2000$  
Maverick can shoot at detected submarines, just like Depthcharges.  

Support Power changes  
General  
All support powers pause while on lowpower.  
This change makes it possible to disrupt anything by cutting power with a Spy.  

Paratroopers  
changed the order of units during the dropping sequence to ensure Rocket Soldiers land sooner.  
Paradrop range reduced to 2c256  

Spy Plane  
visual: given a new icon.  
Requires a Radar Dome in order to become available.  
Detects cloaked units.(but not Submarines!)  

Parabombs  
Requires a Tech Center in order to become available.  

Air Drop (NEW)  
The special power of Belarus allows a Badger to air drop a pair of Heavy Tanks anywhere  
on the map. Its becoming available with a Radar Dome getting built.  
The Heavy Tanks had to get some parts of their armor stripped away to become air droppable,  
and so arrive at half-health when parachuted.  

Sonar Pulse  
Becomes available with a Radar Dome for both sides, not needing infiltration with a Spy to activate.  
Recharge time increased to 45sec from 30sec.  
changed the way how it works:  
The affected Subs get pinged, and cannot submerge for 20 seconds.  

Invulnerability  
Affects 9x9 square instead of a plus shape.  
recharge added 30 seconds.  

Advanced Chronoshift  
needs +1 minute to charge-up. 4500 frames up from 3000 frames.  

Atom Bomb  
reduce Atom Bomb recharge time to 7,5min from 9min  

AI changes  
The AI can use Sonar Pulse and Iron Curtain.  
add an new custom AI that is loosely modeled after the Hard AI in the old Unplugged mod.  
