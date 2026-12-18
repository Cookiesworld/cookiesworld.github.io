---
layout: post
title: "How I made a React test suite run 5x faster"
date: 2026-12-18
tags: [react, testing, vitest, performance]
excerpt: "Two small changes cut a React test suite from 32 seconds to 6, without deleting a single test."
---

I recently cut a React test suite of 102 tests from 32 seconds to 6, without deleting a single one. That's just over 5x faster. It came down to two changes: waiting less often, and not loading a DOM for tests that never use one.

The examples use Vitest and React Testing Library.

## Change 1: wait once, then query synchronously

The tests awaited `findByText` for every element they checked:

```jsx
it('shows the user profile', async () => {
  render(<Profile loadUser={loadUser} />);

  expect(await screen.findByText('Ada Lovelace')).toBeTruthy();
  expect(await screen.findByText('ada@example.com')).toBeTruthy();
  expect(await screen.findByText('London')).toBeTruthy();
  expect(await screen.findByText('Engineer')).toBeTruthy();
});
```

This works, but only the first `await` is needed. The component loads the user, then renders all four values together. Once the name is there, so is everything else.

`findByText` is `getByText` wrapped in `waitFor`. If the element is already on the page, it's found on the first check, but you still pay for setting up the wait and for a trip through the event loop before your test continues. That cost is small for one call, but it adds up over a whole suite.

So I kept the first `findByText` and switched the rest to `getByText`:

```jsx
it('shows the user profile', async () => {
  render(<Profile loadUser={loadUser} />);

  // Wait for the render that follows the data loading
  expect(await screen.findByText('Ada Lovelace')).toBeTruthy();

  // Everything else arrived in the same render
  expect(screen.getByText('ada@example.com')).toBeTruthy();
  expect(screen.getByText('London')).toBeTruthy();
  expect(screen.getByText('Engineer')).toBeTruthy();
});
```

### When you still need to wait

This only works if the elements arrive together. If the profile loads from one request and the orders from another, each needs its own `await`. Otherwise you swap slow tests for flaky ones.

The rule I use:

- **It hasn't appeared yet:** `await findBy`
- **It should already be there:** `getBy`
- **It should not be there:** `queryBy`

The tests also become clearer. An `await` now means "something asynchronous happens here", rather than being on every line out of habit.

## Change 2: don't load a DOM you don't need

The tests all ran in jsdom, which simulates a browser DOM in Node. Component tests need it. Tests for plain JavaScript logic, such as formatting, calculations and validation, don't.

By default, Vitest sets up the environment separately for each test file. A file that tests one small function can spend far longer setting up jsdom than running its test.

Node is Vitest's default environment, but if your config sets jsdom globally, every file gets it. You can opt a file out with a comment at the top:

```js
// @vitest-environment node
import { expect, it } from 'vitest';
import { formatCurrency } from './formatCurrency';

it('formats pounds', () => {
  expect(formatCurrency(1234.5)).toBe('£1,234.50');
});
```

If a test does touch the DOM, it fails with an error such as `document is not defined`, so you'll know straight away if you've moved one you shouldn't have.

## How much does each change help?

Together, they took my suite from 32 seconds to 6. I didn't time them separately there, so here is each one measured on its own in a small demo:

| Demo | Before | After |
| --- | --- | --- |
| 300 tests with four text queries each | 2.5s | 1.4s |
| 6 small logic files, jsdom vs node | 2.8s | 0.6s |

The first change helps most when tests make lots of `findBy` calls. The second helps most when you have lots of small logic files.

To see where your own time goes, look at the `Duration` line at the end of a Vitest run. A high `environment` figure points to jsdom setup. A high `tests` figure points to the tests themselves.

## It fixed an unreliable test too

One test used to fail now and then because it went over its 1500ms timeout. Nothing was wrong with the code it tested. The test was just slow enough that a busy machine could push it over the limit.

It now runs in about 750ms, half the limit. I could have raised the timeout instead, but that would have hidden the problem and kept the test slow.

## What I took from it

Neither change needed new tools, faster hardware or fewer tests. Each one removed work that the tests never needed to do.

If your React tests feel slow, search for `findBy` and count how many of those calls are really waiting for something.
