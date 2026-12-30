# 4. JSON Schema validation

[Previous](3_Authentication_and_Role_Coverage.md) · [Day 4 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Negative_Functional_API_Testing.md)

## The response shows 2500. Why would an amount check fail?

A **JSON Schema** describes required fields, allowed data types and other constraints. A human might read 2500 and "2500" the same way. A client receives a number in the first case and a string in the second.

| What you observe | How to interpret it |
|---|---|
| `"amount_minor": "2500"` | Valid JSON. The field fails a schema that requires an integer. |
| `"amount_minor": 2500` | The type is acceptable. Compare the value and currency with the expected refund. |
| The correct amount appears on the wrong receipt | The document may satisfy every schema rule while failing the identity check. |

**Try it yourself**

An optional note field is present with the value null. Does optional mean null is valid?

**Check your reasoning**

Optional means the key may be absent. If the key is present, its value must satisfy the allowed types. Include null explicitly when the contract allows it.

### A sample interview answer

> I validate the schema itself, then test valid and invalid samples. I cover missing keys, nulls, types, boundaries and nested items. I report the path of each problem and keep separate assertions for identity, amount and business state.

---

## Worked examples

Work from key presence to type and then business meaning. In the array example index 1 means the second item. The format lab shows why a declared format also needs an active checker.

**Prerequisites** — Day 4 REST/API fundamentals and Python dictionaries.

**Setup** — Python 3.10+ and `python -m pip install "jsonschema[format]"`. The format extra installs optional format-checking dependencies required for the date-time example. Examples are fictional and run offline with no API key or live services.

## 1. Start with a response that looks successful

An endpoint returns HTTP 200 and this body:

```json
{"return_id": "R-104", "status": "approved", "amount_minor": "2500"}
```

The body parses as JSON. It looks plausible on a quick read. But the contract says `amount_minor` is an integer in minor currency units, and the server sent a **string**. Testing only status and presence creates a false pass.

### QA example: a presence-only check

Save as `schema_01_presence.py`, then run `python schema_01_presence.py`.

```python
import json

body = '{"return_id":"R-104","status":"approved","amount_minor":"2500"}'
document = json.loads(body)
print("Has amount:", "amount_minor" in document)
print("Python type:", type(document["amount_minor"]).__name__)
```

Expected:

```text
Has amount: True
Python type: str
```

A **schema** describes which JSON values satisfy a contract. It does not fix a response, convert strings to numbers, or prove the product made the correct decision.

| Layer | Example question |
|---|---|
| HTTP | Was the status appropriate for this operation? |
| Parsing | Is this valid JSON at all? |
| Schema | Are shape, field types, and structural constraints correct? |
| Business rule | Is this the right return ID, amount, and state? |

If you converted the string to an integer before testing, you would test your conversion, not the API's original contract. Some clients deliberately normalize response data, but test the raw external contract separately from that behavior.

## 2. Build the contract one rule at a time

Save as `schema_02_minimal.py`.

```python
from jsonschema import Draft202012Validator

schema = {
    "$schema": "https://json-schema.org/draft/2020-12/schema",
    "type": "object",
    "properties": {
        "return_id": {"type": "string", "minLength": 1},
        "status": {"enum": ["pending", "approved", "rejected"]},
        "amount_minor": {"type": "integer", "minimum": 0},
    },
    "required": ["return_id", "status", "amount_minor"],
}

Draft202012Validator.check_schema(schema)
validator = Draft202012Validator(schema)

normal = {"return_id": "R-104", "status": "approved", "amount_minor": 2500}
string_amount = {**normal, "amount_minor": "2500"}
missing_amount = {"return_id": "R-104", "status": "approved"}

for label, sample in [
    ("normal", normal),
    ("string amount", string_amount),
    ("missing amount", missing_amount),
]:
    print(label, "->", validator.is_valid(sample))
```

Run `python schema_02_minimal.py`. Expected:

```text
normal -> True
string amount -> False
missing amount -> False
```

### Read the schema out loud

1. `"$schema"` identifies the dialect, and the validator here explicitly uses Draft 2020-12.
2. `"type": "object"` requires a JSON object as the root. Object-only constraints are not a substitute for specifying that type.
3. `"properties"` explains how each listed field is checked **when it is present**.
4. `"required"` demands that a key exist. Leaving it out would not enforce the presence of `amount_minor`.
5. `"enum"` lists legal statuses. An unexpected new status fails until the contract changes.
6. `"minimum"` sets a numeric bound. It cannot independently determine the correct refund amount.

`check_schema` checks your contract description; `is_valid` checks a response against it. A typo in a schema value can make a broken test rather than a broken API. Check the schema once at setup, then use the same validator object across response cases.

### Pause and predict

Would `amount_minor: 0` pass this schema? Yes. It meets type and minimum. Whether zero is a correct approved return in your scenario is a separate question. Avoid changing a common schema to match a single order's value.

## 3. Understand optional fields, null, and additional fields

An optional field may be absent. A nullable field can have a value of JSON `null`, parsed as `None` in Python. A field can also be required **and** nullable. Presence, type, and completeness are different decisions.

Save as `schema_03_optional.py`.

```python
from jsonschema import Draft202012Validator

base = {
    "type": "object",
    "properties": {
        "return_id": {"type": "string"},
        "review_note": {"type": ["string", "null"]},
    },
    "required": ["return_id"],
}
allow_extra = Draft202012Validator(base)
deny_extra = Draft202012Validator({**base, "additionalProperties": False})

cases = {
    "note absent": {"return_id": "R-104"},
    "note null": {"return_id": "R-104", "review_note": None},
    "note numeric": {"return_id": "R-104", "review_note": 12},
    "new field": {"return_id": "R-104", "tracking_label": "demo"},
}
for label, sample in cases.items():
    print(label, allow_extra.is_valid(sample), deny_extra.is_valid(sample))
```

Run `python schema_03_optional.py`. Expected:

```text
note absent True True
note null True True
note numeric False False
new field True False
```

### When should you close an object?

Close it with `additionalProperties: false` when the intended contract says the object is closed. Some public API consumers are expected to ignore unfamiliar additive fields; closing those response objects by default would turn a harmless change into a test failure. Discuss what your relationship with the provider needs.

If a nested item object must be closed and the root must be open, set the keyword on the nested item object. Closing the top-level object does not automatically close the shapes inside it.

**Pause and predict:** Add `"review_note"` to `required` but leave its types unchanged. The absent case now fails, while null still passes. To require an actual nonblank note, specify presence and string type, then decide how to detect whitespace-only content under your project rules.

## 4. Validate nested items and produce usable evidence

### 4.1 Make error messages find the row

Save as `schema_04_items.py`.

```python
from jsonschema import Draft202012Validator

schema = {
    "type": "object",
    "properties": {
        "items": {
            "type": "array",
            "minItems": 1,
            "items": {
                "type": "object",
                "properties": {
                    "sku": {"type": "string", "minLength": 1},
                    "quantity": {"type": "integer", "minimum": 1},
                },
                "required": ["sku", "quantity"],
                "additionalProperties": False,
            },
        },
    },
    "required": ["items"],
}
validator = Draft202012Validator(schema)
response = {
    "items": [
        {"sku": "BOOK-01", "quantity": 1},
        {"sku": "PEN-03", "quantity": "2"},
        {"sku": "PAD-02", "quantity": 0},
    ]
}

for error in sorted(validator.iter_errors(response), key=lambda e: list(e.absolute_path)):
    path = "/" + "/".join(str(part) for part in error.absolute_path)
    print(path, error.validator)
```

Expected:

```text
/items/1/quantity type
/items/2/quantity minimum
```

The array index is zero-based. By printing paths and rule names, you can show where it broke without pasting a complete private response into CI logs. A missing key often points to the enclosing object, because the missing key has no location inside it. This simple path formatter works for the synthetic field names shown. In a general implementation, escape `~` and `/` within key names if producing standardized JSON Pointers, and use a consistent sort key if paths can mix types.

### 4.2 Format declaration is not always format enforcement

Save as `schema_05_format.py`.

```python
from jsonschema import Draft202012Validator, FormatChecker

schema = {"type": "string", "format": "date-time"}
default_validator = Draft202012Validator(schema)
checker = FormatChecker()
if "date-time" not in checker.checkers:
    raise RuntimeError('Install the date-time checker with python -m pip install "jsonschema[format]"')
checked_validator = Draft202012Validator(schema, format_checker=checker)

for value in ["2026-12-17T10:30:00Z", "not-a-timestamp"]:
    print(value, default_validator.is_valid(value), checked_validator.is_valid(value))
```

Expected with the supplied checker:

```text
2026-12-17T10:30:00Z True True
not-a-timestamp True False
```

If you need a specific format enforced, confirm it is supported in your installed versions and demonstrate a malformed fixture actually fails. Different validators and integrations may not make the same defaults. A contract test should protect the format rather than promising that the schema keyword is enforced everywhere.

### 4.3 What this still does not prove

Diagnose failures in order. Check the HTTP result, parse the body, validate the schema, then compare business values with independent test data. A well-formed ID can still point to the wrong receipt.

You will use this reasoning again in LLM testing. A valid citation field tells you how the reference is formatted. You must read the source to verify that it supports the answer.

### 4.4 Check a real invariant with a different oracle

Save as `schema_06_identity.py`. Here a valid structure can still describe the wrong receipt.

```python
from jsonschema import Draft202012Validator

schema = {
    "type": "object",
    "properties": {"receipt_id": {"type": "string", "minLength": 1}},
    "required": ["receipt_id"],
}
validator = Draft202012Validator(schema)

def evaluate(document, expected_id):
    if not validator.is_valid(document):
        return "schema mismatch"
    if document["receipt_id"] != expected_id:
        return "wrong receipt"
    return "matches contract and request"

for body in [{"receipt_id": "R-102"}, {"receipt_id": "R-104"}, {"receipt_id": 104}]:
    print(evaluate(body, "R-104"))
```

Expected:

```text
wrong receipt
matches contract and request
schema mismatch
```

The expected ID comes from the test input, not from the response. A false pass would be calculating `expected_id = document["receipt_id"]`. For payment or order totals, the same trap appears when comparing two fields computed by the same flawed implementation. Build a small independent expected value, or compare the observed state against an approved source.

**Think as an SDET:** If a harmless optional field appears during a deployment, should your test fail immediately? Review whether your suite is a provider conformance test, a consumer compatibility test, or a UI regression. Each has a different reason to permit or reject the field. Keep agreed schemas versioned with the contract and pair changes with representative test fixtures.

## Quick revision sheet

| Concept | Remember |
|---|---|
| JSON parsing | Syntax only |
| `type` | Class of allowed value |
| `properties` | Constraints applied to present keys |
| `required` | Demands presence |
| `null` | Present value, not a missing key |
| `additionalProperties` | Control unknown keys for the intended object |
| `items` and `minItems` | Shape and minimum size of arrays |
| `FormatChecker` | Enables supported format checks in this library |
| `iter_errors` | Examine all rule violations with useful paths |
| Business oracle | Compare identity, amount, state, or evidence independently |

References: [jsonschema validation API](https://python-jsonschema.readthedocs.io/en/stable/validate/) · [JSON Schema object keywords](https://json-schema.org/understanding-json-schema/reference/object).

[Open the assignment and quiz](Practice.md#lesson-4)

[Previous](3_Authentication_and_Role_Coverage.md) · [Day 4 guide](README.md) · [Practice](Practice.md#lesson-4) · [Next](5_Negative_Functional_API_Testing.md)

