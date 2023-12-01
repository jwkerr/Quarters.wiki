Quarters comes out of the box with a few different quarter types to choose from. You can change a quarter's type with the command `/quarters type {type}` or by using the admin command `/quartersadmin type {type}`

---

# Apartment

This is the default quarter type, it can have an owner and the owner can set trusted users. The owner, anyone they have trusted, and anyone with perms in the underlying Towny plot have permission to alter this quarter type. All other quarter types have this behaviour and are additive to this functionality.

# Commons

The commons quarter type allows players to switch and item use within the quarter. It also allows players to use beds in the quarter's bounds. By default these extra permissions are only granted to residents of the town the quarter is in but this can be extended to non-residents by setting the quarter to an embassy using `/quarters toggle embassy`.

# Public

The public type allows all Towny permissions to be undertaken within it's bounds, that means players can build, destroy, switch and item use.

# Shop

This will allow players to create shops within the quarter, keep in mind that the functionality of this relies on the shop plugin itself supporting Quarters or support for the shop plugin being added into Quarters.

# Station

The station type allows players to place, destroy and use boats and minecarts within the quarter. By default this only applies to residents of the town the quarter is in but much like the commons type, this functionality can be extended to all players by setting the quarter as an embassy using `/quarters toggle embassy`.

# Worksite

The worksite type is much like the commons type but it allows players to build and destroy.