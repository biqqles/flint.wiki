Solars are, loosely speaking, astronomical objects which hang in space, in [Systems](). This slightly peculiar name comes from the `DATA/SOLAR` directory.

#### `Solar(Entity)`
>A solar is something fixed in space.
>
|Attributes          |Type                  |Notes                                                       |
|:-------------------|----------------------|------------------------------------------------------------|
|`pos`               |`PosVector`           |Position vector for this solar                              |
|`rot`               |`RotVector`           |Position vector for this solar                              |
|`_system`           |`System`              |The system this solar resides in                            |
|**Methods**         |                      |                                                            |
|**`sector()`**      |`str`                 |The human-readable navmap coordinate (the centre of) this solar resides in|

---

#### `Object(Solar)`
>Generic class for a celestial body - a solid object in space.
>
|Attributes          |Type                  |Notes                                                       |
|:-------------------|----------------------|------------------------------------------------------------|
|`archetype`         |`str`                 |                                                            |

---

#### `BaseSolar(Object)`
>The physical manifestation__ of a [Base]().
>
|Attributes            |Type                  |Notes                                                       |
|:---------------------|----------------------|------------------------------------------------------------|
|`reputation`          | str                  |The nickname of the faction this base belongs to            |
|`base`                |`str`                 |Nickname for the base (in universe.ini) this solar represents|
|**Methods**           |                      |                                                            |
|**`owner()`**         |`Faction`             |The Faction entity that operates this base                  |
|**`universe_base()`** |`Base`                |The Base entity this solar represents                       |

---

#### `Jump(Object)`
>A jump conduit is a wormhole - natural or artificial - between [Systems]().
>
|Attributes                |Type                  |Notes                                                       |
|:-------------------------|----------------------|------------------------------------------------------------|
|`goto`                    |`str`                 |                                                            |
|**Methods**               |                      |                                                            |
|**`origin_system()`**     |`System`              |The system this wormhole starts in                          |
|**`destination_system()`**|`System`              |The system this wormhole ends in                            |

---

#### `TradeLaneRing(Object)`
>A trade lane ring is a component of a trade lane, a structure which provides "superluminal travel" within a system.
>
|Attributes          |Type                  |Notes                                                       |
|:-------------------|----------------------|------------------------------------------------------------|
|`prev_ring`         |`Optional[str]`       |                                                            |
|`next_ring`         |`Optional[str]`       |                                                            |

---

#### `Wreck(Object)`
>Wrecks (called "secrets" in the game files) are lootable, wrecked ships floating in space.
>
|Attributes          |Type                  |Notes                                                       |
|:-------------------|----------------------|------------------------------------------------------------|
|`loadout`           |`str`                 |Loot that is dropped upon being shot                        |

---

#### `Spheroid(Object)`
>A star or planet. (Abstract.)
>
|Attributes          |Type                  |Notes                                                       |
|:-------------------|----------------------|------------------------------------------------------------|
|`atmosphere_range`  |`int`                 |                                                            |
|`burn_color`        |`Tuple[int, int, int]`|                                                            |

---

#### `Star(Spheroid)`
>A star in a System.
>
|Attributes          |Type                  |Notes                                                       |
|:-------------------|----------------------|------------------------------------------------------------|
|`star`              |`str`                 |                                                            |
|`ambient_color`     |`Tuple[int, int, int]`|                                                            |

---

#### `Planet(Spheroid)`
>A planet in a System.
>
|Attributes          |Type                        |Notes                                                 |
|:-------------------|----------------------------|------------------------------------------------------|
|`spin`              |`Tuple[float, float, float]`|                                                      |

---

#### `PlanetaryBase(BaseSolar, Planet)`
>A base on the surface of a planet, typically accessible via a docking ring.
>
This subclass defines no additional attributes or methods.

---

#### `Zone(Solar)`
>A zone is a region of space, possibly with effects attached.
>
|Attributes          |Type                                               |Notes                         |
|:-------------------|---------------------------------------------------|------------------------------|
|`size`              |`Union[int, Tuple[int, int], Tuple[int, int, int]]`|The dimensions of the zone    |
|`shape`             |`Literal['sphere', 'ring', 'box', 'ellipsoid']`    |The shape the zone takes      |