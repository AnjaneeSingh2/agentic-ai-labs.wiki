```
┌─────────────┐     ┌──────────────┐     ┌───────────────────┐
│ OCI APIs    │────▶│ snapshot.py  │────▶│ Object Storage     │
│ Compute     │     │ - fetch      │     │ latest.json (state)│
│ BlockVolume │     │ - diff       │     │ history/*.json     │
│ BootVolume  │     │ - notify     │     │ diffs/*.json        │
└─────────────┘     └──────┬───────┘     └───────────────────┘
                            │
                            ▼
                   ┌────────────────┐
                   │ OCI Notifications│ (optional, on change)
                   └────────────────┘
```