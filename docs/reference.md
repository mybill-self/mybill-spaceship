# Spaceship integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: domain registrar
- Slug: `spaceship`
- Class: `Modules\DomainProviders\Spaceship\SpaceshipRegistrar`
- Installed path: `modules/domain_providers/spaceship/SpaceshipRegistrar.php`

## Capabilities reported to MyBill

- `availability` — check domain availability
- `register` — register domains
- `transfer` — transfer domains
- `renew` — renew domains
- `sync` — sync expiry and status
- `nameservers` — read and save nameservers
- `lock` — set the registrar lock
- `epp` — retrieve EPP codes
- `privacy` — toggle WHOIS privacy

## Settings

- `api_key` (password), required — API Key. Spaceship → API Manager → New API key.
- `api_secret` (password), required — API Secret. Give the key domains, contacts and async-operations scopes.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.
