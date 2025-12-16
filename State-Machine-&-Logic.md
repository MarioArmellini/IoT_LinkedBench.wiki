# State Machine & Logic

The system follows a deterministic state machine:

- **Empty** → No interaction possible
- **Available** → Interaction enabled
- **Studying / Open to Chat** → Selected by user
- **Study Buddy** → Automatic state for two users

The mode button is automatically blocked when interaction is not meaningful, preventing invalid states and improving robustness.
