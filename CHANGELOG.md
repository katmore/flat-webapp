# PHP 7.4 changes

## Lock nikic/php-parser 5.9.0 in the test tools

The test-tool lock (`tests/docker/composer.lock`) moves nikic/php-parser (a PHPUnit dependency) from 4.19.5 to 5.9.0, the newest release PHP 7.4.33 allows. Only that package changes. 67 tests and 203 assertions pass, and the server log has no PHP message. With this, the application lock and the test-tool lock are at the newest releases PHP 7.4 allows; the four advisories on aws/aws-sdk-php and mongodb/mongodb need PHP 8.1 (see flat's php-7.4 notes/DEPENDENCY-ALERTS.md).

## Lock mongodb/mongodb 1.20.0

The application lock moves mongodb/mongodb from 1.16.1 to 1.20.0, the newest release PHP 7.4.33 allows. It drops two packages it no longer needs (jean85/pretty-package-versions, symfony/polyfill-php73) and adds psr/log 1.1.4. 67 tests and 203 assertions pass, and the server log has no PHP message.

## Lock phpstan/phpdoc-parser 2.4.2

The application lock moves phpstan/phpdoc-parser (used by jms/serializer) from 1.33.0 to 2.4.2, the newest release PHP 7.4.33 allows. Only that package changes. 67 tests and 203 assertions pass, and the server log has no PHP message.

## Lock jms/serializer 3.32.9

The application lock moves jms/serializer from 3.29.1 to 3.32.9, the newest release PHP 7.4.33 allows. Only that package changes. 67 tests and 203 assertions pass, and the server log has no PHP message.

## Lock doctrine/deprecations 1.2.0

The application lock moves doctrine/deprecations from 1.1.6 to 1.2.0, the newest release PHP 7.4.33 allows. Only that package changes. 67 tests and 203 assertions pass, and the server log has no PHP message.

## Lock flat v1.74.0

The application lock moves from flat v1.73.2 to the published release v1.74.0 (2812136); the constraint is now
1.74.* and the `php` requirement `>=7.4.0`, as flat's. Only flat changes in the lock (the content hash aside).
`DependencyLockTest` expects a 1.74.x framework. 67 tests and 203 assertions pass with PHP 7.4.33, and the server
log has no PHP message.

## Tooling: the Composer image rebuild of 2026-11-27

The `composer:2.11` pin moves to the rebuild of 2026-11-27 (`sha256:5b2137f1...`): still Composer 2.11.3, on updated
base layers. It is used by `docker/compose.yml` (`docker/bin/serve`) and the test image build. The application code
and locks are unchanged. 67 tests and 203 assertions pass.

## PHP 7.4.33 test and development images

The web image is `php:7.4-apache` and the test image `php:7.4-cli`, both pinned by digest to the final 7.4.33
builds (`sha256:c9d7e608...` and `sha256:620a6b9f...`). The Composer platform pin is 7.4.33 in `composer.json` and
`tests/docker/composer.json`; both locks are refreshed (content hash and platform only, no package moved).
`README.md`, `AGENTS.md` and the script comments name PHP 7.4. The application code is unchanged. 67 tests and
203 assertions pass, and the server log has no PHP message. The application still locks flat v1.73.2; it moves
to the published 7.4 release once there is one.

# PHP 7.3 changes

## Lock flat v1.73.2

The application lock moves from flat v1.73.1 to the published release v1.73.2 (673df9f); the constraint stays
1.73.*. Only flat changes in the lock. flat v1.73.2 brings updated Markdown and JavaScript minifier libraries and a
Markdown converter that escapes raw HTML by default. 67 tests and 203 assertions pass with PHP 7.3.33.

## Tooling: Composer 2.11.3

The `composer:2.11` image (used by `docker/bin/serve` and the test image build) is pinned to the build of
2026-11-25, Composer 2.11.3 (was 2.11.2). The `php:7.3-apache` and `php:7.3-cli` pins are already the final
7.3 builds. 67 tests and 203 assertions pass.

## Lock symfony/yaml 5.4.57

The application lock moves symfony/yaml from v5.4.56 to v5.4.57, a patch release of 2026-11-25 and the only
package with a newer release that PHP 7.3.33 allows. Only that package changes. 67 tests and 203 assertions pass.

## Lock flat v1.73.1

The application lock moves from flat v1.73.0 to the published release v1.73.1 (3518235); the
constraint stays 1.73.*. Only flat changes in the lock. 67 tests and 203 assertions pass with PHP
7.3.33.

## Lock application dependencies (finding 8)

Require flat 1.73.* and track the application lock, currently v1.73.0 at 8bee551. The test runner
reconciles existing installs and verifies the installed release against the lock. Apache workers
use the configured development UID/GID. Source downloads are selectable when archives are
unavailable; test images omit downloaded Git histories. PHP remains 7.3.33.

## Check native and structured error logs (finding 5)

Reject PHP warnings, notices, deprecations, catchable/recoverable fatals and application JSON
error records, including truncated records. Tests verify the log command's exit status and run
real error handlers in isolated PHP processes, asserting their response body, status and logs.

## Observe parsed HTTP input (finding 6)

Add a test-only HTTP endpoint using the real InputTrait and php://input. Nine cases check JSON,
forms and GET input directly. The endpoint is enabled only in the test stack, with no host port.
A scratch parser returning empty input makes six new checks fail while the five existing
unsupported-method body checks still pass. No application or web entry-point code changed.

Validation: 66 tests and 196 assertions pass with PHP 7.3.33 and the strict server-log gate.

## Keep test images small with source-download fallbacks

Remove Git histories before copying test tools into the runtime image. The optional
WEBAPP_GITHUB_ARCHIVES=1 mode seeds Composer's ZIP cache from official GitHub archives for the
exact locked commits; it does not alter the lock or package versions. Application and test-tool
transport preferences are separate. The verified runtime image is about 470 MB; all 66 tests
and the strict log check pass after rebuilding it.

## Tooling: Composer 2.11 (was 2.2)

The Composer image used to install the application and the test dependencies is `composer:2.11`,
pinned by digest. Installs from the existing locks are unchanged; the 66 tests and the log check pass.

## Tooling: PHPUnit 9.6 (was 8.5)

The test lock moves to PHPUnit 9.6.39 on the PHP 7.3.33 platform (9.6 is the last line for PHP 7.3).
Two `assertRegExp` calls became `assertMatchesRegularExpression`. Same 66 tests and assertions.

## Fix: the server-log check failed when the host user is not the container user

`docker/bin/test` made its log copy with `mktemp` (mode 0600), which the test container, running as
user 1000, could not read when the host user was root (typical in CI). The check then printed "Usage"
and failed a green run. The copy is now readable, and `check-server-log.php` says "Cannot read the log
file" for an unreadable file and keeps "Usage" for a wrong argument count. A new test covers both messages.

## Dependencies: Guzzle 7.17.0 and psr7 2.13.6 in the application lock

The tracked `composer.lock` takes the two patch updates PHP 7.3.33 allows (Guzzle 7.16.5 to 7.17.0, psr7 2.13.5
to 2.13.6); the pinned flat release is unchanged. The 67 tests and the log check pass.

## PHP 8.0 runtime and flat v1.80.0

Bring the reviewed php-7.4 branch into php-8.0 before the runtime update. Apache,
the test runner and Composer platforms now use PHP 8.0.30; the application locks
the published flat v1.80.0 and follows 1.80.*. The initial dependency update
changes only the framework package. The root manifest includes the four
owner-approved advisory exceptions with apply=block; audits retain visibility.

Apache's PHP logging module name changes from php7 to php, preserving all PHP
messages. Builds verify the pinned PHP versions and development configuration.
Configuration and test-tool copies share fewer image layers. The test wrapper
reports Apache startup logs on failure, supports explicit offline operation and
handles an optional external CA build secret with current Compose/Bake.

All 67 tests pass on PHP 8.0.30, and the strict Apache log check passes. Existing
application behavior is retained; application and web source are unchanged.

## Dependencies: psr/cache 3.0.0

Update on the PHP 8.0.30 platform: psr/cache: 1.0.1 → 3.0.0.
All 67 app tests and the strict Apache log check pass after this isolated update.

## Dependencies: psr/log 3.0.2

Update on the PHP 8.0.30 platform: psr/log: 1.1.4 → 3.0.2.
All 67 app tests and the strict Apache log check pass after this isolated update.

## Dependencies: symfony/deprecation-contracts v3.0.2

Update on the PHP 8.0.30 platform: symfony/deprecation-contracts: v2.5.4 → v3.0.2.
All 67 app tests and the strict Apache log check pass after this isolated update.

## Dependencies: mtdowling/jmespath.php 2.11.0

Update on the PHP 8.0.30 platform: mtdowling/jmespath.php: 2.10.0 → 2.11.0.
All 67 app tests and the strict Apache log check pass after this isolated update.

## Dependencies: phpstan/phpdoc-parser 2.5.1

Update on the PHP 8.0.30 platform: phpstan/phpdoc-parser: 2.4.2 → 2.5.1.
All 67 app tests and the strict Apache log check pass after this isolated update.

## Tooling: deep-copy 1.14.0 on PHP 8.0

The test lock updates myclabs/deep-copy from 1.13.4 to the current PHP-8.0-compatible
1.14.0. PHPUnit remains 9.6.39; newer PHPUnit lines require PHP 8.1. Composer's
archive-fetch stage now installs in one filesystem layer as well, reducing Docker
snapshot storage without a dependency on local prebuilt images.

The rebuilt PHP 8.0.30 runner passes all 67 app tests and the strict Apache log
check with the updated tools. Both image builds retain PHP's development E_ALL
configuration and version checks.

## Tooling: PHP-Parser 5.10.0

A fresh test-tool resolution found nikic/php-parser 5.10.0 beyond the old 5.9.0
lock. Update that package alone on the PHP 8.0.30 platform and rebuild the test
runner. All 67 app tests and the strict Apache log check pass.

## Verify the PHP 8.0 application integration

The ordinary online build/test command and the offline command both pass all
67 app tests with the strict Apache log gate. All 55 application/test PHP files
parse on PHP 8.0.30 with E_ALL. The normal development-server entry point also
serves the home view, API query and CSS successfully; its test-only alias stays
unpublished. The server preserves E_ALL, error logging and generic error pages.

Fresh resolutions without locks or vendor trees reproduce both committed locks
exactly, including package source references. The application audit reports only
the four approved AWS/MongoDB advisories; the tools audit is clean. Authorize.Net
2 and Guzzle 8 are outside flat's legacy SDK constraints. Patched YAML 5.4.57 is
retained because the higher PHP-8.0-compatible 6.0 line has advisories; patched
higher streams require newer PHP. PHP 8.0's official Apache image supplies the
archived native runtime components. Use the current SPDX identifier
GPL-3.0-or-later for the existing GPL license option.

## Tooling: Apache 2.4.62 for the pinned PHP 8.0 base

Upgrade the official image's Apache 2.4.56 to Debian 2.4.62-1~deb11u1, pinning
apache2, apache2-bin, apache2-data and apache2-utils together. The old security
index advertises 2.4.67-1~deb11u3, but all four artifacts return HTTP 404 from
both official security mirrors. The main archive serves 2.4.62; newer packages
listed in the security pool target Debian 12/13 rather than this Debian 11 base.
Recheck that availability boundary in the next runtime/native-base update.

APT uses HTTPS and signature verification and treats any index fetch failure
as an error. An optional CA build secret reaches both web and test builds; it
is not copied into the image. The server wrapper handles the same current
Compose/Bake secret entitlement as the test wrapper. Apache configuration and
PHP development settings are verified by the build. All 67 tests and the strict
Apache log check pass after the update.
