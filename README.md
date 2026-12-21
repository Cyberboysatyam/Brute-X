# Brute-X

A 2023 project about automated password guessing, with shell and Python files. The earlier documentation made claims about speed and platform support without providing reproducible benchmarks.

> [!WARNING]
> Attempts against live accounts can lock people out and expose credentials. Do not run these scripts against accounts or supply real passwords.

## What to look for in authentication logs

- **Repeated failures on one account** can signal a guessing attempt or a client with an outdated password.
- **Failures across many accounts** warrant checking whether they share a source or a time window.
- **A successful sign-in after a burst of failures** is worth confirming with the account owner.

For systems you maintain, limit repeated sign-in attempts, support multifactor authentication and keep passwords out of logs.

## License

[MIT License](./LICENCE) · Copyright © 2023 Cyber-D{~Satyam}
