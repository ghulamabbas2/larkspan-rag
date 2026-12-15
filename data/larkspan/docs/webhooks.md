# Webhooks

A webhook sends an HTTP request to your server whenever something happens in Larkspan, for example when a task is created or a ticket is solved. Create webhooks under Admin > Webhooks.

## Checking the signature

Each webhook has a signing secret. Larkspan signs every delivery with that secret and puts the signature in the X-Larkspan-Signature header. The signature is an HMAC-SHA256 of the request body. Your server should compute the same signature with its copy of the secret and reject the request if the two don't match.

## ERR-4012: webhook signature verification failed

ERR-4012 means your server rejected our deliveries because the signatures didn't match. Almost always, the signing secret on your server is not the one Larkspan uses.

This happens most often right after someone rotates the secret. When you click "Rotate secret", the old secret stops working at once, so update the secret on your server straight away.

## Retries

If your server doesn't answer with a 2xx status within 10 seconds, Larkspan retries the delivery up to 5 times over the next hour. After that, the delivery is marked as failed and you can resend it from Admin > Webhooks > Deliveries.
