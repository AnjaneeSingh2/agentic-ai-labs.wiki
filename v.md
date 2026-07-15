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

<img width="431" height="218" alt="image" src="https://github.com/user-attachments/assets/1391dfd1-c14a-4ed2-b229-a5829f801986" />
<img width="668" height="334" alt="image" src="https://github.com/user-attachments/assets/56755cc7-67b3-4f14-b2b4-9d307050b743" />

Now, downloaded snapshot.py from claude and uploaded on cloud shell

