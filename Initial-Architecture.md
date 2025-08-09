```mermaid
classDiagram
    direction LR

    %% === Interfaces / Protocols ===
    class Object {
      <<interface>>
      +id: str
      +pos: Pos
      +destroy(): None
    }

    class Behaviour {
      <<interface>>
      +passable: bool
      +interactable: bool
    }

    class Interactable {
      <<interface>>
      +interact(actor: Entity): None
    }

    class Living {
      <<interface>>
      +hp: int
      +is_alive(): bool
      +take_damage(n:int): None
    }

    %% === Value types / models ===
    class Pos {
      +x: int
      +y: int
      +z: int
    }

    class Sprite {
      +id: str
      +w: int
      +h: int
      +src: str
    }

    class DrawCmd {
      +sprite_id: str
      +screen_x: int
      +screen_y: int
      +z: int
    }

    class Item {
      +id: str
      +name: str
      +stackable: bool
    }

    class Inventory {
      +slots: dict[str,int]
      +add(item_id:str, qty:int): None
      +remove(item_id:str, qty:int): bool
      +count(item_id:str): int
    }

    %% === Engine & Systems ===
    class GameEngine {
      +world: World
      +renderer: RenderSystem
      +input: InputSystem
      +events: EventBus
      +tick(dt:float): None
      +render(): None
      +spawn(e: Entity): None
    }

    class RenderSystem {
      +sprites: SpriteRegistry
      +build_draw_queue(world: World, camera: Camera): list~DrawCmd~
      +flush_to_view(cmds: list~DrawCmd~): None
    }

    class InputSystem {
      +consume_events(): list~InputEvent~
    }

    class EventBus {
      +post(evt: GameEvent): None
      +poll(): list~GameEvent~
    }

    class Camera {
      +x:int
      +y:int
      +screen_w:int
      +screen_h:int
      +world_to_screen(x:int,y:int): tuple~int,int~
      +center_on(pos:Pos): None
    }

    class SpriteRegistry {
      +get(id:str): Sprite
      +load_from_json(path:str): None
    }

    class ViewBridge {
      %% JS <-> Pyodide boundary
      +draw(cmds: list~DrawCmd~): None
      +get_input_events(): list~InputEvent~
      +load_assets(index_path:str): None
    }

    class InputEvent {
      +type: str  %% "keydown","keyup"
      +key: str
    }

    class GameEvent {
      +type: str  %% "picked_up","damaged","moved"
      +payload: dict
    }

    %% === World / Tiles ===
    class World {
      +players: list~Player~
      +entities: list~Entity~
      +tiles: TileMap
      +find_near(pos:Pos, radius:int): list~Entity~
      +is_passable(x:int,y:int): bool
      +update(dt:float): None
    }

    class TileMap {
      +width:int
      +height:int
      +tile_size:int
      +get(x:int,y:int): Tile
      +is_passable(x:int,y:int): bool
    }

    class Tile {
      +sprite_id: str
      +passable: bool
      +z: int
    }

    %% === Entities ===
    class Entity {
      <<abstract>>
      +id: str
      +pos: Pos
      +behaviour: Behaviour
      +update(world:World, dt:float): None
    }

    class Player {
      +inventory: Inventory
      +speed: float
      +move(dx:int, dy:int, world:World): None
    }

    class NPC {
      +ai_state: str
      +update(world:World, dt:float): None
    }

    class Tree {
    }

    class Fruit {
      +item_id: str
    }

    %% === Relationships ===
    Entity ..|> Object
    Entity o--> Behaviour
    Interactable <|.. Fruit
    Interactable <|.. Tree
    Living <|.. Player
    Living <|.. NPC

    Player --|> Entity
    NPC --|> Entity
    Tree --|> Entity
    Fruit --|> Entity

    GameEngine --> World
    GameEngine --> RenderSystem
    GameEngine --> InputSystem
    GameEngine --> EventBus
    RenderSystem --> SpriteRegistry
    RenderSystem --> ViewBridge
    RenderSystem --> Camera
    World --> TileMap
    TileMap --> Tile
    Player --> Inventory
```

## Interfaces
`Object`

    Purpose: Base interface for anything placed in the game world.

    destroy() → Removes the object from the game world.

`Behaviour`

    Purpose: Defines passability and interactability rules for an object.

    (No methods beyond property flags.)

`Interactable`

    Purpose: For objects the player can interact with.

    interact(actor: Entity) → Trigger an interaction with the given actor.

`Living`

    Purpose: For entities with health and life state.

    is_alive() → Returns True if HP > 0.

    take_damage(n: int) → Reduces HP by n.

## Models / Data Classes
`Pos`

    Purpose: Holds X, Y, Z coordinates in the world.

`Sprite`

    Purpose: Stores sprite dimensions and image source info.

`DrawCmd`

    Purpose: Represents a single sprite draw instruction for rendering.

`Item`

    Purpose: Represents an item type in the game.

`Inventory`

    Purpose: Manages collected items.

    add(item_id, qty) → Adds quantity of item to inventory.

    remove(item_id, qty) → Removes quantity if available.

    count(item_id) → Returns how many of that item you have.

## Engine & Systems
`GameEngine`

    Purpose: Orchestrates the game loop, systems, and world state.

    tick(dt) → Advances the game state by dt seconds.

    render() → Sends the current world state to the renderer for drawing.

    spawn(e) → Adds a new entity to the world.

`RenderSystem`

    Purpose: Creates draw queues and sends them to the view.

    build_draw_queue(world, camera) → Builds ordered list of draw commands based on visible entities and tiles.

    flush_to_view(cmds) → Sends draw commands to JS via the view bridge.

`InputSystem`

    Purpose: Handles input events.

    consume_events() → Returns and clears the list of input events.

`EventBus`

    Purpose: Decouples game events between systems.

    post(evt) → Adds an event to the queue.

    poll() → Returns and clears the event queue.

`Camera`

    Purpose: Determines which part of the world is visible.

    world_to_screen(x, y) → Converts world coords to screen coords.

    center_on(pos) → Centers camera on a given position.

`SpriteRegistry`

    Purpose: Maps sprite IDs to sprite metadata.

    get(id) → Returns sprite object for given ID.

    load_from_json(path) → Loads sprite definitions from file.

`ViewBridge`

    Purpose: Handles communication between Python and JS view layer.

    draw(cmds) → Requests JS to draw sprites from commands.

    get_input_events() → Pulls user input events from JS.

    load_assets(index_path) → Tells JS to load sprite assets.

`InputEvent`

    Purpose: Describes a user input action (key press/release).

`GameEvent`

    Purpose: Describes a game event (e.g., item pickup, damage).

## World / Tiles
`World`

    Purpose: Holds all entities, tiles, and game state.

    find_near(pos, radius) → Returns entities near a position.

    is_passable(x, y) → Returns True if tile at coords is walkable.

    update(dt) → Updates all world logic for dt.

`TileMap`

    Purpose: Manages grid of tiles.

    get(x, y) → Returns tile object at coords.

    is_passable(x, y) → Returns True if tile can be walked on.

`Tile`

    Purpose: Represents a single tile’s properties.

## Entities
`Entity (abstract)`

    Purpose: Base for all in-world entities with position and behavior.

    update(world, dt) → Updates the entity logic for the frame.

`Player`

    Purpose: Player-controlled entity.

    move(dx, dy, world) → Moves player with collision checks.

`NPC`

    Purpose: Non-player character with AI behavior.

    update(world, dt) → Updates NPC AI and movement.

`Tree`

    Purpose: Static non-passable entity; may be interactable.

`Fruit`

    Purpose: Interactable item that can be picked up.

    (Implements interact() from Interactable.)



## Game state
All the game state will be stored in game engine / world object, i.e everything in memory for now.

## Event management
User event will be captured by the ViewBridge, passed to the event bus (queue) and then our game engine can poll the queue and handle the event, i.e updating the game state.

```py
from pyodide import js

class ViewBridge:
   def get_input_events(self):
       events = js.getIputEvent(); 
       self.queue.push(events)

class Engine:
   def poll(self):
      while self.queue != null :
         # get the event and call the world object to update the state
```