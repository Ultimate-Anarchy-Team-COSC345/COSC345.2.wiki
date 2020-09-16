# GameScene

``` swift
public class GameScene:​ SKScene, SKPhysicsContactDelegate
```

## Inheritance

`SKPhysicsContactDelegate`, `SKScene`

## Initializers

### `init?(coder:​)`

``` swift
public required init?(coder aDecoder:​ NSCoder)
```

## Properties

### `screenWidth`

``` swift
var screenWidth:​ CGFloat
```

### `screenHeight`

``` swift
var screenHeight:​ CGFloat
```

## Methods

### `didMove(to:​)`

Called immediately after a scene is presented by a view. This method to creates the scene’s contents.
A contact is used when you need to know that two bodies are touching each other
A collision is used to prevent two objects from interpenetrating each other
An SKPhysicsBody object defines the shape and simulation parameters for a physics body in the system.

``` swift
public override func didMove(to view:​ SKView)
```

#### Parameters

  - view:​ The view that is presenting the scene.

### `randomSpawningFunction()`

randomSpawningFunction a random number is generated every 1/2 a second in which a monster or food is spawned

``` swift
@objc public func randomSpawningFunction()
```

#### Returns

a randomly spawned monster or food

### `randomNumber(range:​)`

randomNumber generator to generate an int between 1 to 5 inclusive

``` swift
public func randomNumber(range:​ ClosedRange<Int> = 1...5) -> Int
```

#### Parameters

  - range:​ int between 1 to 5 inclusive

#### Returns

a randomly generated int between 1 and 5 inclusive

### `randomNumber2(range:​)`

randomNumber2 generator to generate an int between 1 to 2 inclusive

``` swift
public func randomNumber2(range:​ ClosedRange<Int> = 1...6) -> Int
```

#### Parameters

  - range:​ int between 1 to 2 inclusive

#### Returns

a randomly generated int between 1 and 2 inclusive

### `spawnMonster(x:​)`

spawnMonster creates a copy of monster so that many of the same monster object can be spawned
many times and act as thier own individual entities

``` swift
public func spawnMonster(x:​ CGFloat)
```

#### Parameters

  - x:​ a GCFloat to decide what lane the spawned monster will fall down

#### Returns

a spawned monster just on the top vertical edge of the screen based on x

### `spawnHamsteak(x:​)`

``` swift
public func spawnHamsteak(x:​ CGFloat)
```

### `spawnHandsanitiser(x:​)`

``` swift
public func spawnHandsanitiser(x:​ CGFloat)
```

### `spawnToiletpaper(x:​)`

``` swift
public func spawnToiletpaper(x:​ CGFloat)
```

### `spawnCroissant(x:​)`

``` swift
public func spawnCroissant(x:​ CGFloat)
```

### `spawnMask(x:​)`

``` swift
public func spawnMask(x:​ CGFloat)
```

### `spawnVirus(x:​)`

``` swift
public func spawnVirus(x:​ CGFloat)
```

### `spawnFood(x:​)`

spawnFood creates a copy of food so that many of the same food object can be spawned
many times and act as thier own individual entities

``` swift
public func spawnFood(x:​ CGFloat)
```

#### Parameters

  - x:​ a GCFloat to decide what lane the spawned food will fall down

#### Returns

a spawned food just on the top vertical edge of the screen based on x

### `addSwipeGestureRecognizers()`

Adding the swipe gestures left and right to the scene

``` swift
public func addSwipeGestureRecognizers()
```

#### Returns

the array of left and right swipe gestures

### `handleSwipe(gesture:​)`

Handles the swipe gestures and decides where the player moves

``` swift
@objc public func handleSwipe(gesture:​ UIGestureRecognizer)
```

#### Parameters

  - gesture:​ left or right gesture based on users actions

### `updateScoreValue(value:​)`

Updates the score value. To win the game at the moment you need to have a score of 50

``` swift
public func updateScoreValue(value:​ Int)
```

#### Parameters

  - value:​ int which adds 10 to the score

#### Returns

the updated label score

### `updateLifeValue(value:​)`

Updates the life value, in a game you get three lives

``` swift
public func updateLifeValue(value:​ Int)
```

#### Parameters

  - value:​ int which decreses the life count by 1

#### Returns

the updated hearts on the bottom of the screen

### `projectileDidCollideWithPlayer(nodeA:​nodeB:​)`

Removes every sprite that comes in contact with the player

``` swift
public func projectileDidCollideWithPlayer(nodeA:​ SKSpriteNode, nodeB:​ SKSpriteNode)
```

#### Parameters

  - nodeA:​ the node that collides with the player node
  - nodeB:​ the player that collides with all other nodes

### `didBegin(_:​)`

Is called when a collision happens between player and food or monster

``` swift
public func didBegin(_ contact:​ SKPhysicsContact)
```

#### Parameters

  - contact:​ the collison that occurs

#### Returns

the node which collided with the player is removed
