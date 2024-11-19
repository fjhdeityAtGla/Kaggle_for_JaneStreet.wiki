Welcome to the Kaggle_for_JaneStreet wiki!
```mermaid
classDiagram
    class Agent {
        +int agent_id
        +float cash = 500
        +int shares = 10
        +list orders
        +place_bid_order(price: float) bool
        +place_sell_order(price: float) bool
        +withdraw_order() void
        +random_action() tuple
    }
    
    Agent --> orders : updates
    Agent --> cash : decreases in place_bid_order()
    Agent --> shares : decreases in place_sell_order()
