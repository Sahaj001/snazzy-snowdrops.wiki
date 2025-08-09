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
