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
    
    Market "1" *-- "n" Agent : contains
    Market --> market_prices : updates
    Market --> agent_100 : manages
    Market --> run_simulation() : uses
    Market --> agent_100_strategy(time: int) : applies

