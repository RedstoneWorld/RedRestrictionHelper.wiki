# RestrictionCheck

### Plugin `bukkitPlugin`

= The plugin object.

### ActionTypes `actionType`

= The [ActionType](https://github.com/RedstoneWorld/RedRestrictionHelper/blob/master/src/main/java/de/redstoneworld/redrestrictionhelper/enums/ActionTypes.java) enum what needs to be checked.

### Location `location`

= The target location for the check.

### Player `targetPlayer`

= The player for whom the check is to be performed. The player must be online on the server.

> [!WARNING]
> Depending on the restriction plugin, the respective event listener checks whether the player for whom the event was triggered is actually in a relevant world. In doing so, the world is sometimes queried based on the player’s position rather than the target block location.
> 
> **Example on PlotSquared:** [PlayerInteractEvent listener](https://github.com/RedstoneFuture/PlotSquared/blob/main/Bukkit/src/main/java/com/plotsquared/bukkit/listener/PlayerEventListener.java#L1253-L1260)
> 
> ```java
>    @EventHandler(priority = EventPriority.LOW, ignoreCancelled = true)
>    public void onInteract(PlayerInteractEvent event) {
>        Player player = event.getPlayer();
>        BukkitPlayer pp = BukkitUtil.adapt(player);
>        PlotArea area = pp.getPlotAreaAbs();
>        if (area == null) {
>            return;
>        }
> ```

### CheckMethods `checkMethod`

= The [CheckMethod](https://github.com/RedstoneWorld/RedRestrictionHelper/blob/master/src/main/java/de/redstoneworld/redrestrictionhelper/enums/CheckMethods.java) for the check. For more details, click [here](/RedstoneWorld/RedRestrictionHelper/wiki/Check-Methods).