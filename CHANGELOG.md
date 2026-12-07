# Changelog

## 1.0.0

Release for **Alfresco Content Services 25.3+** (Java 17). Breaking relative to older
0.x builds that targeted much older Alfresco versions.

### Platform and packaging
- Built against ACS Community packaging **25.3.0** and Alfresco SDK **4.12**
- Java **17** for compile and runtime
- AMP assembly via `maven-assembly-plugin` + Alfresco Maven Plugin
- Logging migrated to **Log4j2**
- `module.repo.version.min=25.3`
- GitHub Actions CI (`master` / `main` / `25.x`)

### Export behaviour
- **ISO-8601 dates** in metadata (`yyyy-MM-dd'T'HH:mm:ss.SSSX`, 24-hour / `HH`) for
  compatibility with alfresco-bulk-import 4.0.0 (fixes prior 12-hour `hh` shift and
  space-separated formats that import did not parse as ISO)
- Multi-valued properties continue to export as JSON arrays

### Artifact
- Module / Maven version: **1.0.0**
- AMP: `bulkexport-1.0.0.amp`
