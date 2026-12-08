# Changelog

All notable changes in keycloak-theme-vanilla will be documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.0.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

For Keycloak upstream changelog please see https://www.keycloak.org/docs/latest/release_notes/index.html.
Full Keycloak upstream jira issue can be shown if filtered by Fix version. For example [Keycloak jira issue for 15.0.2 version](https://issues.redhat.com/browse/KEYCLOAK-19161?jql=project%20%3D%20keycloak%20and%20fixVersion%20%3D%2015.0.2)

## [6.2.15] - 2026-12-08

### Fixed
- Serve realm logos with the correct image Content-Type

## [6.2.14] - 2026-10-30

### Fixed
- Show dynamic scopes with parameter value in the consent screen

## [6.2.13] - 2026-09-07

### Fixed
- Improved Hash Router

## [6.2.12] - 2026-09-04

### Fixed
- Security route path

## [6.2.11] - 2026-09-03

### Fixed
- Account Console routing and navigation issues 

## [6.2.10] - 2026-08-31

### Fixed
- Disable non editable multivalued fields in profile page
- Error handling in linked accounts page 
- Hide unlink action in linked accounts page if disabled

## [6.2.9] - 2026-08-28

### Fixed
- Fix ThemeConfig initialization problem when Keycloak start up

## [6.2.8] - 2026-08-26

### Fixed
- Fix error exception during user registration

## [6.2.7] - 2026-08-25

### Fixed
- Fix sporadically occurring problem while Keycloak start up

## [6.2.6] - 2026-07-22

### Fixed
- Fix problem while Keycloak start up and create realm

## [6.2.5] - 2026-07-17

### Fixed

- Hide Resources page when User-Managed Access is disabled in Realm settings

## [6.2.4] - 2026-07-07

### Fixed

- Fix problem restarting Keycloak

## [6.2.3] - 2026-06-18

### Fixed

- Notify other node for realm creation/ delete

## [6.2.2] - 2026-06-17

### Fixed

- Fix bug in Configuration initialization

## [6.2.1] - 2026-06-15

### Fixed

- Show Linkdin Identity Provider icon
- Fix bug with add/delete realm event listeners

## [6.2.0] - 2026-06-12

### Changed

- Support for Keycloak version 26.6.x

### Fixed

- Fix bug with delete realm

## [6.1.2] - 2026-05-08

### Fixed

- Bug in template.ftl

## [6.1.1] - 2026-04-30

### Fixed

- Scroll Issue in Acknowledgment Modal
- Alignmnent of Idps in login page

## [6.1.0] - 2026-04-01

### Added

- Support for cookie banner in Keycloak

## [6.0.12] - 2026-03-18

### Fixed

- Increased page size in Account Linking page

## [6.0.11] - 2026-03-16

### Fixed

- Fix in already login IdPs
- Added contacts in Applications Page

## [6.0.10] - 2026-03-11

### Fixed

- For promoted and already login IdPs list, return only enabled, Account linking only equal to false and Hide on login page equal to false

## [6.0.9] - 2026-03-10

### Fixed

- Dynamic Header Logo in Account Console

## [6.0.8] - 2026-03-05

### Fixed

- Removed Group Page
- Replaced Keycloak logo with RCIAM

## [6.0.7] - 2026-03-04

### Fixed

- Reintroduced Username in Profile Page
- Fixed Update Profile Description

## [6.0.6] - 2026-03-02

### Fixed

- Help Provider Missing

### Changed

- Default loginIdpReviewProfileTitle

## [6.0.5] - 2026-03-02

### Fixed

- Fixed inputs on Profile Page

## [6.0.4] - 2026-02-26

### Fixed

- Change review profile page [RCIAM-537](https://tts.grnet.gr/jira/browse/RCIAM-537)

## [6.0.3] - 2026-02-19

### Fixed

- Fix bug in Identity Providers selection, when user has login with promoted Identity Provider [RCIAM-532](https://tts.grnet.gr/jira/browse/RCIAM-532)

## [6.0.2] - 2026-02-19

### Fixed

- Fix bug in Identity Providers selection, when user has login with promoted Identity Provider [RCIAM-532](https://tts.grnet.gr/jira/browse/RCIAM-532)

## [6.0.1] - 2026-02-19

### Fixed

- Fix bug in Identity Providers selection, when user has login with promoted Identity Provider [RCIAM-532](https://tts.grnet.gr/jira/browse/RCIAM-532)

## [6.0.0] - 2026-02-10

### Fixed

- Support for Keycloak 26.5

## [5.10.0] - 2025-05-16

### Added

- Add Username in Otp-login

### Changed

- AngularJS as a file

## [5.9.0] - 2025-05-13

### Fixed

- Improve MFA login screen in Keycloak

## [5.8.0] - 2025-05-06

### Added

- React in Account Console
- Preffered Username in Profile Paga

## [5.7.3] - 2025-04-30

### Fixed

- Disabled Ipd Login button after first click

## [5.7.2] - 2025-04-11

### Fixed

- For createUid false, do not show uid
- Remove duplicate messages

## [5.7.1] - 2025-04-07

### Added

- Username tooltip in update user profile page

## [5.7.0] - 2025-04-02

### Added

- Unique Identifier Field add to Update Profile Login Page

## [5.6.1] - 2025-03-21

### Fixed

- Fix bug when a last login IdP is disabled or removed

## [5.6.0] - 2025-01-21

### Added

- Hide username based on configuration during first broker login
- Add message in search IdP placeholder

## [5.5.0] - 2024-12-12

### Changed

- Change update profile pages

## [5.4.0] - 2024-26-11

### Changed

- Always show search for IdPs in login page
- Fix Dublicate Idps

## [5.3.2] - 2024-11-14

### Changed

- Change ui for last login IdPs

## [5.3.1] - 2024-10-31

### Fixed

- Fix ui login problem

## [5.3.0] - 2024-10-25

Remains compatible with Keycloak 22.0.11-XXXX but requires Keycloak 22.0.11-1.11 or later to enable showing chosen IdPs.

### Added

- Show IdP logos from logoUri
- Show chosen IdPs

## [5.2.0] - 2024-06-17

### Changed

- Promoted IdPs change in WAYF

## [5.1.1] - 2024-06-13

### Changed

- Simplify WAYF IdPs search (addition)

## [5.1.0] - 2024-06-12

### Changed

- Simplify WAYF IdPs search

## [5.0.3] - 2024-05-29

### Changed

- GRNET specific 'Terms and Conditions' - Update Account

## [5.0.2] - 2024-05-17

### Changed

- Change account message username to 'User Identifier'
- Change terms and conditions before User register

## [v5.0.1] - 2023-11-03

### Fixed

- Correct baseUri in template.ftl

## [v5.0.0] - 2023-11-02

### Changed

- Support for Keycloak version 22.0.3 with Java Jakarta 17

## [v4.1.2] - 2022-09-27

### Changed

- Increased the AUP width, the WAYF listing width and removed the logo extra padding (RCIAM-1124).
- Bullets in claims (release) listing on client consent screen (RCIAM-1124).
- Various changes on elements padding in OIDC client consent screen (RCIAM-1124).
- Client terms UI enhancements, claims list bold, left padding ul, changed oauthGrantRequest text message (RCIAM-1124).

## [v4.1.1] - 2022-07-20

### Changed

- Enhanced the login page IdP listing (css changes)

## [v4.1.0] - 2022-06-02

### Changed

- Searches also for QUARKUS_HOME as an alternative for app's base path
- Stores config files under <application_server>/theme-config path

## [v4.0.2] - 2022-05-19

### Added

- Spinner while searching/filtering IdPs in WAYF

### Changed

- Bugfix RCIAM-738: Fixes duplicate entry listing in WAYF search as you type

## [v4.0.1] - 2022-05-19

### Changed

- Bugfix - In the WAYF IdP listing, if in the first resultset there is at least one hidden IdP, the search bar becomes hidden.

## [v4.0.0] - 2022-05-16

### Added

The theme now has the ability to serve static files (of any type), like a webserver. More information can be found in the README.md file.
In the WAYF page, the search fetches any matches, without respect to any special characters or upper/lower case. i.e. searching 'muller' would also match to anything with 'Müller' within

## [v3.0.1] - 2022-03-07

### Changed

- Bugfix - On account pages, the uppermost left banner icon, if larger than a certain css size, would rescale to zero size (0x0 pixels).

## [v3.0.0] - 2022-02-24

### Added

- Theme now was extended to also modify the user account management pages. It now offers the option to modify (per-realm) the footer and the logo icons.

## [v2.3.0] - 2022-02-16

### Changed

- Reassembled the header (project icon) and footer to be applied on all template-inheriting login ftl pages.
- Extended the OIDC consent screen (RCIAM-791)

## [v2.2.0] - 2022-01-10

### Changed

- Turned the theme into a hot-deployable theme.

## [v2.1.0] - 2022-01-07

### Changed

- The terms-of-use served in the terms.ftl now use an iframe to show the internal or external link configured.
- Theme config can now be partially updated from the REST endpoint. Previously, it could only be replaced.

## [v2.0.0] - 2021-12-13

### Added

- Configuration file listeners and realm listeners, which update the running instance with any configuration changes (no restart required).
- Terms of use file and realm listeners, which update the running instance with any terms of use changes (no restart required).
- Also added an admin http interface to allow admins to upload a new config and terms of use on any realm.

### Changed

- Moved all deployment-specific resources (icons) in the vanilla. Configuration specifies which ones are used.

## [v1.2.0] - 2021-11-17

### Added

- Updated configuration to enable defining a red ribbon for Demo instances

### Changed

- Refactored the internal classes (changed package names, etc)

## [v1.1.0] - 2021-11-15

### Added

- A footer is created to allow showing some teplated information
- Templated footer can now include icons, privacy policy urls, terms of use urls, contact emails, and a custom footer html snippet

## [v1.0.0] - 2021-10-18

### Added

- A configuration is created to allow loading custom project icon
- A default icon is added (GRNET icon)
