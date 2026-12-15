# php-backup

Composer library (`horkimhab/php-backup`) that dumps a database, compresses and
encrypts the dump, and uploads it to Telegram or Amazon S3 (or S3-compatible
storage). Published on Packagist from the `main` branch of
github.com/HORKimhab/php-backup.

## Layout

- `src/` — library code, PSR-4 namespace `HorKimhab\PhpBackup\`
- `tests/` — PHPUnit tests, namespace `HorKimhab\PhpBackup\Tests\`
- `composer.json` — must stay at the repo root on `main`; Packagist reads it from there

## Pipeline

1. **Dump** — shell out to `mysqldump` / `pg_dump` via `proc_open` with
   arguments passed as an array, never an interpolated shell string. Pass
   passwords through env vars (`MYSQL_PWD`, `PGPASSWORD`), not argv.
2. **Compress** — gzip (`ext-zlib`), streamed; never load a whole dump into memory.
3. **Encrypt** — `ext-openssl`, AES-256-GCM, random IV per file, key derived
   from a user passphrase. Store IV/salt/tag in a file header so the file is
   self-describing. Ship a matching decrypt path and test the round trip.
4. **Upload** — one class per destination behind a shared interface:
   - Telegram: Bot API `sendDocument` via Guzzle multipart. Bot uploads are
     capped at 50 MB, so split larger files into parts.
   - S3: `aws/aws-sdk-php` is a `suggest`, not a hard dependency. Check the
     class exists and throw a clear exception telling the user to install it.
5. **Cleanup** — delete temp files in `finally`, even when a step fails.

## Rules

- PHP `^8.1`; use `declare(strict_types=1);`, typed properties, readonly where possible.
- No comments or docstrings in code.
- Never log or put in exception messages: DB passwords, encryption keys,
  bot tokens, AWS secrets.
- Add a dependency only when needed; heavy SDKs go in `suggest`.
- Run `composer validate --strict` after any change to `composer.json`.

## Commands

- `composer install`
- `composer test`
- `composer validate --strict`

## Releasing

Packagist versions come from git tags (`v1.2.0`). Don't add a `version` field
to `composer.json`.

## Git

- Conventional Commits: `feat(s3): add multipart upload`.
- Branches: `<type>/<short-kebab-description>`; don't commit straight to `main`.
