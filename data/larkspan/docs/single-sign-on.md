# Single sign-on (SSO) with SAML

Single sign-on lets your team sign in to Larkspan with your company's identity provider instead of a Larkspan password.

## Supported identity providers

Larkspan supports SAML 2.0 with Okta, Microsoft Entra ID, Google Workspace and OneLogin. Other SAML providers usually work but aren't tested by us.

## Setting it up

1. In Larkspan, go to Admin > Security > Single sign-on and copy the ACS URL and the Entity ID.
2. In your identity provider, create a SAML app and paste those two values.
3. Copy the provider's metadata URL back into Larkspan and click Test.
4. When the test succeeds, turn on "Require SSO" if you want to switch off password sign-in.

## ERR-4031: SSO assertion expired

ERR-4031 means the sign-in message from your identity provider (the SAML assertion) arrived after it had already expired. Larkspan accepts an assertion for 5 minutes after the time written inside it.

The usual cause is a server clock that is out of sync. Ask the person who runs your identity provider to sync its clock with an internet time server (NTP). If you run the identity provider yourself, check the clock on that server first.
