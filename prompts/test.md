Write comprehensive tests for $ARGUMENTS.

If no arguments are provided, ask the user what to test before proceeding.

Follow these conventions:

- Test behavior and contracts, not implementation details. If a refactor that doesn't change behavior would break the test, it's testing the wrong thing.
- Use factories or fixtures for test data setup — avoid complex inline setup that obscures what's being tested.
- E2E tests only for critical user paths. Prefer unit and integration tests.
- JS/TS: Vitest. Ruby: RSpec with factory_bot.

Process:

1. Read the code being tested — understand the public interface and what it's supposed to do
2. Identify: happy path, edge cases, failure paths, and any non-obvious behavior
3. Write tests — happy path first, then edge cases, then error cases
4. Run the tests and fix any failures before reporting done
