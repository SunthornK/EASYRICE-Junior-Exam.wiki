# Data Flow

End-to-end flows for each user interaction.

---

## Create Inspection

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant BE as Backend
    participant DB as SQLite

    User->>FE: Fill form + submit
    FE->>FE: zod validates
    opt File uploaded
        FE->>FE: Parse .json → extract grains + imageURL
    end
    FE->>BE: POST /api/history
    opt No rawData
        BE->>BE: Fetch raw.json from S3
    end
    BE->>BE: calculate(grains, standard)
    BE->>DB: INSERT
    BE-->>FE: 201 Inspection
    FE->>FE: Invalidate history cache → navigate to /result/:id
```

- File is read with `FileReader`, parsed, sent as `rawData` in JSON body (no multipart)
- If no file uploaded, backend fetches from S3

---

## View Result

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant BE as Backend

    User->>FE: Navigate to /result/:id
    FE->>BE: GET /api/history/:id
    BE-->>FE: Full Inspection
    FE->>FE: Render image + info cards + tables
```

---

## Edit Result

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant BE as Backend

    User->>FE: Edit note/price/samplingPoint/date
    FE->>BE: PUT /api/history/:id
    BE-->>FE: Updated Inspection
    FE->>FE: Invalidate caches → navigate to /result/:id
```

Only note, price, samplingPoint, and samplingDate are editable. Standard and calculation results are locked.

---

## History + Search

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant BE as Backend

    User->>FE: Open /history
    FE->>BE: GET /api/history
    BE-->>FE: HistoryListItem[]

    User->>FE: Search by ID
    FE->>BE: GET /api/history?inspectionId=xxx
    BE-->>FE: Filtered results (LIKE '%xxx%')
```

Pagination is handled client-side (10/20/50 rows per page). Date range filters use `fromDate`/`toDate` query params.

---

## Delete

```mermaid
sequenceDiagram
    actor User
    participant FE as Frontend
    participant BE as Backend

    User->>FE: Select rows → Delete
    FE->>BE: DELETE /api/history { ids: [...] }
    BE-->>FE: 204
    FE->>FE: Invalidate history cache → table re-fetches
```

---

## Standards

Fetched once on the Create page → cached for the session (`staleTime: Infinity`). Not fetched on Edit page — standard is locked after creation.