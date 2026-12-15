# The Larkspan API

The Larkspan REST API lets your own code read and change projects, tasks and tickets. It is available on every plan.

## API tokens

Create a token under Profile > API tokens. A token acts as the person who created it, with that person's permissions.

When a member is deactivated, all of their tokens are revoked at once. For integrations that must keep working when people leave, create a service account under Admin > Service accounts and make the token there.

## Rate limits

Each token can make 100 requests per minute. A request over the limit gets HTTP status 429 with error code ERR-4290 and a Retry-After header, which says how many seconds to wait before trying again.

To stay under the limit, use the batch endpoints, which change up to 100 tasks in one request, and wait for the number of seconds in Retry-After before you retry.

## Errors

Every error response has a code like ERR-4290 and a message. The full list is in "Error codes".
