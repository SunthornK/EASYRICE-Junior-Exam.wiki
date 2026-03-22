<html><head></head><body><h1>API Reference</h1>
<p>Base URL: <code>http://localhost:3000</code> · All bodies are JSON.</p>
<hr>
<h2>Endpoints</h2>

Method | Endpoint | Description
-- | -- | --
GET | /standard | List all standards (cached from S3 at startup)
GET | /history | List inspections — supports ?inspectionId=, ?fromDate=, ?toDate=
GET | /history/:id | Get full inspection by ID
POST | /history | Create inspection (triggers calculation)
PUT | /history/:id | Update note/price/samplingPoint/samplingDate
DELETE | /history | Bulk delete — body: { "ids": ["id1", "id2"] }

</body></html>