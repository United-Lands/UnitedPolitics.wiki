UnitedPolitics tracks reputation as records that hold *scores* representing an opinion of an *observer* (i.e. the one that holds the opinion) about a *subject* (i.e. the one that the opinion is about) regarding a certain *topic/key*. One observer can have multiple records about the same subject, both positive and negative, thus leading to an overall reputation score:

![Example for reputation records](https://i.ibb.co/Fqh6dCgz/Screenshot-2025-12-18-090658.png)

Opinions don't need to be reciprocal. Town A can have a negative opinion about town B, but town B can have a positive opinion about town A at the same time.

## Limits

Each *key* has a minimum and maximum value, determining how much it can influence the overall reputation. For example, paying tribute to a town or nation might never give more than +25 reputation regardless of how much money a player sends. These values can be freely configured.

Equally, the total reptation has a minimum and maximum amount. By default, these are -200 and 200, but may also be set differently by the server.

## Decay

Each reputation record has a decay rate. Every day at a specified time, all records are recalculated by applying the decay, making them move up or down towards 0 (representing the fading of opinions over time). At 0, records are removed.

**Note:** Some records may be set to have a decay of 0, meaning they will never change or be removed naturally, unless by some other mechanic.

## Passthrough

If enabled, changes to the opinion of an *observer* may be passed through to other actors in the geopolitical hierarchy. For example, killing a player of a town may give negative reputation with that town, but some of that negative reputation may also be passed on to the town's nation. Similarly, declaring war on a nation may pass on negative reputation to all of the nation's towns.

## Gaining reputation

Reputation records are created by certain action or events. A detailed list supported by default can be found on [this page](https://github.com/United-Lands/UnitedPolitics/wiki/Supported-Actions-and-Events).