## Player permissions
Most perms that will actually make quarters usable are not available by default, this is due to creating them being an elevated permission.

It is recommended to give mayors and town staff these permissions through `townyperms.yml`:
- `quarters.landlord`
- `quarters.landlord.receive_command_feedback_from_town_members`

(If you are lazy, you can just give `quarters.command.quarters.*` for these perms if you want them to have all of them)
- `quarters.command.quarters.create`
- `quarters.command.quarters.edit.addselection`
- `quarters.command.quarters.edit.remove`
- `quarters.command.quarters.evict`
- `quarters.command.quarters.sell`
- `quarters.command.quarters.set.defaultsellprice`
- `quarters.command.quarters.set.owner`
- `quarters.command.quarters.set.type`
- `quarters.command.quarters.toggle.embassy`
- `quarters.command.quarters.toggle.sellondelete`

These are the perms marked as "False" on the [Commands & Permissions](https://github.com/jwkerr/Quarters/wiki/Commands-&-Permissions) page

## Staff permissions
It is recommended that you give your staff the permission node `quarters.command.quartersadmin` and `quarters.command.quartersadmin.*` (assuming your staff are trustworthy). You many want to not do this though and just give them the things you think they need and/or negate the ones they don't need.