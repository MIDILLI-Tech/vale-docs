# Testing

Vale uses **PHPUnit** for its test suite. We prioritize automated testing to ensure system stability and prevent regressions.

## Test Structure

Tests are located in the `tests/` directory and are divided into:

1. **Unit Tests**: Test individual classes (Entities, Value Objects, Services) in isolation. No database or network required.
2. **Integration Tests**: Test the interaction between multiple components, including the database and routing.
3. **Feature Tests**: End-to-end testing of specific application features.

## Running Tests

### All Tests

```bash
composer test
```

### By Test Suite

```bash
composer test:unit            # Unit tests only
composer test:integration     # Integration tests only
composer test:feature         # Feature tests only
```

### Specific Files or Groups

```bash
# Run a specific test file
vendor/bin/phpunit tests/Unit/Domain/Content/Entity/PostTest.php

# Run tests by group
vendor/bin/phpunit --group=unit
```

## Mocking

We use the built-in PHPUnit test doubles. Use `createStub()` when you only need return values with nothing to assert; use `createMock()` + `expects()` only when asserting call counts or arguments (see `AGENTS.md` test-doubles rule).

**Example**:
```php
$repo = $this->createStub(PostRepositoryInterface::class);
$repo->method('findById')->willReturn($post);
```

## E-Invoice Validation

`composer einvoice:validate` builds a set of sample invoices and passes them through the KoSIT validator — the same engine the receiving authorities use for the EN 16931 and XRechnung Schematron rules. Java 11 or newer must be installed; the validator and its rule set are downloaded to `storage/.kosit/` on the first run and reused afterwards. The reports are written to `storage/.kosit/reports/`, one file per invoice, and the command fails when any document is rejected.

The same check is available in CI as the **Validate e-invoices** workflow, which runs on demand, weekly, and on pull requests that touch the e-invoice code.

## CI/CD

Vale uses **GitHub Actions** to automatically run the test suite and static analysis on every push and pull request. See `.github/workflows/` for configuration details.

