# Ore Forever

An add-on for **World of Warcraft: Forever**: it shows where ore veins stand, with one
icon per patch on the world map and the minimap, the Mining skill each vein takes and
what mining it gives. In every language of the game. `/oref`.

Everything it does is described in its own README, which is in the package too:
[authoring/OreForever/README.md](authoring/OreForever/README.md). The text of its CurseForge page is in
`branding/CurseForge-listing-OreForever.md`.

**Checked offline, and loaded in the real game.** The add-on is checked against a stand-in for the
game client, in every language of the game, and has been loaded in the game without an error on
record. The checklist at the end of its README is still to be gone through there.

It is the sibling of [Skin Forever](https://github.com/diegopzz/SkinForever) and
[Herb Forever](https://github.com/diegopzz/HerbForever), on the engine written for Skin Forever.

## Install

Copy the add-on's folder from `authoring` (`OreForever`) into the Forever client's `Interface/AddOns`
folder, so that `AddOns/OreForever/OreForever.toc` exists, then `/reload`. No other add-on is needed.

## Layout

| Path | What it holds |
|---|---|
| `authoring/OreForever` | The add-on: descriptor, data tables, the words of its profession in every language, textures, libraries, README, changelog, licence and notices. |
| `authoring/_gather` | The engine the gathering add-ons share (`src`: map icons, routes, minimap, discoveries, settings page, commands, error log, and the strings in every language) and the libraries they ship. Not an add-on itself: it is copied into each by `tools/sync_engine.py`. |
| `tools/harness` | A stand-in for the game client, and the scenarios the add-on is run against. |
| `tools/*.py` | The checks and the packaging; `build_nodes.py`, which built the data tables, reading tables the other scripts hold; `check_strings.py`, which holds every translation against the English, key by key; `check_apis.py`, which holds every function the add-ons call of the client against the client's own API documentation, says when one may hand back a value the client keeps secret, and holds what each call is given against the arguments that documentation asks for; the maker of the icon, the logo and the banner. |
| `branding` | The icon, the logo, the banner, and the text of the CurseForge page. |

The engine is written once and kept in each repository of the three: this one holds a copy of it.
A change made to it here is to be made in the other two as well, and `tools/sync_engine.py` run
after it in each.

## Check and build

The checks need Python 3 (written on 3.11) with `lupa`, the Lua 5.1 runtime the add-ons are run in:

    python -m pip install --target tools/_vendor lupa==2.8

Then, from the root of the repository:

    python -I tools/lint_lua.py authoring/OreForever            # every file compiles as Lua 5.1, and the add-on's own rules hold
    python -I tools/run_tests.py authoring/OreForever           # the scenarios against the stand-in client, in every language of the game; the README's figure for them is held to the number that ran
    python -I tools/check_strings.py authoring/OreForever       # every translation is whole, in its own words, with its placeholders in order
    python -I tools/check_apis.py authoring/OreForever   # every function of the client the add-on calls is one it has, one that may hand back a secret value is read through a guard, and every call is given the arguments the client's documentation asks for
    python -I tools/package.py authoring/OreForever dist/OreForever-<version>.zip

After a change to `authoring/_gather`:

    python -I tools/sync_engine.py                 # copies the engine into the add-on (--check only says whether it is the same)

The checks need nothing else. The tool that makes the icon, the logo and the banner needs Pillow.

The data tables are built from sources that are not in this repository: the pages and lists of
[Wowhead's database for WoW: Forever](https://www.wowhead.com/forever), read from client tables
exported from <https://wago.tools> as well, the table of spawn points the GatherLite add-on ships,
pfQuest and a cMaNGOS `classic-db` dump. Each script says in its first lines what it takes. What
the tables are built from is listed in the add-on's `THIRD_PARTY_NOTICES.md`.

## Release

A change is released by a pull request whose merge lands on `main`: GitHub then checks, packages
and uploads the add-on to CurseForge when its `## Version:` line changed, and tags it. The add-on's
project on CurseForge is in `tools/curseforge.json`, with the type each upload is made as: beta
until the add-on's README has been gone through in the game, release after that. An add-on the
file names no project for is checked and packaged, and not uploaded; its token is asked about all
the same, on a pull request. A run started by hand uploads the current version as the type chosen
there. Every pull request to `main` is checked, whatever it touches, and `main` takes a change
only by a pull request whose check has passed. The upload needs the repository secret
`CF_API_TOKEN`. The actions the workflow runs on are looked at every week by Dependabot
(`.github/dependabot.yml`), which opens a pull request when one has a new version.

## Licence

GNU General Public License, version 3 or later. See `LICENSE`; and see the add-on's
`THIRD_PARTY_NOTICES.md` for the work of others that it contains and derives from.


World of Warcraft and Blizzard Entertainment are trademarks of Blizzard Entertainment. This
project is not affiliated with or endorsed by Blizzard.
