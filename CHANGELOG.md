# Changelog

## 1.0.2

- The README shows a phone login with a code on WhatsApp. The code is the same.

## 1.0.1

- A log file that did not belong into the package is gone. The code is the same.

## 1.0.0

- The `whatsapp` notification channel for approved templates.
- `ArabPhone`, a validation rule for the phone numbers of 22 Arab countries that rewrites them to E.164, and `PhoneNumber`.
- `Route::arabybotWebhook()` for signed webhooks, which become the event `WebhookReceived`.
- `WhatsApp::fake()` for tests.
