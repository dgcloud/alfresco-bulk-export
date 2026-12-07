# Alfresco Bulk Export Tool

A bulk filesystem export tool for the open source [Alfresco](http://www.alfresco.com) CMS.

This module exports Alfresco-stored content (with properties) to the filesystem in the
format expected by the [Alfresco Bulk Import Tool](https://github.com/dgcloud/alfresco-bulk-import)
(dgcloud fork, companion release **4.0.0**). Export runs on the Alfresco server (even when
started remotely); you can also map a remote directory on the server and export there.

This repository is the **dgcloud** fork maintained for **Alfresco Content Services 25.3+**.

## Compatibility

* Alfresco Content Services / Community **25.3+** (`module.repo.version.min=25.3`)
* Java **17** (build and runtime)

## Build

Requires JDK 17 and Maven 3.8+:

```bash
mvn -B -f alfresco-bulk-export/pom.xml clean verify
```

The AMP is produced at:

* `alfresco-bulk-export/target/bulkexport-1.0.0.amp`

## Installation

1. Download the latest AMP from [Releases](https://github.com/dgcloud/alfresco-bulk-export/releases)
2. Shutdown your Alfresco instance
3. Make a backup of the original `alfresco.war` (on Tomcat: `${ALFRESCO_HOME}/tomcat/webapps`)
4. Install the AMP with the [Module Management Tool](http://wiki.alfresco.com/wiki/Module_Management_Tool)
5. Restart Alfresco and watch the log for errors

For Docker-based deployments, apply the AMP in a custom image build before starting the container.

## Usage

Alfresco bulk export can be used via the UI webscript or a webscript without a UI.

### Method 1 - UI webscript

```
http://{host}:{port}/alfresco/service/extensions/bulkexport/export
```

* **Folder NodeRef:** noderef of the folder to export (required unless From Date is set)
* **Output folder:** full path where nodes will be exported
* **From Date / To Date:** filter by modification time (example: `2017-03-01T00:00:00`)
* **Add aspects / Add properties / Update model data / Update model prefix:** migration helpers
* **Ignore Exported:** existing files will not be replaced
* **Export Versions:** export all versions of each node
* **Revision Head:** when exporting versions, number the head revision
* **Use Node Cache:** cache the node list under the output folder for repeated runs

### Method 2 - Webscript

```
http://{host}:{port}/alfresco/service/extensions/bulkexport/export?nodeRef={NodeRef}&base={base}&ignoreExported={ignoreExported}&exportVersions={exportVersions}&revisionHead={revisionHead}&useNodeCache={useNodeCache}&cancel={cancel}
```

* **nodeRef:** e.g. `workspace://SpacesStore/c494aff5-bedf-40fa-8d0d-2aebcd583579`
* **base:** server-side output path, e.g. `/home/gsdenys/export`
* **ignoreExported / exportVersions / revisionHead / useNodeCache:** optional flags (defaults `false`)
* **cancel:** job id to stop (folder noderef or from-date value)

When finished, the browser shows `Process finished Successfully` and content is under `{base}` on the server. Progress and errors also appear in the Alfresco log and UI.

## Metadata behaviour

* **Dates** are written as ISO-8601 (`yyyy-MM-dd'T'HH:mm:ss.SSSX`, 24-hour) so they round-trip cleanly with alfresco-bulk-import 4.0.0.
* **Multi-valued** properties are exported as JSON arrays (escaping commas and special characters).

## Logging

The module uses Log4j2 (`alfresco/module/*/log4j2.properties`). Defaults include:

```
logger.bulkexport-engine.name=org.alfresco.extensions.bulkexport.controler.Engine
logger.bulkexport-engine.level=info
logger.bulkexport-dao.name=org.alfresco.extensions.bulkexport.dao.AlfrescoExportDaoImpl
logger.bulkexport-dao.level=error
logger.bulkexport-filefolder.name=org.alfresco.extensions.bulkexport.model.FileFolder
logger.bulkexport-filefolder.level=error
logger.bulkexport-export.name=org.alfresco.extensions.bulkexport.Export
logger.bulkexport-export.level=info
```

## What's New?

### 1.0.0

* Targets **Alfresco Content Services 25.3+** and **Java 17**
* AMP packaging via Maven Assembly + Alfresco SDK 4.12; logging migrated to **Log4j2**
* Date export fixed to ISO-8601 with 24-hour clock (compatible with bulk-import)
* `module.repo.version.min=25.3`
* GitHub Actions CI; releases hosted on dgcloud

See [CHANGELOG.md](CHANGELOG.md).

## Resources

* [Releases](https://github.com/dgcloud/alfresco-bulk-export/releases)
* [Companion Bulk Import 4.0.0](https://github.com/dgcloud/alfresco-bulk-import/releases/tag/4.0.0)
* Upstream import wiki (concepts): [pmonks/alfresco-bulk-import wiki](https://github.com/pmonks/alfresco-bulk-import/wiki)
