# AGENTS.md

`django-oscar-cch` integrates `django-oscar` with the CCH Sales Tax Office SOAP API and CCH SureTax REST API for calculating and persisting basket and shipping sales taxes.

Docs: https://django-oscar-cch.readthedocs.io

## Development Commands

Run Python commands inside Docker via `docker compose` (tests require PostgreSQL for `HStoreField`):

```bash
# Build image & sync deps
docker compose build
docker compose run --rm test uv sync --all-extras

# Full tox test matrix (see tox.ini for environments)
docker compose run --rm test uv run tox

# Filter tox to one Python version (e.g. py315)
docker compose run --rm test bash -c 'TOX_SKIP_ENV="^(?!py315-)" uv run tox'

# Run tests directly
docker compose run --rm test uv run python manage.py test oscarcch --noinput
docker compose run --rm test uv run python manage.py test oscarcch.tests.test_cch

# Coverage
docker compose run --rm test bash -c 'uv run coverage erase && uv run coverage run --source oscarcch -p manage.py test oscarcch --noinput && uv run coverage combine && uv run coverage report -m'

# Type checking & formatting (config in pyproject.toml)
docker compose run --rm test uv run mypy oscarcch/ sandbox/
docker compose run --rm test uv run ruff format .

# Build distribution
docker compose run --rm test uv build
```

Run pre-commit hooks on the host (`prek run --all-files` or `make test_precommit`).

## Architecture

### Core Components

- **Calculators**:
  - `oscarcch/calculator.py` (`CCHTaxCalculator`): CCH Sales Tax Office SOAP client (`zeep`), with retry logic and optional `pybreaker` circuit breaker. `apply_taxes()` converts basket/address models via `_build_order()`, calls CCH, and applies taxes to prices.
  - `oscarcch/suretax.py` (`SureTaxCalculator`): CCH SureTax REST client (`requests`) returning the shared `TaxationResult` types in `oscarcch/types.py`.
- **Models** (`oscarcch/models.py`): `OrderTaxation`, `LineItemTaxation`, `LineItemTaxationDetail`, `ShippingTaxation`, `ShippingTaxationDetail` (details use PostgreSQL `HStoreField`; models persist responses via `save_details()`).
- **Mixins & Order Placement**:
  - `oscarcch/mixins.py`: `CCHOrderMixin` (`is_tax_known` on `Order`), `CCHOrderLineMixin` (`basket_line` FK on `OrderLine`).
  - `oscarcch/order_creator.py`: `CCHOrderCreatorMixin` overrides `place_order()` to calculate taxes, recalculate order totals, and persist the order and `OrderTaxation` details atomically.
- **Prices** (`oscarcch/prices.py`): `monkey_patch_prices()` adds `add_tax()`, `clear_taxes()`, and `taxation_details` to Oscar's `Price` classes; defines `ShippingCharge` and `ShippingChargeComponent`.
- **Settings** (`oscarcch/settings.py`): required STO settings (`CCH_WSDL`, `CCH_ENTITY`, `CCH_DIVISION`) are validated when `CCHTaxCalculator` is instantiated, not at import time.

### Integration Pattern

1. Mix `CCHOrderMixin` and `CCHOrderLineMixin` into forked Oscar `Order` and `Line` models (`sandbox/order/models.py`).
2. Mix `CCHOrderCreatorMixin` into forked `OrderCreator` (`sandbox/order/utils.py`).
3. Call `monkey_patch_prices()` early in Django startup (e.g. `AppConfig.ready()`).

### Product & Line Overrides

- Product attributes override default CCH settings: `cch_product_sku` (`CCH_PRODUCT_SKU`), `cch_product_group` (`CCH_PRODUCT_GROUP`), `cch_product_item` (`CCH_PRODUCT_ITEM`).
- Basket lines can override the quantity sent to CCH via `cch_quantity`.

### Sandbox

`sandbox/` is a minimal Oscar test project using a local WSDL at `sandbox/wsdl/cch.xml` and PostgreSQL.
