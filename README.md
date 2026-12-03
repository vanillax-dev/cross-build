# Cross-Build: Terran and Commonwealth

An X4: Foundations mod. Build normal ships, equipment and station modules from either economy.

Commonwealth items get a Terran recipe, and Terran items get a Commonwealth recipe: 881 items,
covering the base game and every Egosoft DLC. Your yard's or build storage's build method is the
one switch:

- **Terran** uses Terran materials (computronic substrate, energy cells, metallic microlattice,
  silicon carbide). This now works on Commonwealth items too.
- **Universal** uses Commonwealth materials (hull parts, claytronics and so on). This now works
  on Terran items too.

Set it for everything under Player Information > Global Orders > Default preferred build method,
or per station: select it, open Preferred Build Method and untick "Use global setting". A Terran
start defaults to Terran, so check it before your first build.

## Prices

Recipe values follow Egosoft's own Terran-to-Commonwealth ratios. Ships, station modules and
missiles cost the same value as the vanilla recipe. Equipment on the Terran route costs more:
engines 2.19x, shields 1.39x, guns and turrets 1.54x, mines 6.95x.

**Boron items still need water** on the Terran route, the same amount as their normal recipe.
The Terran economy doesn't make water, so bring it in or build a Water Production module.

## Not covered

- Items the base game already lets you build from both economies (left unchanged).
- Items no one can give you a blueprint for: NPC-only gear and hulls, Teladi trade-station
  modules, drop and terraforming drones.
- One-off and limited-edition ships: the Erlking and its equipment, the Timelines racers (their
  engines and shields are covered), and the Astrid yacht and its equipment.
- Xenon and Kha'ak ships, and deprecated items. Xenon equipment from research is covered.
- Items added by other mods. Cross-Build covers the base game and Egosoft's DLC only.
- Research. For that, see
  [Cross-Build: Terran Research](https://steamcommunity.com/sharedfiles/filedetails/?id=3827357565).

## Works with Cross-Build: Terran Research

This mod changes ship, equipment and station-module recipes, not research.
[Cross-Build: Terran Research](https://steamcommunity.com/sharedfiles/filedetails/?id=3827357565)
pays for HQ research in Terran materials. Use either one or both; neither needs the other.

## Requirements

- X4: Foundations 9.00 or later
- Cradle of Humanity DLC
- Optional: Split Vendetta, Kingdom End, Tides of Avarice, Timelines, Hyperion Pack, Envoy Pack.
  Their items are covered if you own them.

Safe to add to an existing save and to remove later. Finish or cancel builds that use its
recipes before removing it.

Replaces **Terran-Built Commonwealth Ships**. Do not run both: unsubscribe from the old mod.

## Install

**Steam:** subscribe on the
[Steam Workshop](https://steamcommunity.com/sharedfiles/filedetails/?id=3824234576).

**Without Steam:** download the zip from
[GitHub Releases](https://github.com/vanillax-dev/cross-build/releases/latest) and extract it
into the X4 `extensions` folder, so that you get `extensions/cross_build/content.xml`. Use one or
the other, not both.

Then start X4 and check that "Cross-Build: Terran and Commonwealth" is enabled under Settings >
Extensions.

## Known interactions

Mods that rebalance recipe costs or build times usually change only the Universal recipe, so they
do not change Cross-Build's Terran recipes, which use the vanilla build time. Such a mod may log
harmless "No matching node" errors for Terran station modules whose Universal recipe Cross-Build
converts.

## Vanilla X

Cross-Build is part of [Vanilla X](https://vanillax.dev/), a collection of X4: Foundations mods.
Questions and bug reports:
[Vanilla X Discord](https://discord.gg/xQAZjBNrJg).

## Credits

Made by GamingShane (Vanilla X).

## License

MIT; see [LICENSE](LICENSE).

Developed with AI assistance.
