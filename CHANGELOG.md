1.6.2-SNAPSHOT (WIP)
==================

New functionality:
* [OLMIS-8447](https://openlmis.atlassian.net/browse/OLMIS-8447): Added the "Requisition code" label (report.header.requisitionCode) for the requisition code in the requisition print header. Without it the printed requisition shows the code with an empty label.

1.6.1 / 2026-10-16
==================

Bug fixes:
* [OLMIS-8405](https://openlmis.atlassian.net/browse/OLMIS-8405): A service whose health check fails stays registered in Consul. Consul no longer removes it after 10 minutes in the critical state. The service registers only once, at startup, so after a removal nginx answered HTTP 502 for it until the container was restarted, even when the service itself had recovered. The health check keeps running and still reports the critical state.
* [OLMIS-8404](https://openlmis.atlassian.net/browse/OLMIS-8404): Fixed report translations typed in the Transifex editor printing garbled. Transifex exports them as raw UTF-8, which Java 8 read as ISO-8859-1, so the requisition print showed seven French statuses (such as "LibÃ©rÃ©e" for "Libérée") and the Spanish and Portuguese "In approval" garbled. The shipped bundles and the deployment override directory are read as UTF-8, and a file that is not valid UTF-8 as ISO-8859-1.

1.6.0 / 2026-09-28
==================

Improvements:
* [OLMIS-8224](https://openlmis.atlassian.net/browse/OLMIS-8224): Report translations and customizable global header.
  * Report translation bundle sourced from Transifex (openlmis-report.report-translations resource) and merged with an optional deployment-specific bundle mounted under /config/reports/resourceBundles. Separator style stays localizable.
  * Translation bundles are resolved without the JVM default-locale fallback - a locale with no translation file now deterministically falls back to the English base bundle.
  * Merged translation bundles and the compiled global header template are cached for the service lifetime, so a change under /config/reports needs the configuration image rebuilt and the service restarted.
  * The service logs, per locale, which deployment translation override keys were applied and how many were discarded for repeating the English source.
  * The Periodic Stock On Hand Summary, Facility Assignment Configuration Errors, Pick Pack List and CCE Alert History reports read their labels from the translation bundle. They carried the English text in the template itself, so they printed in English whatever locale was asked for. Adds `report.column.closingStock`, `report.title.pickPackList` and `report.title.cceAlertHistory`; the other 40 labels reuse keys that already existed.
  * The CCE Alert History header block (`Equipment`, `Facility`, `Program`, `Generated on`) reads from the bundle as well. Its title and columns were already translated, but these four stayed English in every locale. The four rows also move down with the title instead of being printed over it: in French, Spanish and Portuguese the title wraps onto two lines and used to overlap the first two rows.
  * The Periodic Stock On Hand Summary page footer reads from the bundle. It built its text as `"Page " + n + " of " + total`, so it printed English on all 336 pages in every locale while the rest of that report was translated; it now uses `report.controls.pageOfPages` like the Stock On Hand report does.
  * Translated labels wrap instead of being cut off. The label fields were sized for English and there is no spare width on the page, so they now grow downwards; the Stock On Hand column headers lost characters in French, Spanish and Portuguese.
  * Multi-dimensional arrays are accepted by the report deserialization allowlist. A crosstab stores its cells as JRCrosstabCell[][], and the one-dimensional "[L" patterns do not match "[[L", so compiled crosstab reports were rejected as invalid.
* [OLMIS-8176](https://openlmis.atlassian.net/browse/OLMIS-8176): Added the Pack Size report translations (report.column.packSize, report.header.packSize) used by the new Pack Size column in the stock reports.
* [OLMIS-8280](https://openlmis.atlassian.net/browse/OLMIS-8280) Migrated the SonarCloud analysis to Java 21 by running it through the SonarQube scan action instead of the Gradle plugin, and removed the now-unused Gradle sonar plugin and configuration.
* [OLMIS-8280](https://openlmis.atlassian.net/browse/OLMIS-8280) Removed the axios dependency from the Consul registration script, replacing it with the native Node `http` client (no more axios security advisories to track).
* Stabilized consul registration and health checks
* [ODRC-24](https://openlmis.atlassian.net/browse/ODRC-24) Global header and translations implemented for reports
* [OLMIS-8231](https://openlmis.atlassian.net/browse/OLMIS-8231): Preserve Jasper template parameters order as declared in the .jrxml file.
* [OLMIS-8235](https://openlmis.atlassian.net/browse/OLMIS-8235): Add override query parameter to Jasper template upload to safely replace an existing template.
* Enabled JaCoCo offline instrumentation so coverage of classes exercised through PowerMock (`@PrepareForTest` / `whenNew` / `spy`) is recorded; these were previously reported as near-zero because PowerMock's classloader bypasses the on-the-fly agent.
* [ODRC-130](https://openlmis.atlassian.net/browse/ODRC-130): Native reports changes and report translations updates.
* [MW-1471](https://openlmis.atlassian.net/browse/MW-1471): Exposed the Prometheus metrics endpoint at `/actuator/prometheus`.

Security:
* [OLMIS-8224](https://openlmis.atlassian.net/browse/OLMIS-8224): Restricted `POST /api/reports/generate` to service-level tokens (the trusted client).

Bugs:
* [OLMIS-8235](https://openlmis.atlassian.net/browse/OLMIS-8235): Fix template override wiping parameter API metadata (selectExpression, selectMethod etc.)
* [OLMIS-8235](https://openlmis.atlassian.net/browse/OLMIS-8235): Fix HTTP 500 when re-uploading (override=true) a template whose parameters carry dependencies - dependency rows were written with a null parameterId; parameters and their dependencies are now reconciled in place with the parameter id preserved.
* [OLMIS-8187](https://openlmis.atlassian.net/browse/OLMIS-8187): Fix duplicate rows in Periodic SOH report - remove SELECT DISTINCT that was hiding identical legitimate movements
* [OLMIS-8224](https://openlmis.atlassian.net/browse/OLMIS-8224): Fix the Periodic Stock On Hand Summary header printing the literal `null` for Facility when no facility is selected. Program and Product already fell back to "All"; Facility printed the raw parameter. All three now read the fallback from `report.header.value.all` instead of a hard-coded English literal.
* [OLMIS-8223](https://openlmis.atlassian.net/browse/OLMIS-8223): Fixed apostrophes in messages.
* [OLMIS-8347](https://openlmis.atlassian.net/browse/OLMIS-8347): Fix the Pick Pack List showing only the products that were ordered and shipped as the very same orderable, leaving the report empty or almost empty whenever a trade item was picked against a commodity type order line. The UNION branch meant to map a shipped trade item onto its ordered commodity type still required `order_li.orderableid = shipment_li.orderableid`, never traversed `trade_item_classifications`, and applied an uncorrelated dispensable-attribute filter that matched everything. The branch now maps trade item to commodity type through the classification system and disambiguates candidates by dispensable attributes, so pack sizes such as Pentavalent (1 dose) and (10 dose) stay on their own order lines. The direct-match branch no longer requires the order line and the draft line to carry the same orderable version, so a product edited between requisition and packing stays on the report, and the dispensable-attribute comparison is case-insensitive like `Dispensable.equals` in referencedata. The UNION structure introduced for performance in OLMIS-8000 is kept.

New functionality:
* [MW-1449](https://openlmis.atlassian.net/browse/MW-1449): Added Superset guest token endpoint for embedded dashboards. Dashboard reports now carry an optional `embeddedUuid` column referencing a Superset embedded dashboard. The new `/api/reports/superset/guest-token` endpoint exchanges an OpenLMIS user for a short-lived Superset guest token, gated by the `REPORTS_VIEW` right and a lookup against the dashboard's `embeddedUuid`.

1.5.0 / 2025-11-27
==================

Changes:
* Upgrade PostgreSQL JDBC driver to 42.6.2 for PostgreSQL 14 compatibility

1.4.0 / 2025-03-31
=================

Improvements:
* [OLMIS-8075](https://openlmis.atlassian.net/browse/OLMIS-8075): Support XLSX report generation
* [OLMIS-8099](https://openlmis.atlassian.net/browse/OLMIS-8099): Move Superset reports to dashboard_reports table
* Minor coverage updates and code analysis improvements.

New reports:
* [OLMIS-8058](https://openlmis.atlassian.net/browse/OLMIS-8058): Point in time SOH summary report
* [OLMIS-8059](https://openlmis.atlassian.net/browse/OLMIS-8059): Periodic SOH summary report

1.3.0 / 2025.01.15
=================

Improvements:
* Upgrade javers version to 5.13.2
* Jasper Templates have now `categoryid` field, which allows grouping them

New functionality:
* [SELV3-752](https://openlmis.atlassian.net/browse/SELV3-752): Dashboard Reports Definition
  * Allows permitted users to add, manage and view Dashboard reports (currently PowerBI and Superset)
  * Both Dashboard and Jasper Reports are grouped now by Report Categories
  * Requires rights, which were added in the [referencedata service 15.2.9](https://github.com/OpenLMIS/openlmis-referencedata/tree/rel-15.2.9)
      * `/api/reports/dashboardReports`
        * `GET /{id}`, `GET`, `GET /availableReports`, `DELETE /{id}`, `POST`, `PUT /{id}`
      * `/api/reports/reportCategories`
        * `GET /{id}`, `GET`, `POST`, `PUT /{id}`, `DELETE`

1.2.3 / 2024-10-31
=================
Improvements:
* [OLMIS-8000](https://openlmis.atlassian.net/browse/OLMIS-8000): Improve Pick Pack report performance
* [OIS-48](https://openlmis.atlassian.net/browse/OIS-48): Update service base images to versions without known vulnerabilities

1.2.2 / 2022-04-21
=================

Breaking changes:
* [OLMIS-7472](https://openlmis.atlassian.net/browse/OLMIS-7472): Upgrade postgres to v12

Improvements:
* [OLMIS-7568](https://openlmis.atlassian.net/browse/OLMIS-7568): Use openlmis/dev:7 and openlmis/service-base:6.1

1.2.1 / 2020-07-08
=================

Bugs:
* [OLMIS-6887](https://openlmis.atlassian.net/browse/OLMIS-6887): Fixed a problem with subsequent jasper reports generation

1.2.0 / 2020-04-14
==================

New functionality added in a backwards-compatible manner:
* [OLMIS-6760](https://openlmis.atlassian.net/browse/OLMIS-6760): Update Spring Boot version to 2.x:
  * Spring Boot version is 2.2.2.
  * Flyway is at 6.0.8, new mechanism for loading Spring Security for OAuth2 (matching Spring Boot version), new versions for REST Assured, RAML tester, RAML parser, PowerMock, Mockito (so tests will pass) and Java callback mechanism has changed to a general handle() method.
  * Spring application properties for Flyway have changed.
  * Re-implement generation of Jasper reports (PDF, CSV, XLS, HTML).
  * Fix repository method signatures (findOne is now findById, etc.); additionally they return Optional.
  * Fix unit tests.
  * Fix integration tests.
  * API definitions require "Keep-Alive" header for web integration tests.

1.1.4 / 2019-10-17
=================

Improvements:
* [OLMIS-4128](https://openlmis.atlassian.net/browse/OLMIS-4128): Change maximum page size to max integer.
* [OLMIS-6129](https://openlmis.atlassian.net/browse/OLMIS-6129): Added package-lock.json file.
* [OLMIS-6494](https://openlmis.atlassian.net/browse/OLMIS-6494): Updated Pick Pack report to display the correct version of an orderable.
* [OLMIS-6564](https://openlmis.atlassian.net/browse/OLMIS-6564): Changed wiremock dependency configuration to avoid issue with HTTP response compression.

1.1.3 / 2019-05-27
==================

Improvements:
* [OLMIS-4531](https://openlmis.atlassian.net/browse/OLMIS-4531): Added compressing HTTP POST responses.

1.1.2 / 2018-12-12
==================

Improvements:
* [OLMIS-4940](https://openlmis.atlassian.net/browse/OLMIS-4940): Ensured that the microservice gets system time zone from configuration settings on startup.
* [OLMIS-4295](https://openlmis.atlassian.net/browse/OLMIS-4295): Updated checkstyle to use newest google style.
* [OLMIS-4942](https://openlmis.atlassian.net/browse/OLMIS-4942): Added currency, number and date settings to application properties.

1.1.1 / 2018-08-16
==================

Improvements:
* [OLMIS-4649](https://openlmis.atlassian.net/browse/OLMIS-4649): Added Jenkinsfile
* [OLMIS-4459](https://openlmis.atlassian.net/browse/OLMIS-4459): Pick Pack List no longer displays values in a separate line if there's no lot defined

Bugs:
* [OLMIS-4815](https://openlmis.atlassian.net/browse/OLMIS-4815): Fixed lack of update on Facility Assignment Configuration Errors report
* [OLMIS-3289](https://openlmis.atlassian.net/browse/OLMIS-3289): Fixed Null values in the Facility Assignment Report columns

1.1.0 / 2018-04-24
==================

New functionality added in a backwards-compatible manner::
* [OLMIS-239](https://openlmis.atlassian.net/browse/OLMIS-239): Add possibility to generate Pick Pack List report
* [OLMIS-4197](https://openlmis.atlassian.net/browse/OLMIS-4197): Add possibility to generate CCE alert history report 

Bug fixes added in a backwards-compatible manner::
* [OLMIS-3778](https://openlmis.atlassian.net/browse/OLMIS-3778): Fixed service checks the rights of a wrong user

1.0.0 / 2017-09-01
==================

* Released openlmis-report 1.0.0 as part of openlmis-ref-distro 3.2.1.
  * This was the first stable release of openlmis-report.
