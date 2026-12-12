# lamha-portfolio

## Contact form (EmailJS)

The "Let's talk" form uses `@emailjs/browser@4`, loaded from jsDelivr (no build step).
Edit the `CONFIG` object at the top of the `<script type="module">` at the bottom of `index.html`:

- `SERVICE_ID`  – EmailJS dashboard → Email Services
- `TEMPLATE_ID` – EmailJS dashboard → Email Templates (variables: `from_name`, `reply_to`, `message`, `sent_at`)
- `PUBLIC_KEY`  – EmailJS dashboard → Account → General

The public key is meant to be public. Never add the private key to this site.
Until the placeholders are replaced, submitting shows the error message and logs a warning instead of sending.
