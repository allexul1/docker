# Test Email Addresses for Bounce Testing

## Soft Bounce Test Addresses

Use these email addresses in your tests to simulate soft bounce scenarios:

### Amazon SES Simulator
- **Email**: `softbounce@simulator.amazonses.com`
- **Behavior**: Always generates a soft bounce response
- **SMTP Response**: 450 4.2.1 Mailbox temporarily unavailable

### MailHog / MailPit (Local Testing)
If you're running a local mail testing server, you can configure it to soft bounce on specific addresses:
- Pattern: `softbounce+*@example.com`

### Ethereal Email (ethereal.email)
Create temporary test accounts at https://ethereal.email for testing

## What is a Soft Bounce?

A soft bounce is a temporary email delivery failure. Common causes:
- Mailbox full
- Server temporarily unavailable
- Message too large
- Temporary network issues

Soft bounces typically return SMTP codes in the 4xx range (450, 451, 452).

## Usage Example

```bash
# When testing email functionality, use:
TO_EMAIL="softbounce@simulator.amazonses.com"
```

## Note

**Amazon SES Simulator** is the most reliable option for testing soft bounces without needing any additional infrastructure. It works with any mail server that can reach AWS SES endpoints.
