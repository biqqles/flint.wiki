#### `Good(Entity)`
>A Good is the physical (transferable) representation of something that can be bought or sold. It maps the abstract definition of commodities, equipment and ships to things that are tradeable.
>
|Attributes                |Type                         |Notes                                                                         |
|:-------------------------|-----------------------------|------------------------------------------------------------------------------|
|`item_icon`               |`Optional[str]`              |Path to icon, relative to DATA                                                |
|`price`                   |`int`                        |The default price for this good, pre market multiplier                        |
|**Methods**               |                             |                                                                              |
|**`icon_path()`**         |`str`                        |The absolute path to the .3db file containing this item's icon                |
|**`icon()`**              |`bytes`                      |This good's icon in [TGA](https://en.wikipedia.org/wiki/Truevision_TGA) format|
|**`market()`**            |`Dict[bool, Dict[Base, int]]`|The market for this good, i.e. the bases it is bought and sold on and their prices|
|**`sold_at()`**           |`Dict[Base, int]`            |A dict of bases that sell this good of the form {base: price}                 |
|**`bought_at()`**         |`Dict[Base, int]`            |A dict of bases that buy this good of the form {base: price}                  |
|**`price_at(base: Base)`**|`int`                        |The price this good fetches at the given base                                 |

---

#### `EquipmentGood(Good)`
>The good of a piece of equipment.
>
|Attributes                |Type                         |Notes                                                                         |
|:-------------------------|-----------------------------|------------------------------------------------------------------------------|
|`equipment`               |`str`                        |Nickname of the good this equipment represents                                |
|`combinable`              |`bool`                       |                                                                              |
|**Methods**               |                             |                                                                              |
|**`equipment_()`**        |`Equipment`                  |The Equipment entity this good refers to                                      |


---

#### `CommodityGood(EquipmentGood)`
>The good of a commodity. This is the place where the distinction between equipment and commodities is made.
>
|Attributes                |Type                         |Notes                                                                         |
|:-------------------------|-----------------------------|------------------------------------------------------------------------------|
|`good_sell_price`         |`float`                      |                                                                              |
|`bad_buy_price`           |`float`                      |                                                                              |
|`bad_sell_price`          |`float`                      |                                                                              |
|`good_buy_price`          |`float`                      |                                                                              |
|`shop_archetype`          |`str`                        |                                                                              |
|**Methods**               |                             |                                                                              |
|**`commodity()`**         |`Commodity`                  |The Commodity entity this good refers to                                      |

---

#### `ShipHull(Good)`
>The hull of a ship, meaning a ship with no equipment mounted.
>
|Attributes                |Type                         |Notes                                                                         |
|:-------------------------|-----------------------------|------------------------------------------------------------------------------|
|`ship`                    |`str`                        |Nickname of a Ship                                                            |
|**Methods**               |                             |                                                                              |
|**`ship_()`**             |`Ship`                       |The Ship that uses this hull                                                  |

---

#### `ShipPackage(Good)`
>A ship "package" is the form a ship is buyable in. As a kind of "composite" good, it does not have an inherent `price` attribute, unlike other goods. Its cost is the sum of the hull and all "addons", which are the equipment mounted on the ship when purchased.
>
|Attributes                |Type                         |Notes                                                                         |
|:-------------------------|-----------------------------|------------------------------------------------------------------------------|
|`hull`                    |`str`                        |Nickname of a ShipHull                                                        |
|`addon`                   |`List[Tuple[str, str, int]]` |Tuple of the form (equipment nickname, hardpoint nickname, ?)                 |
|**Methods**               |                             |                                                                              |
|**`hull_()`**             |`ShipHull`                   |The ShipHull entity of this package's hull                                    |
|**`ship()`**              |`Ship`                       |The Ship this package represents                                              |
|**`cost()`**              |`int`                        |The cost of this ship package when bought. Note that this is distinct from Good's _price_, which ShipPackage lacks. Instead a ship's cost at the vendor is the sum of the prices of its hull and default equipment ("addons")|