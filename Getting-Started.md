Timed Actions are like animations, but they do not animate the player model directly.
Think of it like a status effect the player can have, without the potion effect.

## Creating a Timed Action
Let's start with creating a timed action for the player entity,
we want to simply give the player blindness for 10 seconds and after that teleport them to 0, 0.
This would be easy to implement without a timed action, but would break when the world is reloaded or the player dies/leaves, if there is no custom saving/loading setup, which can get complex rather quickly with the more you have of this sort of things.

```java
public class TeleportPlayerAction extends EntityTimedAction<PlayerEntity> {
 public TeleportPlayerAction(Identifier actionIdentifier, Predicate<PlayerEntity> predicate) {
        super(actionIdentifier, predicate);
    }
}
```

Now we have created a empty `EntityTimedAction` that supports entities that extend the `PlayerEntity` class.
There are a few mandetory methods we have to inherit from the `EntityTimedAction` class.

```java
public class TeleportPlayerAction extends EntityTimedAction<PlayerEntity> {
    public TeleportPlayerAction(Identifier actionIdentifier, Predicate<PlayerEntity> predicate) {
        super(actionIdentifier, predicate);
    }

    @Override
    public void render(PlayerEntity player, float yaw, float tickDelta, MatrixStack matrixStack, VertexConsumerProvider vertexConsumerProvider, int light) {

    }

    @Override
    public long getMaxDuration() {
        return 20 * 10; // Duration of the action in ticks, so 20 ticks * 10 seconds = 200 ticks
    }

    @Override
    public void onStart(World world, PlayerEntity player) {
        // We apply the blindness effect to the player
        player.addStatusEffect(new StatusEffectInstance(StatusEffects.BLINDNESS), getMaxDuration(), 0, false, false);
    }

    @Override
    public void onPause(World world, PlayerEntity player) {

    }

    @Override
    public void onResume(World world, PlayerEntity player) {

    }

    @Override
    public void onStop(World world, PlayerEntity player) {
        // Now we teleport the player since the timed action ran out
        player.teleport(0, 0, 0);
    }

    @Override
    public void onRestart(World world, PlayerEntity player, TimedAction<PlayerEntity> timedAction) {

    }

    @Override
    public void onTick(World world, PlayerEntity player) {

    }
}
```
### Registration
After we have created our `TimedAction` we need to register it for the game to detect it.

```java
public class ModTimedActions {
    private static final TimedActionRegistry REGISTRY = TimedActionRegistry.of(ModMain.MOD_ID);
    public static final Identifier TELEPORT_ACTION = REGISTRY.registerEntityAction("teleport_player", TeleportPlayerAction::new, entity -> entity instanceof PlayerEntity);

    public static void register() {

    }
}
```

Now we could already go into the game and apply the timed action to a player using the /timed_actions command, but let's say we want to play the action when the user uses a certain item.

```java
public class TeleportItem extends Item {
    @Override
    public TypedActionResult<ItemStack> use(World world, PlayerEntity user, Hand hand) {
        if(world.isClient()) return TypedActionResult.success(player.getStackInHand(hand));
        
        user.startTimedAction(ModTimedActions.TELEPORT_ACTION);

        return TypedActionResult.success(player.getStackInHand(hand));
    }
}
```
_The reason there is a `startTimedAction` method inside the `Entity` class is because of [Interface Injections](https://wiki.fabricmc.net/tutorial:interface_injection) they are awesome_