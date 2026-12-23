# Diagrams

## Pipeline

```mermaid
flowchart TD
    CSV[claims.csv] --> APP[expense_app.py]
    PDF[documents/*.pdf] --> EXT[Gemini: extract invoice data]
    APP --> EXT
    EXT --> DUP[Code: find duplicates]
    DUP --> CLS[Gemini: classify claim]
    POL[policy.md] --> CLS
    CLS --> DEC[Code: apply rules]
    DEC --> OUT[results.csv]
    EXT <-.-> CACHE[(cache)]
    CLS <-.-> CACHE
```

## Decision rules

Checks run from top to bottom, and the first one that matches decides. A processing error also leads to manual review.

```mermaid
flowchart TD
    A{Document readable?} -- No --> M[MANUAL_REVIEW]
    A -- Yes --> B{Duplicate document?}
    B -- Yes --> M
    B -- No --> C{Credit note, unreadable total<br>or not EUR?}
    C -- Yes --> M
    C -- No --> D{Amount matches document?}
    D -- No --> R[REJECTED]
    D -- Yes --> E{Personal expense?}
    E -- Yes --> R
    E -- No or unclear --> F{Anything left after<br>subtracting alcohol?}
    F -- No --> R
    F -- Yes --> G{Public transport?}
    G -- Yes --> OK[APPROVED]
    G -- No --> H{Business purpose<br>and not personal?}
    H -- No purpose --> R
    H -- Unclear --> M
    H -- Yes --> I{Category}
    I -- Taxi --> OK
    I -- Other --> M
    I -- Meal --> J{30 EUR or less?}
    I -- Client meal --> K{Client named?}
    I -- Accommodation --> N{Nights known?}
    I -- Equipment, software, services --> Q{200 EUR or less?}
    J -- Yes --> OK
    J -- No --> R
    K -- No --> M
    K -- Yes --> L{80 EUR or less?}
    L -- Yes --> OK
    L -- No --> R
    N -- No --> M
    N -- Yes --> P{120 EUR per night or less?}
    P -- Yes --> OK
    P -- No --> R
    Q -- Yes --> OK
    Q -- No --> M
```
