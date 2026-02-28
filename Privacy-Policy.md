## Privacy Policy

### Data Collection and Storage

This tool is designed with privacy as a core principle. The application:

- **Does not collect any personal data** from users or their clients
- **Does not transmit data to external servers** — all processing occurs locally on your Mac
- **Does not use analytics or tracking services**
- **Does not require internet connectivity** to function

### Local Data Storage

All client data, documents, and sensitive information are stored locally on your Mac in an encrypted SQLite database. The encryption key is derived from:

1. Your login password
2. A hardware-bound key stored in macOS Keychain
3. PBKDF2 with 100,000 iterations

### Document Processing

When you import documents for verification:
- Documents are encrypted immediately upon import
- Data extraction is performed locally using Vision Language Models running on your device (via LM Studio)
- Original documents can be securely shredded after processing
- All document access is logged in the tamper-evident audit trail

### User Authentication

- Passwords are hashed using Argon2id (64MB memory, 3 iterations)
- Optional TOTP-based two-factor authentication is available
- Sessions automatically lock after 15 minutes of inactivity

### Third-Party Services

KYC Tool does not integrate with any third-party services or cloud platforms. Optional local AI processing requires LM Studio, which runs entirely on your machine.

### Data Retention

You have full control over all data. The application provides:
- Secure backup creation with encryption
- Complete data export capability
- Secure deletion with multi-pass file shredding

### macOS Keychain Integration

The application uses macOS Keychain for secure storage of:
- Database encryption key material
- Recovery keys for encrypted backups

### Contact

For privacy concerns or questions about data handling, please contact the developer through the Mac App Store.

---