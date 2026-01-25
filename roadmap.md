```mermaid
---
config: elk
---

flowchart TB
    A[Start] --> B
    
    subgraph B[Process Phase]
        direction LR
        B1[Step 1] --> B2[Step 2] --> B3[Step 3]
    end
    
    B --> C
    
    subgraph C[Review Phase]
        direction TB
        C1[Draft] --> C2[Review]
        C2 --> C3[Approve]
        C2 --> C4[Reject]
    end
    
    C --> D[End]
    
```