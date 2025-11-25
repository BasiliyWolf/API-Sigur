# SIGUR API Client for PHP

![PHP](https://img.shields.io/badge/php-%3E%3D7.4-8892BF.svg)
![License](https://img.shields.io/badge/license-MIT-blue.svg)

A modern PHP client for the **SIGUR Public REST API** (v1.6.7.60).

## Installation

```bash
composer require basiliy-wolf/sigur-api-client
```

## Features
- Employees, cards, access rules
- Events (raw & parsed)
- Guests, QR codes
- Batch operations
- Token auto-refresh

## Quick Start

```php
use SigurApi\SigurApiClient;

$client = new SigurApiClient('http://example:9500', 'user', 'pass');
$client->testConnection();
```

## License
MIT License
