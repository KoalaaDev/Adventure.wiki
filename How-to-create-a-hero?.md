# Creating a new Hero
A new Hero can be created by simply subclassing the abstract `Player` class.
Here is a step by step guide using an already existing hero.

```java
@EntityInfo(width = 192, height = 192)
@CombatInfo(hitpoints = 100)
@MovementInfo(velocity = 150)
@CollisionInfo(collision = true, collisionBoxWidth = 60, collisionBoxHeight = 80)
public final class Wizard extends Player implements IUpdateable{

    private static final Wizard instance = new Wizard();
    private final FireballAbility range = new FireballAbility(this);
    
    public static Wizard create() {
        
        return instance;
    }

    public Wizard() {
        super("wizard");
        this.name = "Wizard";
    }
}
```
We declare a Wizard class that extends `player` and implements `IUpdateable` from `litiengine`. We can add decorators to specify certain attributes to the hero, such as collision information, movement, hitpoints and size. When creating the constructor, remember that the sprite's initial name is used as the parameter in `super()`. We add a static reference so that the character can be referenced at all times without creating new instances and add a `FireballAbility` called `range`. Remember `range` as it will be important later on how to implement abilities.

## The update method loop
```java
@Override
public void update() {
   if (this.isTouchingGround()) {
      this.consecutiveJumps = 0;
   }
   if (this.colllideDeadly()){
      //respawn player
      this.die();
    }
}
```
The update loop is the most crucial method in the class, running continuously on the game loop. You can use this to specify behaviour that should be checked every frame. An example would be if the player collides with a Deadly object, kill the player.
## How to add an ability?
```java
public void attack(){
    if(range.hasEnded()){
        range.cast();
        cooldown = 0;
    }
    
}
```
An example attack method for the class in that if the ability ends, it will cast another one.
### How to set up controls for your ability?
The game engine already provides basic implementation control for walking and jumping. However, to attack would require us to subclass the `MovementController`.

```java
public class PlayerMovementController extends PlatformingMovementController<Player>{
    private List<Integer> attackKeys = new ArrayList<>();
    private List<Integer> interactKeys = new ArrayList<>();
    private boolean canInteract = true;
    private final Player player;

	public PlayerMovementController(Player player) {
		this(player, KeyEvent.VK_ENTER, KeyEvent.VK_F);
	}

	public PlayerMovementController(Player player, int attack) {
		super(player);
		this.player = player;
		addAttackKey(attack);
	}
        public void addAttackKey(int keyCode) {
		if (!attackKeys.contains(keyCode)) attackKeys.add(keyCode);
	}
        @Override
	public void handlePressedKey(KeyEvent event) {
		super.handlePressedKey(event);
		if (attackKeys.contains(event.getKeyCode())) 
                   player.attack();
	}
}
```
In this basic controller implementation, we subclass the platformer controller from the game engine and add a configurable attack key. Notice the method `handlePressedKey` runs every time we press any key.<br>
To implement it in our class, we must call `addController()` in the constructor.
```java
addController(new PlayerMovementController(this));
```
## Implementing the ability class
```java
public class FireballAbility extends Ability{
	private Player player;
	public FireballAbility(Player executor) {
		super(executor);
		this.player = executor;
	}

	@Override
	public AbilityExecution cast() {
		Game.world().environment().add(Fireball.instance());
		Game.audio().playSound(Resources.sounds().get("audio/fireball.mp3"), Fireball.instance());
		// spawn the fireball depending on the direction of the player
		if(player.getFacingDirection() == Direction.LEFT)
			Fireball.instance().setLocation(GeometryUtilities.transpose(Wizard.create().getLocation(), -100, 100));
		if(player.getFacingDirection() == Direction.RIGHT)
			Fireball.instance().setLocation(GeometryUtilities.transpose(Wizard.create().getLocation(), 200, 100));
		
		return super.cast();
	}

	public boolean hasEnded(){
		return !Fireball.instance().isLoaded();
	}

	@Override
	public boolean isActive(){
		return !hasEnded();
	}
}
```
We specify in `Cast()` what the ability does. In this example, depending on the direction of the player, a `Fireball` entity is spawned at the transposed location of the player coordinates.

## Implementing custom attack animation
We can override the `createAnimationController()` method of `Player` and add a new controller object from the game engine.
```java
@Override
protected IEntityAnimationController<?> createAnimationController() {
    IEntityAnimationController<?> controller = new CreatureAnimationController<>(this, true);
    controller.add(new Animation("wizard-attack-right", true, false));
    controller.add(new Animation("wizard-jump-right", true, false));
    controller.add(new Animation("wizard-death-right", true, true));
    controller.addRule(x -> Wizard.create().isDead(), x -> "wizard-death-right");
    controller.addRule(x -> Wizard.create().range.isActive(), x -> "wizard-attack-right");
    controller.addRule(x -> Wizard.create().jump.isActive(), x -> "wizard-jump-right");
    
    return controller;
}
```
In this example, we get the sprites from the save file generated by the game engine (You can add them through the Utiliti Game editor) and create an `Animation` object. We then add it to a new `CreatureAnimationController<>()` specifying it to use this class and to fallback onto default idle and walk animations. We then add rules which tell the controller when the animation should be played then return the controller.

