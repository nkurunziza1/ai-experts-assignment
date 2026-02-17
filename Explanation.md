# Explanation

## What was the bug?

For API requests (`api=True`), the client did not refresh the OAuth2 token when `oauth2_token` was a **dict** (or any non-`OAuth2Token` value other than `None`). The condition only triggered a refresh when the token was missing (`None`) or when it was an `OAuth2Token` that was expired. So when the token was a dict , the code neither refreshed nor set the `Authorization` header, and the request went out without auth.

## Why did it happen?

The original condition was:

```python
if not self.oauth2_token or (
    isinstance(self.oauth2_token, OAuth2Token) and self.oauth2_token.expired
):
    self.refresh_oauth2()
```

A dict is truthy, so `not self.oauth2_token` is false. The second part requires an `OAuth2Token` instance, so for a dict that is also false. So the whole condition was false and `refresh_oauth2()` was never called. The code then checked `isinstance(self.oauth2_token, OAuth2Token)` before setting the header, which is false for a dict, so no header was set.

## Why does your fix solve it?

The fix is to refresh whenever the token is **not** a valid, non-expired `OAuth2Token`:

```python
if not isinstance(self.oauth2_token, OAuth2Token) or self.oauth2_token.expired:
    self.refresh_oauth2()
```

So we refresh when: the token is `None`, or it is not an `OAuth2Token` (e.g. a dict), or it is an `OAuth2Token` that is expired. After that, `oauth2_token` is always a fresh `OAuth2Token`, so the existing `isinstance` check correctly adds the `Authorization` header.

## One realistic case / edge case the tests still don't cover

**Expired `OAuth2Token`:** The tests don’t explicitly assert that when `oauth2_token` is an `OAuth2Token` with `expired == True`, the client refreshes and the request gets `Authorization: Bearer fresh-token`. The current tests cover missing token, dict token, and valid token; an explicit test for an expired `OAuth2Token` would lock in that behaviour and guard against regressions.
