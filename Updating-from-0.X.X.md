If you are updating from a 0.X.X server to 1.X.X you must follow this guide to keep your legacy quarters.

Backup your server before doing ANY of the steps below, you will NOT be given any support or sympathy if something goes wrong and you did not backup your server, this process has been thoroughly tested so you *should* be fine, but we will not take any blame if you did not backup your server.

Keep your server closed to players while porting old quarters, any new ones a player may make while you port old ones will be overridden by legacy quarters to prevent conflicts.

# Steps to update to 1.X.X
1. Shut down your server
2. Delete `Quarters/config.yml`, many config nodes have changed
3. Delete any Quarters related permission nodes in your `townyperms.yml` (follow the installation page for a guide on new permission nodes)
4. Install a 1.X.X Quarters jar
5. Run the command `/qa port true`, the true argument will enable console output and is the only way to see what went wrong if anything does go wrong

At this point you should hopefully have all your quarters successfully ported. Any towns that did successfully port will have the old quarter data deleted as it is no longer needed, any towns that may have not been successful for whatever reason will keep their old metadata so it can still be ported, if the console tells you any did fail, join our Discord for support.

## Example video
https://youtu.be/VyMNCT6dXOI