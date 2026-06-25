# Data Flow

> _Auto-generated DeepWiki. Derived from static analysis of the repository at the referenced commit. Verify against source before relying on operational details._

```mermaid
graph LR
    Src["Source data"] --> Ing["Ingestion"]
    Ing --> Trans["Transformation"]
    Trans --> Store["Curated store"]
    Store --> Cons["Analytics / consumers"]
```
