# Security Policy

## Reporting a vulnerability

Please do not publish exploitable details in public issues. Contact the repository maintainer privately through GitHub Security Advisories.

## Deployment checklist

- Configure Firebase App Check for the production domain.
- Enforce Firestore Security Rules; never rely on client-side checks.
- Restrict crowd level values to `low`, `mod` and `high`.
- Validate station and coach indexes, timestamps and payload sizes.
- Add abuse controls and quotas; browser-generated identifiers are not authentication.
- Review Firestore rules and App Check metrics before enabling public writes.
- Keep server-side credentials out of this repository.