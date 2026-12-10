# Programmeren - WordPress Plugin Audit Harness

> **Portfoliostatus:** actief ondersteunend · WordPress plugin-audit en release-evidence · geen clientcase

Centrale auditomgeving voor WordPress-plugins. De repository levert gecontroleerd bewijs; `wordpressqualityarchitect` blijft eigenaar van de inhoudelijke beoordeling.

**Developer profile:** [Andrew Baeten](https://github.com/Yolol100) · [GitHub project index](https://github.com/Yolol100?tab=repositories)

## What it demonstrates

| Area | Implementation |
| --- | --- |
| WordPress QA | Syntax, coding standards, Plugin Check and controlled runtime validation |
| Security | Gitleaks, Semgrep CE, Trivy and dependency auditing |
| Supply chain | CycloneDX SBOM, SHA-256 provenance and pinned tooling |
| GitHub Actions | actionlint, zizmor and immutable workflow evidence |
| Reproducibility | Fixed profiles, receipts, artifacts and repository-native validation |
| Safety | Read-only target handling and runtime state kept off the default branch |

## Kern

De generieke `base`-audit voert waar toepasbaar uit:

- PHP syntaxcontrole;
- WordPress Coding Standards;
- PHPCompatibilityWP en PHPStan voor WordPress;
- Composer- en npm-audits wanneer lockfiles aanwezig zijn;
- Gitleaks, Semgrep CE en Trivy;
- een gevalideerde CycloneDX-SBOM met SHA-256-fingerprint als dependency/provenance-evidence;
- actionlint en zizmor voor GitHub Actions;
- WordPress Plugin Check;
- een gecontroleerde WordPress-runtime via `wp-env` wanneer runtime is aangezet;
- immutable target-provenance, logs en artifacts.

De centrale tooling is gepind en werkt zonder apart account, API-key of MCP-server.

## WordPress theme + plugin als releasepaar testen (Docker/MySQL)

Voor een geautoriseerde **private projectrepository** is er een optionele herbruikbare GitHub Actions-workflow: `.github/workflows/wordpress-release-pair.yml`. Deze test beide installatie-ZIP's in dezelfde echte WordPress/MariaDB-omgeving, met optionele herhaalde pluginupgrade en WordPress Plugin Check. De bestaande algemene plugin-audit en de gespecialiseerde Designchecker/SEO Checker blijven hun eigen taken uitvoeren.

De klant-ZIP's worden uitsluitend als artifact aangeleverd in de **private aanroepende workflow**; er komen geen klantbestanden, reviews, database-export of testresultaten op de publieke hoofdbranch. Volledige instructies en acceptatiegrenzen: [Release-pair QA](docs/RELEASE-PAIR-QA.md).

## Accountloze WordPress Playground-route

Voor snelle lokale of CI-smokes zonder Docker/MySQL is een aparte, opt-in WordPress Playground helper beschikbaar:

```bash
bash script/playground ./pad/naar/plugin
```

Standaard gebruikt deze helper `@wp-playground/cli@3.1.53`, WordPress `latest`, PHP `8.3` en poort `9400`. Deze waarden zijn overschrijfbaar met `PLAYGROUND_VERSION`, `WORDPRESS_VERSION`, `PHP_VERSION` en `PORT`.

Voor een reproduceerbare beginsituatie mag optioneel een vooraf beoordeelde lokale WordPress Playground Blueprint worden meegegeven. De helper accepteert een lokale JSON, ZIP-bundle of directory:

```bash
BLUEPRINT=./blueprint.json bash script/playground ./pad/naar/plugin
```

De generieke helper weigert bewust `http://`- en `https://`-Blueprints en geeft nooit automatisch `--blueprint-may-read-adjacent-files` mee. Daarmee blijft externe acquisitie en ruimere lokale bestandstoegang buiten de generieke auditroute. Een Blueprint is configuratie van de geïsoleerde Playground-runtime en wordt nooit projectwaarheid of een tweede auditprofiel.

Deze route vervangt `wp-env` niet. Gebruik Playground voor snelle, geïsoleerde compatibiliteits- en mounts-smokes; gebruik `wp-env` wanneer Docker/MySQL-/hostingpariteit of de bestaande generieke auditruntime nodig is. De helper draait geen willekeurige target-scripts en maakt geen productieclaim.

Query Monitor kan in een concrete lokale/staging WordPress-runtime als tijdelijke diagnostische plugin worden gebruikt wanneer runtime-inspectie nodig is, maar wordt bewust niet als generieke base-plugin geïnstalleerd. Product- of target-specifieke plugins blijven profiel- of staging-gebonden.

## Onderhoud en bijdragen

De repository gebruikt een kleine set vaste conventies:

- Dependabot controleert maandelijks alleen GitHub Actions. De gepinde Composer-audittooling blijft bewust buiten automatische updates omdat wijzigingen samen met de vaste dependency-hash en regressietests moeten worden gevalideerd.
- Pull requests en issues vragen expliciet om scope, bewijs, verificatie en waar relevant rollbackinformatie.
- Eenvoudige entrypoints verbergen interne paden zonder een tweede auditimplementatie te maken.

Gebruik lokaal of in een geschikte repositoryruntime:

```bash
bash script/validate
bash script/audit
bash script/package
```

`script/validate` voert naast contract- en profielvalidatie ook een netwerkloze gedragsregressie van `script/playground` uit met testdoubles. Daarmee worden de standaardargumenten, lokale Blueprint-route en fail-closed grenzen zonder echte npm-download getest.

`script/audit` is een dunne wrapper rond de bestaande statische audit en verwacht dezelfde gevalideerde environment, tooling en profile-resolution evidence als de workflow. Voor normale audits blijft **Full WordPress Plugin Audit** de voorkeursroute.

`script/package` maakt een Git-archive van de huidige commit en schrijft daarnaast een SHA-256-checksum. Standaard komt dit in `dist/`; zet `OUTPUT_DIR` wanneer een andere tijdelijke uitvoermap nodig is.

GitHub Dependency Review is onderzocht maar niet geactiveerd zolang **Dependency Graph** voor deze repository uitstaat. De workflow wordt bewust niet als `continue-on-error` toegevoegd, omdat dat een schijn-gate zou opleveren. Zodra Dependency Graph is ingeschakeld, kan de gepinde Dependency Review-workflow veilig als aparte PR-gate worden toegevoegd.

## Profielrouting

`.audit/profiles/index.json` is de profielregistry. Op dit moment is alleen het generieke `base`-profiel actief en zijn er geen product-specifieke bindings. Daardoor valt iedere plugin veilig terug op dezelfde basiscontrole.

De resolver en validator blijven aanwezig zodat later alleen bij een expliciete, geteste noodzaak een gespecialiseerd profiel kan worden toegevoegd. Onbekende plugins mogen nooit automatisch gespecialiseerde services of runtimecode activeren.

```text
.audit/profiles/
  index.json
  base.json
```

## Starten

### Handmatig in GitHub

Gebruik **Actions -> Full WordPress Plugin Audit -> Run workflow** en vul minimaal `target_repo` in als `owner/repository`.

### Via ChatGPT / GitHub-connector

Concrete auditrequest-state hoort niet op `main`. Voor een connector-gestuurde audit wordt vanaf de actuele `main` een unieke tijdelijke `runtime/**`-branch gemaakt. Alleen op die branch mag `.audit/request.json` met de concrete requestvelden worden geschreven. De workflow luistert op dat pad uitsluitend binnen `runtime/**`.

Na readback van request + commit kan de run aan die request worden gekoppeld. Zodra het vereiste runbewijs veilig is vastgelegd, kan de tijdelijke runtimebranch worden verwijderd. De default branch blijft daardoor generieke capability zonder klant-, target- of runstate.

Voorbeeld van de tijdelijke requestinhoud:

```json
{
  "request_id": "run-unique-id",
  "target_repo": "owner/plugin-repository",
  "target_ref": "main",
  "target_path": ".",
  "run_runtime": true,
  "php_version": "8.3"
}
```

De machineleesbare route- en veiligheidsafspraken staan in `.audit/contract.json`.

## Veiligheidsgrenzen

- Het doelproject wordt read-only behandeld.
- De workflow heeft standaard alleen `contents: read`.
- Private targets worden geweigerd zolang deze harness publiek is.
- Concrete auditrequest-state is verboden op `main`; file-backed requests zijn alleen toegestaan op een tijdelijke `runtime/**`-branch.
- Credentials horen niet in artifacts.
- Willekeurige Composer-scripts of plugins uit het doelproject worden niet door de statische audit geïnstalleerd.
- Runtime draait alleen wanneer `run_runtime=true` is gekozen.
- Scannerhits zijn kandidaat-findings; pas specialistische validatie maakt er een bevestigde bevinding van.
- De CycloneDX-SBOM is inventaris/provenance-evidence en bewijst op zichzelf geen dependencyveiligheid, licentiecompliance of exploitability.
- De Playground-helper accepteert geen remote Blueprint-URL en verruimt geen Blueprint-bestandstoegang; een ruimere Blueprint-run vereist een afzonderlijke, expliciet beoordeelde route buiten de generieke helper.

## Receipt-provenance

`result-receipt.json` en `evidence-index.json` bewaren de commit van de geaudite audit-run en daarnaast afzonderlijk de commit van de vertrouwde `main`-code die de receipt bouwde. Deze twee commits mogen verschillen; geen van beide vervangt target-commit- of artifact-hashes.

## Externe kenniscontext

De gedeelde YouTube-Library-corpus kan door de Webactueel-controller en `wordpressqualityarchitect` worden geraadpleegd voor discovery en hypothesevorming. De audit-harness zelf neemt geen transcriptshards op, telt video-inhoud niet als auditbewijs en slaat geen Library-/projectwaarheid op `main` op. Veranderlijke WordPress-, WooCommerce-, security- en API-claims blijven gebonden aan actuele primaire documentatie en werkelijk runtimebewijs.

## Bewijsgrens

Een groene run bewijst alleen de werkelijk uitgevoerde statische en controlled-runtime checks. Het is geen bewijs voor staging, productie, een volledige browser/device-matrix of menselijke toegankelijkheidstests.

## Self-test en contract

`.audit/fixtures/programmeren-audit-fixture` is de minimale veilige fixture. `Toolkit Contract` valideert de audittooling, profielrouting, immutable target-provenance, verplichte SBOM-evidence, onderhoudsconventies en de regel dat concrete request-state niet op de default branch staat.

<!-- Documentation-only CI verification. Temporary test change; do not merge. -->
