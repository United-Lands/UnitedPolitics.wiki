# Player commands

Necessary permission: `united.politics.player`

## General Commands

* `/opinion <observer> [subject]` — Lists all opinions of the observer entity. If an optional subject is provided, shows only the opinion of the observer about the subject.

## Towny commands

Commands specific to servers running UnitedPolitics in conjunction with Towny.

### Town commands

* `/t paytribute <target> <amount>` — Sends an `<amount>` of town money to the `<target>` (a town or nation). Paying tribute will raise the sender's town's reputation with the target by an amount specified by the plugin settings (default: 1 reputation point per 10,000 monetary units). If reputation passthrough is enabled, will also raise the reputation of actors up (town → region → nation) or down (nation → regions → towns) the hierarchy by a predefined fraction. 

# Admin commands

All admin commands run with `/unitedpoliticsadmin`. This guide uses the shorter alias `/upa`.

Necessary permission: `united.politics.admin`

## General Commands

* `/upa reload` Reloads the config files and refreshes the cache be reloading all database reputation records.
* `/upa forcenewday` Executes the reputation decay routine that normally happens once a day.

## Reputation commands

* `/upa reputation ...`
    * `create <observer> <subject> <key> <value>` — Creates a new reputation record, defining an opinion of value `<value>` that `<observer>` has of `<subject>`. The record base values will be pulled from the config section named `record_definitions.<key>`. _Example: "/uta reputation create SomeNation SomeTown paid-tribute 20" will create a record where SomeTown will have a reputation of 20 with SomeNation for having paid tribute._
    * `set <observer> <subject> <key> <value>` — Sets the reputation record to `<value>` between `<observer>` and `<subject>` in the provided `<key>`. Will throw an error if no existing record can be found.
    * `add <observer> <subject> <key> <value>` — Adds `<value>` to the reputation record between `<observer>` and `<subject>` in the provided `<key>`. Will throw an error if no existing record can be found.
    * `remove <observer> <subject> <key>` — Removes the record with key `<key>` between `<observer>` and `<subject>`. Will throw an error if no existing record can be found.