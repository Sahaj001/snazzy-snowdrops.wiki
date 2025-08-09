```mermaid
sequenceDiagram
    autonumber
    participant User as User
    participant DOM as Browser (JS)
    participant VB as ViewBridge (Py)
    participant IS as InputSystem (Py)
    participant GE as GameEngine.tick()
    participant P as Player
    participant W as World

    User->>DOM: keydown "W"
    DOM->>DOM: push {type:"keydown", key:"w"} to inputQueue
    GE->>VB: get_input_events()
    VB-->>GE: [{type:"keydown", key:"w"}]
    GE->>IS: poll_js()  (queue += events)
    GE->>IS: consume_events()
    IS-->>GE: [{keydown "w"}]
    GE->>P: move(dx=0, dy=-1, world=W)
    P->>W: check collision / passability
    W-->>P: passable? yes → update Pos
    GE->>GE: continue updates
    GE->>DOM: render via ViewBridge.draw(draw_cmds)

```


```mermaid
stateDiagram-v2
    [*] --> Idle
    Idle --> PollingJS: poll_js()
    PollingJS: fetch events from ViewBridge.get_input_events()
    PollingJS --> Queued: _queue.extend(events)
    Queued --> Consuming: consume_events()
    Consuming: return events and clear _queue
    Consuming --> Idle
```

```mermaid
sequenceDiagram
    autonumber
    participant P as Player
    participant W as World
    participant EB as EventBus
    participant INV as Inventory System
    participant UI as UI/HUD
    participant GE as GameEngine.tick()

    P->>W: interact() with Fruit
    W-->>P: Fruit present & in range
    P->>EB: post GameEvent(type="picked_up", payload={item_id:"fruit"})
    GE->>EB: poll()  (end of tick or phase)
    EB-->>GE: [picked_up]
    GE->>INV: handle picked_up → inventory.add("fruit",1)
    INV-->>GE: success
    GE->>UI: notify to refresh inventory HUD
    UI-->>GE: queued redraw (next render pass)
```


## Sample code
```js
let inputQueue = [];

document.addEventListener('keydown', (e) => {
    inputQueue.push({ type: 'keydown', key: e.key });
});
document.addEventListener('keyup', (e) => {
    inputQueue.push({ type: 'keyup', key: e.key });
});

// Pyodide calls this to get queued events
function getInputEvents() {
    const events = inputQueue;
    inputQueue = [];
    return events;
}
```

```py
from pyodide import js

class ViewBridge:
    def get_input_events(self):
        """Pull key events from JS input queue."""
        return list(js.getInputEvents())

class InputSystem:
    def __init__(self, view_bridge):
        self.view_bridge = view_bridge
        self._queue = []

    def poll_js(self):
        """Fetch from JS and queue internally."""
        self._queue.extend(self.view_bridge.get_input_events())

    def consume_events(self):
        """Return all events and clear queue."""
        events = self._queue
        self._queue = []
        return events

def tick(self, dt):
    # Step 1: Fetch latest JS input events
    self.input.poll_js()

    # Step 2: Process them
    for evt in self.input.consume_events():
        if evt["type"] == "keydown":
            if evt["key"] == "ArrowUp" or evt["key"] == "w":
                self.world.players[0].move(0, -1, self.world)
            elif evt["key"] == "ArrowDown" or evt["key"] == "s":
                self.world.players[0].move(0, 1, self.world)
            elif evt["key"] == "ArrowLeft" or evt["key"] == "a":
                self.world.players[0].move(-1, 0, self.world)
            elif evt["key"] == "ArrowRight" or evt["key"] == "d":
                self.world.players[0].move(1, 0, self.world)

```
