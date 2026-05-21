---
name: testing-how-to-write
description: Use when writing or reviewing test structure, naming, or assertions. Do NOT use when the question is what to test (use testing-what-to-test) or why a test feels structurally wrong (use testing-smells).
---

# How to Write Tests

A good test communicates intent, isolates one behavior, and stays stable across refactoring.

---

## AAA Structure (Arrange-Act-Assert)

Every test has three parts, separated by blank lines:

```python
def test_apply_vip_discount_reduces_total():
    # Arrange — set up the scenario
    customer = Customer(tier="vip")
    order = Order(customer=customer, total=200)

    # Act — execute the behavior under test (one line)
    order.apply_discount()

    # Assert — verify the observable result
    assert order.total == 170.0
```

**Rules:**
- Act is almost always a single line. If it's more, the API may need redesign.
- One blank line between each section.
- If Arrange is longer than ~5 lines, extract a factory helper.

---

## Test Naming

Name = documentation. The test name should tell you what behavior is being verified, under what condition, and what the expected outcome is — without reading the body.

**Format:** `test_<behavior>_<condition>_<expected>`

```python
# Bad — tells you nothing
def test_order():
def test_discount_works():
def test_process():

# Good — self-documenting
def test_apply_discount_with_vip_customer_reduces_total_by_15_percent():
def test_add_item_when_stock_is_zero_raises_out_of_stock_error():
def test_calculate_tax_for_international_order_applies_vat():
```

**When the test fails**, a good name tells you immediately what broke without reading code.

---

## Single Behavior Per Test

One test, one behavior. If the test name contains "and", split it.

```python
# Bad — two behaviors
def test_add_and_remove_item():
    cart = Cart()
    cart.add(Item("book", 10))
    assert cart.total == 10      # behavior 1
    cart.remove("book")
    assert cart.total == 0       # behavior 2
```

```python
# Good — one behavior each
def test_add_item_increases_total():
    cart = Cart()
    cart.add(Item("book", 10))
    assert cart.total == 10

def test_remove_item_decreases_total():
    cart = Cart()
    cart.add(Item("book", 10))
    cart.remove("book")
    assert cart.total == 0
```

Multiple `assert` statements are acceptable when they all verify the same behavior:

```python
def test_confirmed_order_sets_status_and_timestamp():
    order = Order(items=[Item("book", 10)])
    order.confirm()
    assert order.status == "confirmed"
    assert order.confirmed_at is not None  # both assert the same "confirmation" behavior
```

---

## Minimal Arrange

Build only what the test needs. Every extra field is noise that makes the test harder to read — and a coupling point that makes it fragile.

```python
# Bad — Customer has 6 fields; test only needs email
def test_send_welcome_email():
    customer = Customer(name="Alice", email="alice@example.com",
                        phone="555-0100", address="123 St", city="NYC", country="US")
    send_welcome(customer)
    assert email_sent_to("alice@example.com")

# Good — factory provides defaults; test overrides only what matters
def test_send_welcome_email():
    customer = make_customer(email="alice@example.com")
    send_welcome(customer)
    assert email_sent_to("alice@example.com")

def make_customer(**overrides):
    return Customer(**{"name": "Test Customer", "email": "test@example.com", **overrides})
```

**Long Arrange is a design signal.** If you need 10 lines to set up a simple behavior, the function under test has too many dependencies.

---

## Assertion Clarity

Assert the specific value, not just "something happened":

```python
# Bad — asserts existence, not value
assert result is not None
assert len(items) > 0

# Good — asserts the exact contract
assert result == Invoice(total=270.0, currency="USD")
assert len(items) == 3
```

One exception: when testing error paths, assert the exception type and message:

```python
def test_add_item_raises_when_stock_is_zero():
    cart = Cart()
    with pytest.raises(OutOfStockError, match="book"):
        cart.add(Item("book", 10), stock=0)
```

---

## Quick Reference

| Principle | Rule |
|-----------|------|
| Structure | AAA with blank lines between sections |
| Naming | `test_<behavior>_<condition>_<expected>` |
| Size | One behavior per test; split on "and" |
| Arrange | Only what the test needs; use factory helpers |
| Assert | Specific values; avoid `is not None` / `> 0` |
