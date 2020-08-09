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

``` swift
public override func didMove(to view:​ SKView)
```

### `didBegin(_:​)`

Is called when a collision happens between player and food or monster

``` swift
public func didBegin(_ contact:​ SKPhysicsContact)
```

#### Parameters

  - contact:​ - contact:​ the collison that occurs

#### Returns

the node which collided with the player is removed
