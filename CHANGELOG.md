# Changelog

## [6.1.0] - 19-Dec-2026
### Added
- hsts-mw

## [6.0.4] - 26-Nov-2026
### Added
- default memory storage for redis

## [6.0.3] - 24-Nov-2026
### Added
- CI check

## [6.0.0] - 24-Nov-2026
### Added
- SDD

## [5.4.2] - 20-Nov-2026
### Added
- optinal parameter aws_efs region

## [5.4.1] - 30-Jul-2026
### Added
- targetPort 

## [5.4.0] - 28-Jun-2026
### Changed
- DCM change logic
- rework resource logic 

## [5.3.1] - 15-Mar-2026
### Added
- optional parameters "recreate" (delete first)

## [5.2.1] - 31-Jan-2026
### Changed
- prometheus config fix

## [5.2.0] - 30-Jan-2026
### Changed
- fix create services for sidecars

## [5.1.1] - 15-Oct-2025
### Changed
- minor fix

## [5.1.0] - 13-Oct-2025
### Added
- DCM_SELECTOR
### Changed
- fix random postion of volumes

## [5.0.0] - 16-Sep-2025
### Changed
- Universal update
### Removed
- universal_old
- libraries

## [4.0.0] - 04-Jun-2025
### Added
- depends

## [3.0.1] - 29-Apr-2025
### Changed
- bugfix

## [3.0.0] - 25-Mar-2025
### Added
- prometheus config map
### Changed
- unification traefik & universal
### Removed
- Traefik chart

## [2.4.0] - 22-Mar-2025
### Changed
- AND or OR (priority)

## [2.3.0] - 09-Mar-2025
### Changed
- pv create for aws-efs (fix dublicate)

## [2.2.0] - 08-Mar-2025
### Changed
- method node selector

## [2.1.0] - 09-Feb-2025
### Added
- hostPort option

## [2.0.1] - 07-Feb-2025
### Added
- "kind" option

## [2.0.0] - 07-Jan-2025
### Added
- Traefik-network chart
- "-" to rules 
- basic-auth middleware
### Removed
- Network configuration in Universal

## [1.5.2] - 05-Jan-2025
### Added
- Requests management

## [1.5.1] - 07-Dec-2024
### Added
- New ingress type

## [1.5.0] - 26-Oct-2024
### Added
- IPv6 in proxyProtocol Traefik

## [1.4.0] - 13-Oct-2024
### Added
- "---" in manifests 

## [1.3.0] - 07-Oct-2024
### Added
- HPA

## [1.2.1] - 02-Oct-2024
### Changed
- Deployment name (add postfix)
### Removed
- Deployment labels

## [1.2.0] - 30-Sep-2024
### Added
- ENV secret option (secretName)

## [1.1.0] - 25-Sep-2024
### Added
- README.md
### Removed
- example.yaml

## [1.0.0] - 24-Sep-2024
### Added
- Libraries

## [0.0.0] - 6-Jul-2024
### Added
- Init