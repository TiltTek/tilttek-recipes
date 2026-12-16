# Tilttek recipes

The Symfony Flex recipes of the Tilttek packages, the gaming and gamification family. Until the packages have their
public launch, a site reads them from this repository; at the launch, the recipes are proposed to
[symfony/recipes-contrib](https://github.com/symfony/recipes-contrib), and this repository is no longer needed.

## Use it from a site

Add one line to the `composer.json` of the site, keeping the official recipes with `flex://defaults`:

```json
{
    "extra": {
        "symfony": {
            "endpoint": [
                "https://raw.githubusercontent.com/TiltTek/tilttek-recipes/main/endpoint/index.json",
                "flex://defaults"
            ]
        }
    }
}
```

A site that also uses PHIL packages lists both endpoints, the PHIL one and this one, before `flex://defaults`.

A `composer require` of a package listed here then applies its recipe.

| Package | Versions | What the recipe does |
|---|---|---|
| `tilttek/advent-calendar-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_advent_calendar.yaml` and the routes of `config/routes/tilttek_advent_calendar.yaml` |
| `tilttek/dice-probability-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_dice_probability.yaml` |
| `tilttek/dice-tower-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_dice_tower.yaml` and the routes of `config/routes/tilttek_dice_tower.yaml` |
| `tilttek/escape-room-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_escape_room.yaml` and the routes of `config/routes/tilttek_escape_room.yaml` |
| `tilttek/exchange-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_exchange.yaml` |
| `tilttek/game-engine-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_game_engine.yaml` and the routes of `config/routes/tilttek_game_engine.yaml` |
| `tilttek/journal-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_journal.yaml` |
| `tilttek/loot-tables-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_loot_tables.yaml` |
| `tilttek/luck-tokens-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_luck_tokens.yaml` |
| `tilttek/reading-quests-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_reading_quests.yaml` |
| `tilttek/sets-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_sets.yaml` |
| `tilttek/table-safety-bundle` | 0.1 | Registers the bundle, writes `config/packages/tilttek_table_safety.yaml` and the routes of `config/routes/tilttek_table_safety.yaml` |

## Layout

| Path | What it holds |
|---|---|
| `<vendor>/<package>/<version>/manifest.json` and its files | The sources of a recipe, in the shape of `symfony/recipes` |
| `endpoint/index.json` | The list of the recipes and the links Flex follows, `recipe_template` among them |
| `endpoint/<vendor>.<package>.<version>.json` | One recipe, its manifest and its files inlined |
| `bin/build-endpoint.php` | Writes `endpoint/` and the address above from the sources and `repository.txt` |

## Change a recipe

Edit the sources, then write the endpoint again; nothing else in `endpoint/` is edited by hand.

```sh
php bin/build-endpoint.php
php bin/build-endpoint.php --check    # fails while endpoint/ or this file are out of date
```

Requires PHP 8.5 or later, with no package to install.

## License

MIT, see [LICENSE](LICENSE).
