# Event-Driven Investment Model Flowchart

This flowchart represents the steps involved in building and deploying an event-driven investment model.

```mermaid
flowchart TD
    A[Define Event Types] --> B[Collect Data]
    B --> C[Feature Engineering]
    C --> D[Select Model]
    D --> E[Test and Optimize]
    E --> F[Deploy in Real-Time]
    F --> G[Monitor and Improve]
    G --> C[Iterate Feature Engineering]

    %% Subprocess breakdown
    B --> B1[Fetch Structured Data]
    B --> B2[Fetch Unstructured Data]
    B --> B3[Integrate Data]

    C --> C1[Generate Event Features]
    C --> C2[Generate Market Features]
    C --> C3[Apply NLP]
    C --> C4[Apply Time Series Analysis]

    D --> D1[Choose Supervised Model]
    D --> D2[Choose Unsupervised Model]
    D --> D3[Choose Deep Learning Model]
