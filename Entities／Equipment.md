This file defines entities for equipment. 'Equipment' includes anything which can be mounted on a ship or carried in its hold.

There are also several non-entity section types that appear in equipment files. These include Lod, TradeLane, InternalFX, AttachedFX, Explosion, Light, Motor, LootCrate, Munition and Shield sections. Currently these are excluded as they do not exactly fit flint's entity model, and partly for the sake of simplicity in the first incarnation of equipment parsing.

#### `Equipment(Entity)`
>Something which can be mounted on a ship or carried in its hold.
>
|Attributes                |Type             |Notes                                                                             |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`lootable`                |`bool`           |Whether this equipment can be dropped by ships upon destruction                    |
|`mass`                    |`int`            |Unused in the final version of the game                                            |
|**Methods**               |                 |                                                                                   |
|**`icon()`**              |`bytes`          |This equipment's icon in [TGA](https://en.wikipedia.org/wiki/Truevision_TGA) format|
|**`good()`**              |`Good`           |The good entity for this piece of equipment                                        |
|**`sold_at()`**           |`Dict[Base, int]`|A dict of bases that sell this good of the form {base: price}                      |
|**`price()`**             |`int`            |The default price of this equipment                                                |

---

#### `Mountable(Equipment)`
>Abstract class for a piece of equipment that is mountable.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`volume`                  |`int`            |Volume of one unit in ship's cargo bay                                             |


---

#### `External(Mountable)`
>Abstract class for a piece of mountable equipment that is externally mounted, and therefore typically destructible.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`hit_pts`                 |`int`            |                                                                                   |

---

#### `Weapon(External)`
>Abstract class for a piece of external equipment that is a weapon.
>
This subclass defines no additional attributes or methods.

---

#### `Gun(Weapon)`
>Abstract class for a piece of mountable equipment that is externally mounted, and therefore typically destructible.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`power_usage`             |`float`          |                                                                                   |
|`muzzle_velocity`         |`int`            |                                                                                   |
|`refire_delay`            |`float`          |                                                                                   |

---

#### `Mine(Equipment)`
>A mine that can be dropped into space.
>
This subclass defines no additional attributes or methods.

---

#### `MineDropper(Weapon)`
>A dispenser for mines.
>
This subclass defines no additional attributes or methods.

---

#### `CloakingDevice(Weapon)`
>A cloaking device. Used in cutscenes in the campaign as well as on servers with cloaking devices enabled through FLHook.
>
This subclass defines no additional attributes or methods.

---

#### `Thruster(External)`
>A thruster that provides supplementary acceleration and velocity to the main engine.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`power_usage`             |`float`          |                                                                                   |

---

#### `ShieldGenerator(External)`
>A piece of equipment that generates a shield bubble around a ship which absorbs damage from weapon fire.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`power_usage`             |`float`          |                                                                                   |
|`shield_type`             |`str`            |                                                                                   |
|`max_capacity`            |`float`          |                                                                                   |
|`explosion_resistance`    |`float`          |                                                                                   |

---

#### `Power(Mountable)`
>A piece of equipment that generates a shield bubble around a ship which absorbs damage from weapon fire.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`capacity`                |`int`            |                                                                                   |
|`charge_rate`             |`int`            |                                                                                   |
|`shield_type`             |`str`            |                                                                                   |
|`max_capacity`            |`float`          |                                                                                   |
|`explosion_resistance`    |`float`          |                                                                                   |

---

#### `Tractor(Mountable)`
>A tractor beam generator.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`max_length`              |`int`            |Maximum range of beam in M                                                         |

---

#### `Scanner(Mountable)`
>A scanner, akin to a radar transmitter/receiver.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`range`                   |`int`            |Maximum contact acquisition range in M                                             |
|`cargo_scan_range`        |`int`            |Maximum cargo scan range in M                                                      |

---

#### `CounterMeasure(Equipment)`
>A countermeasure that can be deployed against seeking missiles.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`lifetime`                |`float`          |                                                                                   |

---

#### `CounterMeasureDropper(Weapon)`
>A countermeasure dispenser.
>
This subclass defines no additional attributes or methods.

---

#### `RepairKit(Equipment)`
>A nanobot that can be used to repair hull damage.
>
This subclass defines no additional attributes or methods.

---

#### `ShieldBattery(Equipment)`
>A shield battery, used to recharge shields instantaneously.
>
This subclass defines no additional attributes or methods.

---

#### `Engine(Mountable)`
>A reaction engine that must be mounted to a ship to provide propulsion.
>
This subclass defines no additional attributes or methods.

---

#### `Armor(Mountable)`
>An armour upgrade.
>
|Attributes                |Type             |Notes                                                                              |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`hit_pts_scale`           |`float`          |Multiplier applied to ship hull hit points when mounted                            |

---

#### `CargoPod(Mountable)`
>A cargo pod. These can absorb damage but this is their only function in the final game.
>
This subclass defines no additional attributes or methods.

#### `Commodity(Equipment)`
>A Commodity is a tradeable piece of "equipment". Unlike other forms of equipment, commodities can typically be bought and sold for variable amounts on different bases.
>
|Attributes                |Type              |Notes                                                                             |
|:-------------------------|-----------------|-----------------------------------------------------------------------------------|
|`decay_per_second`        |`int`            |Whether this equipment can be dropped by ships upon destruction                    |
|`volume`                  |`int`            |Volume of one unit in ship's cargo bay                                             |
|**Methods**               |                 |                                                                                   |
|**`sold_at()`**           |`Dict[Base, int]`|A dict of bases that sell this commodity of the form {base: price}                 |