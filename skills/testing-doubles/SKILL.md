---
name: testing-doubles
description: Use when deciding whether to use a mock/stub/spy/fake, reviewing suspicious double usage, or when tests are hard to write because of dependencies. Do NOT use when the problem is test structure or naming (use testing-how-to-write).
---

# Test Doubles

A test double is a stand-in for a real dependency. Use them to isolate the code under test from things it doesn't control: external APIs, databases, clocks, queues.

**Default stance:** prefer real objects. Introduce a double only when the real dependency is slow, unpredictable, or unavailable in tests.

---

## The Five Types (Meszaros)

| Type | Purpose | Has assertions? |
|------|---------|----------------|
| **Dummy** | Fill a required parameter that won't be used | No |
| **Stub** | Return a fixed value to control indirect input | No |
| **Spy** | Record calls for later assertion | Yes (after act) |
| **Mock** | Pre-set expectations that are verified automatically | Yes (built-in) |
| **Fake** | Lightweight real implementation (e.g. in-memory DB) | No |

```python
# Dummy — fills a required parameter that this test never exercises
class DummyPaymentGateway:
    def charge(self, amount):
        raise AssertionError("should not be called")

def test_order_can_be_confirmed_at_zero_cost():
    gateway = DummyPaymentGateway()  # required by Order, never called
    order = Order(total=0, gateway=gateway)
    order.confirm()
    assert order.status == "confirmed"
```

---

## When to Use a Double

Use a double when the real dependency:
- Makes network or database calls (slow, unreliable)
- Depends on the current time or random values
- Has side effects you don't want in tests (sends emails, charges cards)
- Doesn't exist yet (programming to an interface)

```python
# Real PaymentGateway hits a payment API — use a Stub in tests
class StubPaymentGateway:
    def charge(self, amount):
        return PaymentResult(success=True, transaction_id="test-123")

def test_order_confirms_when_payment_succeeds():
    order = Order(total=100, gateway=StubPaymentGateway())
    order.confirm()
    assert order.status == "confirmed"
```

---

## When NOT to Use a Double

**Do not mock the system under test.** If you're testing `OrderService`, don't mock `OrderService`'s own logic.

**Do not mock to make tests easier to write.** Hard-to-test code is a design signal — the dependency is too tightly coupled. Fix the design (dependency injection, separate concerns), then test without mocks.

```python
# Bad — mocking internal logic to avoid real calculation
def test_apply_discount():
    mock_calculator = MagicMock()
    mock_calculator.calculate.return_value = 170.0
    order = Order(total=200, calculator=mock_calculator)
    order.apply_discount()
    assert order.total == 170.0  # testing the mock, not the real calculator
```

```python
# Good — test real calculation
def test_apply_discount_reduces_total_for_vip():
    order = Order(total=200, customer_tier="vip")
    order.apply_discount()
    assert order.total == 170.0
```

---

## Stub vs Mock: Which to Use

**State verification (preferred):** Assert on the observable state after the act. Use a **Stub** to control inputs.

```python
def test_order_total_after_discount():
    pricing = StubPricingService(discount_rate=0.1)
    order = Order(total=100, pricing=pricing)
    order.apply_discount()
    assert order.total == 90.0  # assert on state
```

**Behavior verification (last resort):** Assert that a side effect happened. Use a **Spy** (hand-written recorder) or **Mock** (framework-generated, expectations set upfront) when there is no observable state to check — e.g. verifying an email was sent. Prefer a hand-written Spy: it's more readable and fails explicitly.

```python
def test_confirmation_email_sent_on_order_confirm():
    spy_mailer = SpyMailer()
    order = Order(total=100, mailer=spy_mailer)
    order.confirm()
    assert spy_mailer.sent_to == ["customer@example.com"]  # side effect is the contract
```

**Rule:** If you can assert on state, do that. Use behavior verification only when the side effect itself is the contract.

---

## Fake: The Underused Option

A Fake is a real implementation that's simplified for testing. It's the most readable option when a dependency has complex behavior.

```python
class FakeOrderRepository:
    def __init__(self):
        self._orders = {}

    def save(self, order):
        self._orders[order.id] = order

    def find(self, order_id):
        return self._orders.get(order_id)

def test_find_order_after_save():
    repo = FakeOrderRepository()
    order = Order(id="123", total=100)
    repo.save(order)
    assert repo.find("123") == order
```

Prefer a Fake over complex mock setup when the dependency has more than 2-3 interactions in the test.

---

## Quick Reference

| Question | Answer |
|----------|--------|
| Real dependency is slow/external? | Yes, use a double |
| Want to avoid writing real logic? | No — fix the design |
| Testing a side effect (email, event)? | Spy or Mock |
| Testing a result/state? | Stub or Fake, assert on state |
| Dependency has complex interactions? | Fake (real impl, simplified) |
| Mock setup is getting complicated? | Design smell — simplify the dependency |
