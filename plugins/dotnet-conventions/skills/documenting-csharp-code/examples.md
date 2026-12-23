# C# Documentation Examples

Prefer no documentation unless it gives a reader information that is not clear from the code. The examples below include patterns based on real application code, such as documenting external-system semantics.

## Omit Obvious Documentation

❌ **Redundant:** The signature already says that the method deletes a widget by identifier.

```csharp
/// <summary>
/// Deletes a widget by its ID.
/// </summary>
Task DeleteAsync(Guid id);
```

❌ **Task-specific:** Do not document the motivating task or consumer.

```csharp
/// <summary>
/// Deletes widgets so the cleanup service can remove expired records.
/// </summary>
Task DeleteAsync(Guid id);
```

✅ **Contract-focused:** If the behavior has important semantics, document those instead.

```csharp
/// <summary>
/// Permanently deletes the widget.
/// </summary>
/// <remarks>
/// Deletion is idempotent. Deleting an identifier that does not exist succeeds.
/// </remarks>
Task DeleteAsync(Guid id);
```

## Document Observable External-System Semantics

An API summary can state the operation while remarks explain surprising behavior callers need to know:

```csharp
/// <summary>
/// Terminates a running or pending workflow instance.
/// </summary>
/// <remarks>
/// The workflow engine may complete this call without error when the instance does not exist or is
/// already terminal. Check the instance status when the outcome must be confirmed.
/// </remarks>
Task TerminateInstanceAsync(string instanceId, string reason);
```

The remarks describe behavior observable by callers and the consequence for their use of the API. They do not narrate the implementation or its history.

## Keep Documentation Timeless

❌ **Historical:** Avoid documentation that records when or why code was introduced.

```csharp
/// <summary>
/// Compares two keys. Now uses ordinal comparison to fix duplicate key handling.
/// </summary>
```

✅ **Timeless:** If the reason is a durable constraint, describe that constraint.

```csharp
/// <summary>
/// Compares two keys using ordinal comparison, independent of the current culture.
/// </summary>
```

Similarly, avoid references to a feature, ticket, or current consumer. State permanent contract or compatibility requirements directly.

## A Business Rule Is Not a Technical Constraint

A rule's reason can read as a general-sounding fact and still be someone's commercial or compliance rationale rather than a durable fact about the system. This is easy to miss in a shared method: the code genuinely becomes general (every caller gets the rule), but the XML documentation explaining *why* the rule exists stays tied to the one customer, partner, or deal that caused it to be added. XML documentation is read by a consumer with no history on the code, so it must state the rule, not the deal behind it.

❌ **The XML doc reads as general, but states one partner's contract terms:** This is a shared eligibility check used by every checkout channel, not only the partner integration that needed this rule added.

```csharp
/// <remarks>
/// An order of $250 or more does not qualify when it ships to a PO box, because the
/// carrier surcharge for PO box deliveries above that value outweighs the shipping margin.
/// </remarks>
public static bool IsEligibleForFreeShipping(Order order)
{
    if (order.Subtotal < 50m)
    {
        return false;
    }

    if (order.ShippingAddress.IsPoBox && order.Subtotal >= 250m)
    {
        return false;
    }

    return true;
}
```

✅ **The XML doc states the rule, not the deal behind it:** The dollar threshold and the condition are the contract; the surcharge economics that produced them belong in a commit message or linked ticket, not in documentation a new cloner reads with no history.

```csharp
/// <remarks>
/// Free shipping does not apply to orders of $250 or more that ship to a PO box.
/// </remarks>
public static bool IsEligibleForFreeShipping(Order order)
{
    if (order.Subtotal < 50m)
    {
        return false;
    }

    if (order.ShippingAddress.IsPoBox && order.Subtotal >= 250m)
    {
        return false;
    }

    return true;
}
```

The same applies to a tier's default or any other configured value: the XML documentation says what the default is, not the compliance requirement or customer that led to it. Every future caller of the shared code, including ones with no access to that ticket or history, reads the documentation as a statement about the system itself.

## XML Documentation That Adds Meaning

✅ **Adds contract information:** Use XML references to connect useful prose to API symbols. Document parameter constraints and result semantics when they are not apparent from the signature.

```csharp
/// <summary>
/// Parses a TCP port number.
/// </summary>
/// <param name="value">The decimal port number, from 1 through 65535.</param>
/// <returns>The parsed port.</returns>
/// <exception cref="FormatException"><paramref name="value"/> is not a valid decimal port number.</exception>
public static int ParsePort(string value);
```

❌ **Boilerplate:** For a self-explanatory method, omit obvious parameter and return documentation.

```csharp
/// <param name="customerId">The customer ID.</param>
/// <returns>A task representing the asynchronous operation.</returns>
Task<Customer?> GetAsync(Guid customerId);
```

✅ **Precise exception condition:** Use `<exception>` to state the condition without “Thrown when.”

```csharp
/// <exception cref="ArgumentNullException">
/// <paramref name="value"/> is <see langword="null"/>.
/// </exception>
void Process(string value);
```

## Before Adding `<remarks>`

✅ **Useful remarks:** Use remarks only when necessary to understand a contract or preserve a non-obvious constraint. Prefer a short explanation or an authoritative specification reference over a list of implementation steps.

❌ **Implementation narration:** Avoid a list that duplicates validation already evident in the implementation.

```csharp
/// <remarks>
/// The method checks that the subject exists, compares the nonce, validates the audience,
/// and checks the access-token hash.
/// </remarks>
```

If those checks are part of an external contract, describe the contract or cite its specification; otherwise, let the code explain its own steps.
