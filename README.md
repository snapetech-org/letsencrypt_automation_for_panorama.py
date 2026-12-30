# Let’s Encrypt certificates for Panorama

[Review the script](letsencrypt_to_panorama.py) · [Prepare the inputs](#prepare-the-inputs) · [Check the result](#check-the-result) · [Security scanning](#security-scanning)

Use a spreadsheet to pair each domain with a Panorama template. The Python script requests a certificate with acme.sh, encrypts the private key and uploads the chain and key to Panorama.

> **Replacement can interrupt service.** The script deletes existing certificate entries before it uploads the new files. Save the previous configuration and key material securely and test recovery on a non-production template first.

## Prepare the inputs

1. Review the constants at the top of the script, including the spreadsheet path, management endpoint and API credentials. Keep credentials and working copies containing them out of Git.
2. Prepare a workbook **without a header**. Column A holds a domain and column B holds its matching template. Start with one row.
3. Check Python’s `pandas`, the Excel reader for your workbook and `requests`. Verify the local acme.sh account, validation method and OpenSSL installation. The upload step expects per-domain files under `~/.acme.sh/`.

## Check the result

Inspect the candidate configuration in Panorama. Compare the common name, issuer, expiry and template against the spreadsheet before deploying. If an upload fails, check whether the previous entry still exists before retrying. Treat logs, API output and generated keys as sensitive.

[Licence](LICENSE)

## Security scanning

Run scripts/security-scan-local.sh for local Semgrep Community Edition and applicable Trivy scans. Public GitHub Actions workflows run these scans on changes and weekly, alongside any existing CodeQL workflow. See [the scanning guide](docs/security-scanning.md) for offline setup and updates. Run scripts/install-security-hooks.sh once to enable the staged Semgrep pre-commit hook.
