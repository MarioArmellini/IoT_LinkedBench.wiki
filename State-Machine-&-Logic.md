# State Machine & Logic

The system follows a deterministic state machine:

stateDiagram
    Empty --> Available : 1 usuario
    Available --> Studying : botón modo
    Available --> OpenToChat : botón modo
    Available --> StudyBuddy : 2 usuarios
    Studying --> Available : usuario se levanta
    OpenToChat --> Available : usuario se levanta
    StudyBuddy --> Available : usuario se levanta

The mode button is automatically blocked when interaction is not meaningful, preventing invalid states and improving robustness.
