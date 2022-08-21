Similar to Genshin Impact there are lots of possible elemental reactions:

## Overload
Applying from both statuses: Electro and Pyro. Order doesn't matter. 

After applying Electro status is clearing. Damage is multiplying by elemental mastery and own elemental reaction multiplier: 2x.

![image](https://user-images.githubusercontent.com/29630406/185780693-8ff62589-ebd1-4023-af26-af3198407618.png)

## Frozen
Applying from two statuses: Cryo and Hydro. Order doesn't matter.

After applying entity is covered with ice. Frozen entity cannot move. Ice cover can be melt with pyro attacks. Ice cover duration depends on elemental mastery.

_TODO: Frozen entity should not attack and ice cover should break with crit attacks deals additional damage._

![image](https://user-images.githubusercontent.com/29630406/185781105-5c961430-aa94-4df8-a2e4-ddc405851719.png)

## Vaporize
Applying from Hydro and Pyro statuses. Reaction multiplayer depends on order.

Reaction causes explosion with element that was applied at last. Also previous status is clearing, for vaporize Hydro will be removed and for reverse vaporize - Pyro.

Vaporize (Hydro+Pyro) deals 2x damage

Reverse Vaporize (Pyro+Hydro) deals 1.5x damage 

![image](https://user-images.githubusercontent.com/29630406/185786733-6ecfb581-7ab8-41ac-99f2-e2a4bfc3a0cf.png)

## Superconduct
Applying from Electro and Cryo statuses. Also work with frozen entities. Order doesn't matter.

Reaction creates superconduct explosion. All entities within radius get -10% defense debuff. Cleares Cryo and Electro statuses.

Weak reaction, 0.5x multiplier.

![image](https://user-images.githubusercontent.com/29630406/185786907-ca760bfe-8e9b-4ab1-8515-680f91d075eb.png)

## Swirl
Reaction with Anemo. Other possible elementals are: Cryo (including frozen entities), Pyro, Electro, Hydro. Order doesn't matter

Removes Anemo stat from victim. Causes explosion of last applied element.

Deals 0.6x damage

![image](https://user-images.githubusercontent.com/29630406/185787080-f1194053-6396-401c-b4c3-ab2b0faa4ce7.png)

## Melt
Reaction with Cryo (including frozen entities) and Pyro. Multiplier depends on order.

Removes both Cryo and Pyro statuses. Cryo+Pyro deals 2x damage, but Pyro+Cryo only 1.5x

![image](https://user-images.githubusercontent.com/29630406/185787243-15da2f48-a6c2-4dc1-8166-e31e4c6adaf0.png)

## Crystal
Reaction with Geo. Other possible elements are: Cryo, Pyro, Electro, Hydro.

Removes last applied status. Creates shield crystal can be picked up by players. Shield HP depends on attacker elemental mastery (HP = (5 * level) + 1 * (1 + mastery_bonus))

Shield obtain last applied element. If last element is Geo, it's absorbs 100% of damage otherwise - 40% but same element absorbing with 250% effectivity. Shield color depends on own elemental. Can be picked up after 3 seconds from appearing. Max living time 17 seconds. 

![image](https://user-images.githubusercontent.com/29630406/185787770-64a4add0-068e-4eb2-b6d5-5b060c9cc2af.png)

Shield renders as transparent entity costume/cover

![image](https://user-images.githubusercontent.com/29630406/185787846-1b19f488-1133-4c91-b537-380546d310cc.png)

## Burning
Dendro+Pyro, order doesn't matter. Causes long Dendro/Pyro damage depends what was the last applied status. Time depends on elemental mastery (time = 3 * (1 + mastery_bonus). Causes periodic damage every second. 

## Electro charged
Hydro + Electro. Does no additional damage but causes periodical damage by electro shocking (damage = level * (1 + mastery_bonus)). 

Causes damage every second. Searches for wet entities (with Hydro status) within 3 * 3 * 1 area and deals damage. Means it's more usefull to make electro attacks in wet crowd.

![image](https://user-images.githubusercontent.com/29630406/185788403-abce53b2-e9e5-4583-9ca9-2323ae1005cf.png)

## Reaction Explosion
Some reaction causes explosions, such as vaporize, superconduct, overload, swirl.

Explosion radius depends on entity level and elemental mastery (radius = level + mastery_bonus * 3)

## Elemental Mastery
Elemental mastery bonus is calculating same for all reactions. 

Bonus = 16 * elemental_mastery / (elemental_mastery + 2000)
