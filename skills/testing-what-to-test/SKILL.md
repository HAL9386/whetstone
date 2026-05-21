---
name: testing-what-to-test
description: Use when unsure whether to test something, what granularity to test at, or when a test feels like it's testing too much. Do NOT use when you already know what to test and need help with structure (use testing-how-to-write).
---

# What to Test

Every test should describe a behavioral contract: a public promise the code makes.
Ask yourself: *if I reimplemented this from scratch, should this test still pass?*
If yes, you're testing behavior. If no, you're testing implementation.

---

## External Behavior vs Implementation Detail

**External behavior** — what the code promises to the outside world:
- Given these inputs, produces this output
- Given this state, raises this exception
- Given this call, produces this side effect

**Implementation detail** — how the code delivers that promise:
- Which algorithm it uses internally
- Private fields and their values
- The order in which internal methods are called
- Which helper function is used

**The test:** make a behavior-preserving refactoring. If the test breaks, it was testing implementation.

```python
class Discount:
    def apply(self, order):
        if order.total > 100:
            self._last_percentage = 0.9
            return order.total * 0.9
        return order.total
```

```python
# BEFORE — tests implementation detail (internal multiplier)
def test_apply_discount():
    order = Order(total=150)
    discount = Discount()
    discount.apply(order)
    assert discount._last_percentage == 0.9  # accessing private state
```

```python
# AFTER — tests behavior (what the caller observes)
def test_apply_discount_reduces_total_for_large_orders():
    order = Order(total=150)
    discount = Discount()
    result = discount.apply(order)
    assert result == 135.0
```

---

## Behavioral Contract

A test is a specification, not a verification. It answers:
*"What does this code promise?"*

Each test = one clause in the contract. Name it like a clause:

```python
# BEFORE — tests implementation (methods called, internal flags)
def test_add_item_calls_recalculate():     ...
def test_add_item_sets_item_added_flag():  ...
```

```python
# AFTER — Contract for Order.add_item():
def test_add_item_increases_item_count():         ...
def test_add_item_updates_total_price():          ...
def test_add_item_raises_when_item_is_none():     ...
def test_add_item_raises_when_stock_is_zero():    ...
```

---

## What Belongs in Tests

| Test this | Not this |
|-----------|----------|
| Public methods and functions | Private methods |
| Return values | Internal variables |
| Raised exceptions | Which branch was taken |
| Observable state changes | How state was computed |
| Edge cases and boundary values | Implementation choices |

**Private method rule:** If you feel the urge to test a private method, the method probably deserves to be public — or belongs in a separate class.

**Exception example:**

```python
def test_add_item_raises_when_stock_is_zero():
    order = Order()
    with pytest.raises(OutOfStockError):
        order.add_item(Item("book", 10), stock=0)
```

---

## Quick Reference

| Question | Answer |
|----------|--------|
| Should I test this private method? | No. Test the public method that uses it. |
| Should I test that X calls Y internally? | No. Test the observable result. |
| Should I test exception paths? | Yes. They're part of the contract. |
| Refactoring broke my test — is that ok? | No. Fix the test; it was over-specified. |
| This is "obvious" — should I test it? | If it's part of the public contract, yes. |
