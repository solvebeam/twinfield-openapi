# Twinfield REST API (OpenAPI)

[![Sync](https://img.shields.io/github/actions/workflow/status/solvebeam/twinfield-openapi/sync.yml?branch=main&label=sync)](https://github.com/solvebeam/twinfield-openapi/actions/workflows/sync.yml)
[![Last commit](https://img.shields.io/github/last-commit/solvebeam/twinfield-openapi)](https://github.com/solvebeam/twinfield-openapi/commits/main)
[![License](https://img.shields.io/github/license/solvebeam/twinfield-openapi)](LICENSE)

**See also:** [twinfield-wsdl](https://github.com/solvebeam/twinfield-wsdl) · [twinfield-php](https://github.com/solvebeam/twinfield-php) · [twinfield-js](https://github.com/solvebeam/twinfield-js)

The Swagger 2.0 definitions of the Twinfield REST API, as the
[Swagger UI](https://api.accounting.twinfield.com/Api/swagger/ui/index) loads them. A daily GitHub Action
([`.github/workflows/sync.yml`](.github/workflows/sync.yml)) downloads them, like the WSDL files in
[twinfield-wsdl](https://github.com/solvebeam/twinfield-wsdl).

| File | Source | Content |
|---|---|---|
| `{host}/open-v1.json` | `https://api.{host}.twinfield.com/Api/swagger/docs/open-v1` | Twinfield Public REST API Resources |
| `{host}/private.json` | `https://api.{host}.twinfield.com/Api/swagger/docs/private` | Twinfield Private REST API Resources |

The SDKs only support `open-v1`. `private` is kept to see when endpoints become public; it is internal and can
change without notice. The files of `accounting` and `accounting2` only differ in `host`.

All paths start with `/organisations/{organisationId}/companies/{companyId}`: the GUID of the organisation
(claim `twf.organisationId`) and the GUID of the company, not the company code. Twinfield returns the company
GUID with the Finder `OFF` and the `includeid` option (`OfficeSummary::$companyId` in the PHP SDK).

## Installation

```sh
composer require --dev solvebeam/twinfield-openapi
npm install --save-dev @solvebeam/twinfield-openapi
```

The files are in `vendor/solvebeam/twinfield-openapi/` and `node_modules/@solvebeam/twinfield-openapi/`. Pin a version or commit: the files change when Twinfield changes them.

## Used by

- [twinfield-php](https://github.com/solvebeam/twinfield-php), the PHP SDK for the Twinfield API
- [twinfield-js](https://github.com/solvebeam/twinfield-js), the JavaScript SDK for the Twinfield API

## License

The [MIT License](LICENSE) covers the files written by SolveBeam (README, workflows, package files). The OpenAPI definitions remain the property of Wolters Kluwer and are included for reference only.
