# Overall Architecture 

---

## File Structure

```
DecodeLabs/
│
├── frontend/
│   ├── index.html
│   ├── styles.css
│   └── script.js
│
├── backend/
│   ├── server.js
│   ├── db.js
│   ├── .env
│   ├── package.json
│   └── models/
│       └── User.js
│
└── database/
    ├── ARCHITECTURE.md
    └── README.md
```

---

## Control Flow

```mermaid
flowchart TD
    Browser["Browser\nlocalhost:3000"]

    subgraph frontend["frontend/"]
        HTML["index.html"]
        CSS["styles.css"]
        JS["script.js"]
    end

    subgraph backend["backend/  —  Port 3000"]
        SRV["server.js"]
        DB["db.js"]
        ENV[".env"]
        MDL["models/User.js"]
    end

    subgraph mongo["MongoDB  —  Port 27017"]
        COL["decodelabs.users"]
    end

    Browser -->|"visits localhost:3000"| SRV
    SRV -->|"serves static files"| frontend
    frontend -->|"fetch API calls"| SRV
    SRV --> MDL
    SRV --> DB
    DB -->|"reads URI"| ENV
    DB -->|"mongoose.connect"| COL
    MDL -->|"queries"| COL
```

---

*DecodeLabs Internship — 2026*
