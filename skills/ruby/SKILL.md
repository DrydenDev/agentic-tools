---
name: ruby
description: This skill should be loaded when writing Ruby code, working with gems, Bundler, Rakefile, or when the user asks about Ruby patterns, idioms, Rails conventions, Ruby style, or Gemfile management.
version: 0.1.0
user-invocable: false
---

# Ruby Conventions

Apply these conventions when writing Ruby code.

## Style and idioms

- Follow the [Ruby Style Guide](https://rubystyle.guide/) — use `rubocop` to enforce it.
- Use 2-space indentation — never tabs.
- Prefer `snake_case` for methods and variables, `CamelCase` for classes and modules, `SCREAMING_SNAKE_CASE` for constants.
- Prefer `do...end` for multi-line blocks, `{ }` for single-line blocks.
- Use `unless` for negated conditions instead of `if !condition` — but only when the condition is simple (no `else` branch).
- Use `guard clauses` to return early instead of deeply nesting if/else.

## Strings

- Use double quotes for strings that contain interpolation; single quotes otherwise.
- Use `%w[]` for arrays of words: `%w[foo bar baz]` instead of `['foo', 'bar', 'baz']`.
- Prefer string interpolation (`"Hello, #{name}"`) over concatenation.

## Collections and iteration

- Prefer `map`, `select`, `reject`, `each_with_object`, `reduce` over imperative loops.
- Use `&:method` shorthand where it reads clearly: `users.map(&:name)`.
- Avoid mutating a collection while iterating over it.
- Use `Hash#fetch` with a default when the key might be absent: `options.fetch(:timeout, 30)`.

## Methods

- Methods should do one thing. If a method needs a comment to explain what it does, consider splitting it.
- Prefix predicate methods with `?`: `valid?`, `empty?`, `admin?`.
- Prefix dangerous/mutating methods with `!`: `save!`, `update!` (raises on failure vs. returns false).
- Keep method argument lists short — if a method takes more than 3–4 arguments, use a keyword arguments hash or an options object.

## Classes and modules

- Use modules for namespacing and mixins, classes for objects with identity and state.
- Prefer composition over inheritance — avoid deep inheritance chains.
- Use `attr_reader`, `attr_writer`, `attr_accessor` for simple attribute access.
- `protected` for methods called within the class hierarchy, `private` for truly internal methods.

## Error handling

- Rescue specific exceptions — never `rescue Exception` (catches `SignalException`, `SystemExit`, etc.).
- Use `raise` to propagate errors, not `return nil`.
- Create custom exception classes inheriting from `StandardError` for domain errors.

## Gems and Bundler

- Always commit `Gemfile.lock` — it ensures reproducible installs.
- Use `bundle exec <command>` to run commands in the context of the bundle.
- Pin gems to a minor version range (`~> 2.1`) for stability.
- Run `bundle audit` (via `bundler-audit` gem) to check for known vulnerabilities.

## Testing

- Write tests with RSpec (preferred) or Minitest.
- Follow Arrange/Act/Assert (or Given/When/Then) structure.
- Use `let` and `let!` for test setup — prefer `let` (lazy) unless early evaluation matters.
- Use factory_bot for test data — avoid fixtures for complex objects.
- Test the public interface, not private methods.

## Service Objects

Extract complex business logic into service objects rather than embedding it in controllers or models.

- Single entry point: `#call` or `#execute`.
- Return a Result object to make success and failure explicit to callers:

  ```ruby
  result = CreateOrder.call(params)
  if result.success?
    render json: result.value
  else
    render json: { errors: result.errors }, status: :unprocessable_entity
  end
  ```

- Use exceptions for unexpected/programmer-error-level failures only.
- Use Result objects for expected failures (validation errors, business rule violations).
- Never use exceptions for control flow in normal business logic.

## Background Jobs

- **Sidekiq** is the default for background jobs in Ruby.
- Jobs must be idempotent — safe to retry without unintended side effects.
- Log job start, completion, and failure with relevant context.
- Fail fast and retry with backoff; don't swallow errors silently.
