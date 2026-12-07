# Spaceship for MyBill

Modern registrar by the Namecheap group. Register, transfer, renew, nameservers, transfer lock, auth code and privacy.

This is the official Spaceship domain registrar for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Spaceship website: https://www.spaceship.com

## What it does

- Check domain availability
- Register domains
- Transfer domains
- Renew domains
- Sync expiry and status
- Read and save nameservers
- Set the registrar lock
- Retrieve EPP codes
- Toggle WHOIS privacy

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Spaceship** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Spaceship credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| API Key | password | Yes |
| API Secret | password | Yes |

- **API Key** — Spaceship → API Manager → New API key.
- **API Secret** — Give the key domains, contacts and async-operations scopes.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-spaceship/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.
