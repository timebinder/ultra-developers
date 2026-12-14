# Versioning and compatibility

The API is versioned in its path: everything on this site is `/api/v1`. Within v1, Ultra keeps
adding endpoints, fields and values. This page sets out what can change and how to build an
integration that keeps working when it does.

## What Ultra may change within v1

These are additions. An integration built the way this page describes keeps working through them.

- **New endpoints.**
- **New optional request fields and parameters.** Requests that leave them out work as before.
- **New fields in answers.** Ignore fields you do not use.
- **New values in lists that answers carry**: booking and payment statuses, trip stages, supplier
  and inventory categories, error codes, and the rest. The reference marks each of these lists
  "Known values: … Ultra may add values within v1".

## What Ultra does not change within v1

While any partner uses v1, these go to a new version under a new path instead, and v1 keeps
answering as before:

- removing or renaming an endpoint, a field or a value;
- making an optional request field or parameter required;
- changing a field's type, or letting an answer field that was always present be missing or
  `null`;
- turning one of the open lists above back into a fixed one.

## Treat values you do not recognise as unknown

In answers, a list of values is published as text with its known values listed, not as a fixed
set. Code generators therefore produce a plain string for it, so a new value cannot fail at the
point of reading the answer. Do the same in your own code: branch on the values you know, and give
every other value a safe default instead of an error.

```ts
switch (booking.status) {
  case 'confirmed':
    markConfirmed(booking);
    break;
  case 'cancelled':
  case 'failed':
    markClosed(booking);
    break;
  default:
    // A status added after you wrote this. Show it as-is and keep going.
    showStatus(booking.status);
}
```

Error codes work the same way. Branch on `error.code` for the codes you handle, and fall back to
the HTTP status for the rest (see [Errors](./errors.md)).

Lists you **send** are different: they stay fixed. An unknown value in a request is refused with
`400 validation_failed`, so a typo is caught rather than ignored.

## The TypeScript SDK

From `@ultra-network/sdk-ts` 0.4.0, these answer fields are typed as `string`, with the known
values in each field's documentation, so the compiler does not tell you a list is complete when
Ultra may add to it. Earlier versions typed them as fixed unions; if you upgrade, a `switch` that
relied on that needs a `default` branch.
