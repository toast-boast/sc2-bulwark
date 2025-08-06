# Starcraft 2 Bulwark Disruptor
An experimental mod expanding the role of the StarCraft 2 Disruptor.

### Patch Notes (tl;dr)
* Disruptor vitals reduced from 100/100 to 80/80.
* Disruptors no longer require a Robotics Support Bay to be built.
* Purification Nova is now locked behind an upgrade in the Robotics Support Bay (100/100/71.4 seconds).
* New Disruptor ability: Bulwark Mode- Transforms the Disruptor into an immobile support unit (0.8 second siege/2.2 second unsiege). While Bulwark Mode, the Disruptor gains the Structure attribute and cannot move. Additionally, Disruptors in Bulwark Mode can cast Void Well.
  * Bulwark Mode is targeted, similar to the Liberator's anti-ground mode.
* New Disruptor Ability: Void Well- While in Bulwark Mode, the Disruptor briefly taps into the Void. All Ground Units (excluding Structures) within range 2.5 of the Bulwark Disruptor are restored up to 10 Shields and gain Hardened Shields for 1.4 seconds. Cooldown of 14.2 seconds.
* New Buff: Hardended Shields- While active, all damage to Shields (including spell damage) is reduced to a maximum of 10. Duration of 1.4 seconds. If the affected unit loses all shields before the duration of Hardened Shields, Hardened Shields ends early.

### Rationale
* Expand the Disruptor's identity without drastically impacting existing playstyles. Purification Nova still exists in its current state, albeit being locked behind an upgrade.
  * I'm not touching Purification Nova.
* Increase the skill-ceiling. Void Well is most effective when units immediately engage an opposing army (utilizing Hardened Shields). However, this leaves the Bulwark Disruptor vulnerable to flanks (as the Gateway complement is no longer present).
* Add support to gateway units without directly buffing the units themselves. Void Well synergizes well high-mobility armies.
* Provide mid-game options to "crack" turtled positions. Hardened Shields allows units to "shrug off" a single attack from a sieged unit. Ideally, this will provide an alternative to switching to Tempest production.
* Improve survivability of Colossi. Colossi can "tower" above Assuming the Protoss players times Void Well correctly, a full-Shields Colossus will reduce damage from 5 Vikings from 140 to 100, potentially allowing it to survive 1 additional volley. Under the same scenario, an unshielded Colossus would be restored 10 shields and reduce a 5-viking volley from 140 damage to 136 damage.
* Increase robo-opener variety (and potentially increase them overall).
* Give Protoss players a door (that takes 2 seconds to open).


### Tunable Parameters
* Siege/unsiege timing. Currently set to a have an unsiege time approximately 3x greater than the siege time; other sc2 units have either the same siege/unsiege time or a shorter unsiege time. I believe this is the right approach, as a short siege time encourages the player to "toe the line" when setting up for an engagement and ultimately increase mobility. A long unsiege time punishes the Protoss player if they fail to fall back to defend the Bulwark after engagement.
* Disruptor build requirements. Currently set to none since the Disruptor has no offensive capabilities out-of-the-box.
* Purification Nova Upgrade cost. This will likely need to be tuned so that Purification Nova "feels" accessible.
* The Structure tag. This is intended to prevent movement abilities (Recall, loading, Graviton Beam, and Abduct) and leans into the fantasy of the Disruptor "tethering" to a different dimension. This is highly experiemental and might be more trouble than it's worth.
* Disruptor vitals. The nerf to Shields and Health is partially to offset the increased availability and utility, but also to improve viability of the Baneling in ZvP.
* Range of Void Well. Currently set to 2.5 so that players get used to the feel of it. This may eventually be reduced to create a rough ratio of 4-8 Gateway Units to 1 disruptor. If the range is too small, pathing around the disruptor will make the ability much harder too use.
* Void Well Cooldown. Currently set to 14.2. Ideally, I'd like to see this cooldown encourage a loop of "deploy->Void Well->engage->retreat->Void Well->engage->...". Players should feel that they have enough time in between uses to have a meaningful engagement.
* Void Well Shield restoration, currently set to a single heal of 10. This allows all units to mitigate at least 1 attack. Increasing it beyond 10, or changing the heal to be over time or override a unit's shield restoration delay/rate could encourage a stationary playstyle.
* Hardened Shields duration. Currently set to 1.4. I'm aiming for Hardened Shield to only exist long enough to mitigate 1 volley. If the duration is too short, units will struggle to engage and actually benefit from it. Too long of a duration encourages stationary playstyles.

### Counterplay
* Bulwark Disruptors are Structures. The vital reduction to (80/80) causes the Bulwark Disruptor to die to 2 Banelings or 2 Tempests (with Tectonic Destabilizers).
  * Banelings need better viability in ZvP. The baneling building damage is uniquely suited for this.
* Flanking. Bulwark Disruptors can't be recalled and are punished by a long unsiege time.
