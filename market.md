```mermaid
classDiagram
    class Market {
        +int time_index = 3600
        +list agents
        +list market_prices
        +Agent agent_100
        +agent_100_strategy(time: int) tuple
        +run_simulation() list
    }
    class Agent {
        +int agent_id
        +float cash
        +int shares
        +list orders
        +place_bid_order(price: float) bool
        +place_sell_order(price: float) bool
        +withdraw_order() void
        +random_action() tuple
    }

    Market "1" *-- "n" Agent : contains
    Market --> market_prices : updates
    Market --> agent_100 : manages
    Market --> run_simulation : uses
    Market --> agent_100_strategy : applies

