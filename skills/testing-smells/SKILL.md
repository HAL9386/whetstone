---
name: testing-smells
description: Use when reviewing tests that feel wrong but you can't name the problem — systematic checklist of 8 test smells with before/after examples. Do NOT use when you already know the smell and need a fix strategy.
---

# Test Smells

A test smell signals that a test has a structural problem. Like code smells, they don't always mean a bug — but they suggest the test will become a liability: brittle, unreadable, or misleading.

---

## 1. Overspecified Test

**Signal:** A behavior-preserving refactoring breaks the test. The assertion encodes an implementation choice (how the result is computed) rather than the result itself.

```python
# BEFORE — test encodes 5 fields of the response; only status matters here
def test_vip_discount():
    customer = Customer(is_vip=True)
    order = Order(customer=customer, total=200)
    result = order.apply_discount()
    assert result.status == "applied"
    assert result.rate == 0.15
    assert result.original_total == 200
    assert result.discounted_total == 170.0
    assert result.label == "VIP"  # implementation detail masquerading as public state
```

```python
# AFTER — test asserts the one outcome it actually cares about
def test_vip_discount_reduces_total():
    customer = Customer(is_vip=True)
    order = Order(customer=customer, total=200)
    order.apply_discount()
    assert order.total == 170.0
```

**Fix:** Replace assertions on internal state with assertions on observable output.

---

## 2. Fragile Test

**Signal:** Tests break when you change unrelated code.

```python
# BEFORE — test breaks if User gets a new required field
def test_process_order():
    user = User(name="Alice", email="a@b.com", phone="123",
                address="...", city="...", zip="...")  # knows too much about User
    order = Order(user=user, items=[Item("book", 20)])
    result = process_order(order)
    assert result.status == "confirmed"
```

```python
# AFTER — use a factory/builder or minimal construction
def test_process_order_confirms_valid_order():
    order = Order(user=make_user(), items=[Item("book", 20)])
    result = process_order(order)
    assert result.status == "confirmed"

def make_user(**overrides):
    defaults = {"name": "Alice", "email": "a@b.com"}
    return User(**{**defaults, **overrides})
```

**Fix:** Introduce a factory helper. Arrange only what the test actually needs.

---

## 3. Obscure Test

**Signal:** You can't tell what the test is verifying without reading every line.

```python
# BEFORE — what is this testing?
def test_order():
    o = Order()
    o.add(Item("x", 10))
    o.add(Item("y", 20))
    o.promo = "SUMMER"
    o.finalize()
    assert o.t == 27.0
```

```python
# AFTER — intent is clear
def test_summer_promo_applies_10_percent_discount():
    order = Order()
    order.add(Item("book", 10))
    order.add(Item("pen", 20))
    order.apply_promo("SUMMER")

    result = order.finalize()

    assert result.total == 27.0
```

**Fix:** Use meaningful names, AAA structure, and explicit values. See `Skill(testing-how-to-write)`.

---

## 4. Eager Test

**Signal:** One test verifies multiple independent behaviors. The name contains "and".

```python
# BEFORE — two behaviors in one test
def test_add_item_and_remove_item():
    cart = Cart()
    cart.add(Item("book", 10))
    assert cart.count == 1
    cart.remove("book")
    assert cart.count == 0
```

```python
# AFTER — one behavior per test
def test_add_item_increases_count():
    cart = Cart()
    cart.add(Item("book", 10))
    assert cart.count == 1

def test_remove_item_decreases_count():
    cart = Cart()
    cart.add(Item("book", 10))
    cart.remove("book")
    assert cart.count == 0
```

**Fix:** Split into separate tests. One behavior per test.

---

## 5. Mystery Guest

**Signal:** Test depends on external state — a file, database, global variable, or environment variable — that is not set up within the test.

```python
# BEFORE — where does "config.json" come from?
def test_load_settings():
    settings = Settings.load()  # reads from config.json on disk
    assert settings.timeout == 30
```

```python
# AFTER — test provides its own data
def test_load_settings_from_dict():
    settings = Settings.from_dict({"timeout": 30})
    assert settings.timeout == 30
```

**Fix:** Pass dependencies explicitly. Use in-memory fakes instead of real files/DBs where possible.

---

## 6. Irrelevant Information

**Signal:** The Arrange section is long and most of it has nothing to do with what's being tested.

```python
# BEFORE — why do we need all this user data to test tax calculation?
def test_calculate_tax():
    user = User(name="Alice", email="a@b.com", age=30,
                address="123 St", city="NYC", country="US",
                phone="555-0100", loyalty_tier="gold")
    order = Order(user=user, currency="USD", shipping="express",
                  items=[Item("book", 100)])
    tax = calculate_tax(order)
    assert tax == 8.0
```

```python
# AFTER — only what the calculation actually needs
def test_calculate_tax_for_us_order():
    order = Order(country="US", subtotal=100)
    tax = calculate_tax(order)
    assert tax == 8.0
```

**Fix:** Remove irrelevant Arrange data. If you can't, the function under test takes too many dependencies — that's a design signal.

---

## 7. Testing Mock Not Code

**Signal:** Assertions verify that a mock was called, not that the real behavior is correct.

```python
# BEFORE — tests that the notification mock was called, not that the customer received it
def test_order_notifies_customer():
    mock_notifier = MagicMock()
    order = Order(notifier=mock_notifier, status="confirmed")
    order.notify_customer()
    mock_notifier.send.assert_called_once()  # only checks the call
```

```python
# AFTER — tests the observable state (notification was received)
def test_confirmed_order_marks_customer_as_notified():
    order = Order(status="confirmed", customer=Customer(email="alice@example.com"))
    order.notify_customer()
    assert order.customer_notified is True
```

**Fix:** Test observable state, not call records. Use mocks only to replace external dependencies (network, DB), not internal logic. See `Skill(testing-doubles)`.

---

## 8. Direct State Access

**Signal:** Test reads or writes `_private` fields or methods directly, bypassing the public API — the problem is *how* the state is accessed, not just *what* is asserted.

```python
# BEFORE — reaches into private state
def test_reset_clears_history():
    tracker = EventTracker()
    tracker.record("click")
    tracker.reset()
    assert tracker._events == []  # private field
```

```python
# AFTER — uses the public interface
def test_reset_means_no_events_recorded():
    tracker = EventTracker()
    tracker.record("click")
    tracker.reset()
    assert tracker.count() == 0  # public method
```

**Fix:** Test via the public API. If there's no public way to observe state, add one — or question whether the state needs to be verified at all.

---

## Quick Reference

| Smell | Signal | Fix |
|-------|--------|-----|
| Overspecified Test | Refactoring breaks test | Assert on output, not internals |
| Fragile Test | Unrelated changes break test | Factory helpers, minimal Arrange |
| Obscure Test | Can't tell what's being tested | AAA + meaningful names |
| Eager Test | Name contains "and" | Split into separate tests |
| Mystery Guest | External files/globals in test | Pass dependencies explicitly |
| Irrelevant Information | Long Arrange, mostly unrelated | Remove unneeded data |
| Testing Mock Not Code | Assertions on mock calls | Assert observable state |
| Direct State Access | Test reads private fields | Use public API to observe |
