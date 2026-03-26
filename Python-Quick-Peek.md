Curious about what it takes to bend the power of Trade Dangerous to your own nefarious, noble, or gloriously over-engineered purposes?

This page is a very small introduction to poking TD from Python. It is not a full Python tutorial, and it is not the full TD API reference. It is just enough to get you to the point where you can start asking sensible questions and making the machine do tricks.

If you have not installed TD yet, see the [Setup Guide](https://github.com/eyeonus/Trade-Dangerous/wiki/Setup-Guide).

If you want to know what the CLI commands do, see [Command Line Options](https://github.com/eyeonus/Trade-Dangerous/wiki/Command-Line-Options).

---

### Contents
* [Getting Started](#getting-started)
* [Importing Trade Dangerous](#importing-trade-dangerous)
* [Creating a TradeDB](#creating-a-tradedb)
* [Looking Things Up](#looking-things-up)
* [Disambiguation](#disambiguation)
* [Exploring Objects](#exploring-objects)
* [A Slightly More Interesting Example](#a-slightly-more-interesting-example)
* [Writing a Small Helper Function](#writing-a-small-helper-function)
* [Other Useful Parts of TD](#other-useful-parts-of-td)
* [Want To Go Further](#want-to-go-further)
---

# Getting Started

Start a Python interpreter.

On Windows, that might be:

```powershell
python
```

or:

```powershell
py
```

On Mac or Linux, it is usually:

```bash
python3
```

If you already know your way around Python, `ipython` is also a nice choice:

```bash
pip install ipython
ipython
```

Whichever route you take, get yourself to a Python prompt that looks something like:

```python
>>>
```

The ideal way to use this page is to type or paste each non-comment line and see what happens.

# Importing Trade Dangerous

Older code snippets may show imports like:

```python
import tradedb
```

That is not the modern public entry point you should be using.

Use this instead:

```python
import tradedangerous as td
```

That gives you access to the main top-level TD objects in a way that is intended to be used by other code.

# Creating a TradeDB

The cornerstone of TD is the `TradeDB` class.

Create one like this:

```python
import tradedangerous as td
tdb = td.TradeDB()
```

That gives you a live Trade Dangerous database object, loaded with systems, stations, items, and the various lookup/query machinery TD uses.

This can take a little while, because `TradeDB()` loads a lot of data.

If you want to know what is hanging off it:

```python
help(tdb)
```

# Looking Things Up

A lot of useful TD work starts with lookups.

## Systems

```python
sol = tdb.lookupSystem("sol")
print(sol.name())
print(sol.posX, sol.posY, sol.posZ)
```

## Stations

```python
abe = tdb.lookupStation("Abraham Lincoln")
print(abe.name())
print(abe.system.name())
```

If you already have the system, you can narrow the station lookup to that system:

```python
abe = tdb.lookupStation("Abraham Lincoln", sol)
```

## Flexible place lookup

`lookupPlace()` is the flexible one. It can return either a `System` or a `Station` depending on what you asked for.

```python
phoenix = tdb.lookupPlace("ascendingp")
type(phoenix)

sol = tdb.lookupPlace("@sol")
type(sol)

abe = tdb.lookupPlace("sol/hamlinc")
type(abe)
```

# Disambiguation

This is one of the more useful bits of TD to understand.

A bare name can be ambiguous. It might match a system, or a station, or several of each.

## Force a system match with `@`

```python
sol = tdb.lookupPlace("@sol")
```

## Force a station match with `/`

```python
abe = tdb.lookupPlace("/abraham lincoln")
```

## Match a station within a system

```python
abe = tdb.lookupPlace("sol/hamlinc")
```

or, if you want to be explicit that the left-hand side is a system:

```python
abe = tdb.lookupPlace("@sol/hamlinc")
```

## Duplicate system names

TD also supports indexed system disambiguation when more than one system shares the same name.

If TD offers you something like:

```text
Some System@1
Some System@2
```

then you can use that exact indexed form:

```python
system = tdb.lookupSystem("Lorionis-SOC 13@2")
```

The important thing to remember is that `@` is doing two related but different jobs:

- `@name` means "this is definitely a system name"
- `name@2` means "pick the second matching system with this name"

# Exploring Objects

Once you have looked something up, Python gives you a couple of good ways to poke at it.

## `type()`

```python
type(sol)
type(abe)
```

## `help()`

```python
help(sol)
help(abe)
```

## `dir()`

```python
dir(sol)
dir(abe)
```

You can also just inspect attributes directly:

```python
print(sol.posX, sol.posY, sol.posZ)
print(sol.stations)
print(abe.system.name())
print(abe.lsFromStar)
```

# A Slightly More Interesting Example

Let us do something a bit more fun:

- pick an origin system
- pick five random systems
- work out which is closest
- ask TD how to get there

First, build a proper list of systems.

`tdb.systemByID.values()` is a dictionary view, not an indexable list, so turn it into a list first:

```python
system_table = list(tdb.systemByID.values())
len(system_table)
system_table[0]
system_table[-1].name()
```

Now grab a few systems at random:

```python
import random

visit_me = random.sample(system_table, 5)
print(visit_me)
print(visit_me[0].name())
```

Pick an origin:

```python
origin = tdb.lookupSystem("Eranin")
```

Find the closest:

```python
closest = min(visit_me, key=lambda candidate: candidate.distanceTo(origin))

print("{start} -> {dest}: {dist:.2f} ly".format(
    start=origin.name(),
    dest=closest.name(),
    dist=origin.distanceTo(closest),
))
```

Now ask TD for a route:

```python
help(tdb.getRoute)

route = tdb.getRoute(origin, closest, 15)
if not route:
    print("Shame, couldn't find a route.")
else:
    route_names = [system.name() for system, distance in route]
    print("Route:", route_names)
```

`getRoute()` returns a list of `(system, distance_so_far)` pairs, not just raw system names, so remember to unpack both values.

# Writing a Small Helper Function

Doing the same thing repeatedly is what functions are for.

Here is a tiny helper that finds the closest destination and shows the route:

```python
def route_to_closest(origin, destinations, max_ly=15):
    closest = min(destinations, key=lambda candidate: candidate.distanceTo(origin))
    print("Closest:", closest.name(), "{:.2f} ly".format(origin.distanceTo(closest)))

    route = tdb.getRoute(origin, closest, max_ly)
    if not route:
        print("No route found.")
    else:
        print("Route:", ", ".join(system.name() for system, distance in route))
```

Now try it:

```python
route_to_closest(origin, visit_me)
route_to_closest(origin, visit_me, 20)

origin = tdb.lookupSystem("Diso")
route_to_closest(origin, visit_me)

sol = tdb.lookupSystem("sol")
lave = tdb.lookupSystem("lave")
sirius = tdb.lookupSystem("sirius")

route_to_closest(sol, [lave, sirius])
```

Python also lets you name parameters explicitly:

```python
route_to_closest(origin=origin, destinations=visit_me, max_ly=9)
```

# Other Useful Parts of TD

`TradeDB` is the old warhorse, but it is not the only useful thing exported by TD.

## `TradeEnv`

`TradeEnv` carries environment/configuration state such as debug and detail settings.

```python
import tradedangerous as td

tdenv = td.TradeEnv(debug=1)
tdb = td.TradeDB(tdenv=tdenv)
```

## `TradeORM`

`TradeORM` is the ORM-backed interface to the TD database.

```python
import tradedangerous as td

tdenv = td.TradeEnv()
tdo = td.TradeORM(tdenv=tdenv)
```

If you are building tools that want to work closer to the database and modern ORM session model, this is worth a look.

## `TradeCalc`

`TradeCalc` contains the trade calculation machinery.

If you are trying to do route/profit calculation programmatically rather than just looking things up, this is one of the places you will end up.

## Exceptions

TD also exports the important exception types at the top level, for example:

- `TradeException`
- `SimpleAbort`

# Want To Go Further

A few useful next steps are:

- `help(td)`
- `help(td.TradeDB)`
- `help(td.TradeORM)`
- `help(td.TradeCalc)`

If you are learning Python as well as TD, the official Python docs are here:

https://docs.python.org/3/

If you are building against TD in a serious way, the source is the real reference. The public top-level imports in `tradedangerous` are the best place to start.

And if you do build something fun, useful, cursed, or all three, do let us know.
