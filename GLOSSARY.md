# Customers: Roguelike

An addon for the Customers mod, made for the Taverns modpack. Each team runs a tavern built from rooms through repeated roguelite runs of shifts.

## The Tavern

**Lot**:
A team's tavern area in the tavern world, including the street outside the wall.
_Avoid_: Claim, base

**Plot**:
The cells of a Lot that players can enter: the Rooms built so far. Players can never leave it.
_Avoid_: Area, chunks, claim

**Street**:
The space outside a Plot where customers and suppliers walk in from.
_Avoid_: Outside, road

**Room**:
A pre-furnished cell of the tavern with one Room Type. Once built, a Room is kept across Runs.
_Avoid_: Module, building, section

**Room Type**:
The kind of Room, decided by the stations its Dishes need, such as Kitchen, Brewery or Bakery.
_Avoid_: Category, station group

**Starter Restaurant**:
The small furnished set of Rooms, with both spawners, that every Lot begins with.
_Avoid_: Starter house, spawn build

**Furnishing**:
A small item players may place inside a Room: storage, a cooking station, a crop or a decoration.
_Avoid_: Decoration, block, build

## Runs

**Run**:
The Shifts from a fresh Menu until a failed Shift.
_Avoid_: Game, round, attempt

**Shift**:
One period of tavern service that players start themselves, scored in stars.
_Avoid_: Round, day, service

**Dish**:
One of the fixed items customers can order, with a set price, Tier and Room Type.
_Avoid_: Item, recipe, product

**Tier**:
How hard a Dish is, from 1 to 5. Higher Tiers only appear in the Draft deeper into a Run.
_Avoid_: Difficulty level, rarity

**Menu**:
The Dishes customers can order during the current Run.
_Avoid_: Offers, trades, spawner inventory

**Draft**:
The pick of 1 of 3 Dishes offered after a passed Shift.
_Avoid_: Unlock, reward, choice

## Economy

**Tavern Coin**:
Money that customers pay and suppliers take. It is only valid in the Run that minted it.
_Avoid_: Emerald, currency, money

**Stale Coin**:
A Tavern Coin from an ended Run, which suppliers refuse.
_Avoid_: Old coin, expired coin

**Supplier Stock**:
What the tavern supplier sells: ingredients for Dishes on the current Menu, plus a fixed Furnishing catalog.
_Avoid_: Supplier inventory, trades

## Meta-progression

**Reputation**:
A permanent currency that each Run earns based on how far it got.
_Avoid_: XP, meta coins, points

**Unlock**:
A permanent improvement bought with Reputation, such as a bigger starting Menu, new Dishes in the Draft pool, a lasting perk or a cosmetic.
_Avoid_: Perk, upgrade, meta feature
