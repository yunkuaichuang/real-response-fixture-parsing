---
name: real-response-fixture-parsing
description: Test parsers against captured real responses
---

# Test parsers against captured real responses

## Capture one real response per endpoint

- Fetch one real response for each endpoint before you write its parser.

- Save the raw response exactly as the provider returned it, including any human readable text, error body, or empty result.

- Record the endpoint, the request parameters, and the date beside the capture so a later change can be traced to its source.

- Capture again when the provider changes its envelope, even when the old parser still passes its old fixture.

## Build the fixture from the capture

- Derive the test fixture from the saved capture instead of inventing a shape from the provider documentation.

- Keep the fixture in the same file layout as the capture so the field names, nesting, and types match the real response.

- Name the identifier, content, and count fields from the capture itself and test the exact names the provider uses.

- Keep a separate fixture for each provider because one provider empty result does not prove another provider behaves the same way.

## Test the parser offline against the fixture

- Run the parser against the saved fixture before you run it against the live service.

- Test the parser with the fixture in a local run so a paid call is not spent on every test iteration.

- Add a failing case for each shape the capture shows, such as a non JSON body, an empty result, or a missing field.

- Treat a parser that passes only a hand written mock as untested and do not deliver it as verified.

## Handle the shapes that mocks hide

- Read the first and last bytes of a text response before you search for a JSON object inside it, because a provider can return human readable text instead of JSON.

- Check whether the identifier lives in a nested object, in a top level field, or under a different name before you read it.

- Treat a detail endpoint that returns an error as dead for that provider and fall back to the search result that already carries the full text.

- Prefer the search result content when it already holds the full text instead of calling a detail endpoint for the same item.


## Alternatives for better results

- Capture a second response for an endpoint that sometimes returns empty so the parser handles both the empty and the populated shape.

- Reuse the same capture for the parser test and for the cost check so one paid call supports both uses.

- Ask the user for one real sample when the live call needs their credential and you cannot call the endpoint yourself.
