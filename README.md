# Polyglot Persistence Logistics Pipeline
## Setup
1. `cp .env.example .env`
2. `docker-compose up --build`
## Verification
- Logs: `docker-compose logs app`
- Postgres: `docker-compose exec postgres psql -U postgres -d logistics -c "SELECT * FROM invoices;"`
- Mongo: `docker-compose exec mongo mongosh -u mongo -p mongo123 --eval "db.packages.find()"`
- Neo4j: Browser at http://localhost:7474, query `MATCH (d:Driver)-[:LOCATED_IN]->(z) RETURN d,z`
- API: `curl http://localhost:8000/query/package/pkg-test-456`
Events processed on startup, reconciliation runs after.
