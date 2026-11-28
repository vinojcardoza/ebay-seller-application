# Contributing

Thanks for your interest in improving the eBay Seller Application. This guide explains how to set up the project, the standards every change must meet, and how to submit your work.

By taking part you agree to follow the [Code of Conduct](CODE_OF_CONDUCT.md).

---

## Reporting bugs and suggesting features

- Search the [existing issues](https://github.com/vinojcardoza/business-mvc-php/issues) first to avoid duplicates, then open a new one with the **Bug report** or **Feature request** form.
- For a bug, include the steps to reproduce it, what you expected, what happened instead, and your environment (Docker or not, PHP and MariaDB versions). Attach relevant log output (`docker compose logs php`).
- For a feature, describe the problem you want to solve before the solution you have in mind.
- **Never paste real eBay credentials, OAuth tokens, `.env` contents or customer data** into an issue, pull request or commit. If you find a security problem, don't open a public issue; report it privately as described in the [Security Policy](SECURITY.md).

---

## Development setup

1. Fork the repository and clone your fork.
2. Copy the example environment file and adjust it if needed:

    ```bash
    cp .env.example .env
    ```

3. Start the stack:

    ```bash
    docker compose up -d --build
    ```

    - App: http://localhost:8181
    - phpMyAdmin: http://localhost:8182

4. Import `business_db_structure.sql` into the database (e.g. via phpMyAdmin), then create a user:

    ```bash
    docker compose exec php php bin/set-password.php <login> [<email> [full name]]
    ```

5. Optionally run `npm install && npm run watch` to re-run the code checks each time you save a PHP file.

You only need eBay API keys (`EBAY_*` in `.env`, ideally `EBAY_ENVIRONMENT=sandbox`) if you are working on the eBay integration. The test suite fakes all eBay HTTP calls, so it never needs them.

See the [README](README.md) for deployment details, the project layout and the request flow.

---

## Workflow

1. Create a branch from `main` with a short descriptive name, e.g. `fix-order-total-rounding` or `add-supplier-search`.
2. Keep each pull request focused on one change. Unrelated refactoring belongs in its own pull request.
3. Run the full check suite before pushing (inside the `php` container or locally with PHP 8.5):

    ```bash
    composer lint   # phpcbf → phpcs → phpstan → phpunit
    ```

    All four steps must pass.

4. Write commit messages in the imperative mood with a short summary line (e.g. `Add supplier filter to purchases list`), followed by a blank line and more detail if needed.
5. Open a pull request against `main`. Explain what changed and why, how you tested it, and include screenshots for visible UI changes. Link any related issue (e.g. `Closes #12`).

---

## Coding standards

### PHP

- Target **PHP 8.5** and use native types for parameters, return values and properties.
- Follow **PSR-12** (`composer phpcs`; `composer phpcbf` fixes most problems automatically).
- Code must pass **PHPStan level 6** (`composer phpstan`). Don't add ignore rules to get around errors; fix the cause.
- Classes live under `src/` in the `App\` namespace (PSR-4).

### Doc blocks

Every class, property, constant and method you write or change — in `src/`, `config/` and `tests/`, including constructors, test methods and data providers — must have a `/** ... */` doc block:

- Start with a one-line summary of what it is or does (for tests: the behaviour being verified).
- Add `@param` / `@return` / `@throws` only when they add information the native type doesn't, such as array shapes or iterable value types (e.g. `@return iterable<string, array{string, string}>`).
- For entity properties, describe what the column means, not just its name.

If you touch existing code that has no doc blocks, add them.

### Views

- Templates in `views/` are League Plates templates. Escape output with `$this->e()`.
- **Never use the short echo tag `<?=`**; always write `<?php echo ...; ?>`.
- Each view sets its layout with `$this->layout('layout', ['title' => ..., 'breadcrumbs' => [...]])`.
- Use the existing Bootstrap 5 components and theme classes (`.card`, `.table.table-hover`, `.btn-primary`, `.badge.tint-*`, `.is-invalid` / `.invalid-feedback`) and Tabler Icons (`ti ti-*`). Check that pages work in both light and dark themes and at phone width.

### Database

- The app maps Doctrine entities onto the existing MariaDB schema (`business_db_structure.sql`). There are **no migrations**.
- Every table must have an entity, and Doctrine's schema diff against the database must stay empty.
- **Never run `orm:schema-tool:update --force`.** If a change needs a schema change, explain it in the pull request and update `business_db_structure.sql` to match.

### eBay integration

- **Never hardcode eBay credentials or tokens.** Read configuration through `EbayConfig` (`$_ENV`).
- The app only reads from eBay. Don't add calls that change listings, orders or other seller data without discussing it in an issue first.
- Code that depends on the current time takes `App\Framework\Clock\ClockInterface` so tests can freeze it.

---

## Tests

Every entity and every controller must have PHPUnit tests. When you add or change one, add or update its tests in the same pull request.

- **Location**: mirror `src/` under `tests/` with a `Test` suffix and the `Tests\` namespace — `src/Entities/Product.php` → `tests/Entities/ProductTest.php`. Mark test classes `final` and add `#[CoversClass(...)]`.
- **Entities**: cover the constructor, defaults matching the table's column defaults, every setter/getter round-trip and fluent return, and that nullable setters accept `null`. See `tests/Entities/ProductTest.php`.
- **Controllers**: test every action without a database, using a real `PlatesRender`, Nyholm `Psr17Factory` and a PHPUnit mock of `EntityManagerInterface`. Assert the status code, the `Location` header on redirects and key body content. Cover the success path and every failure path (404, 422, 409, …), and check that `persist` / `flush` / `remove` are or aren't called.
- **eBay code**: extend `Tests\Support\EbayTestCase` and fake HTTP with `Tests\Support\FakeHttpClient`. Tests must never call real eBay endpoints.
- **Data providers**: return arrays keyed by case name (not `yield`) and use `#[DataProvider('...')]`.

Run a single test with:

```bash
vendor/bin/phpunit --filter testName tests
```

---

## Pull request checklist

- [ ] `composer lint` passes
- [ ] New or changed entities and controllers have tests
- [ ] Doc blocks on everything added or changed
- [ ] No `<?=` in views; output escaped with `$this->e()`
- [ ] No credentials, tokens, `.env` contents or customer data committed
- [ ] No schema changes without updating `business_db_structure.sql` and explaining why
- [ ] README updated if setup, configuration or behaviour changed

---

## License

By contributing, you agree that your contributions will be licensed under the project's [MIT License](LICENSE).
