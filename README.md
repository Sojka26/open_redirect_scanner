
# Open Redirect Scanner

A lightweight Python tool for passive identification of potential
Open Redirect vulnerabilities (CWE-601) from ProjectDiscovery
Katana output.

## Features

- Supports Katana plain-text and JSONL output.
- Reads URLs from standard input (stdin).
- Supports real-time input processing.
- Identifies common redirect-related parameters.
- Automatically deduplicates findings.
- Requires no external Python dependencies.

## Requirements

- Python 3.8+
- ProjectDiscovery Katana output

## Project Structure

    open-redirect-scanner/
    ├── scanner.py
    └── README.md

## Usage

### Process plain-text output

    python3 scanner.py < katana.txt

### Process JSONL output

    python3 scanner.py < katana.jsonl

### Save results

    python3 scanner.py < katana.txt | tee results.txt

## Example Output

    [POTENTIAL] https://example.com/login?next=/dashboard
      Parameter: next

## Supported Parameters

| Parameter       | Supported |
|-----------------|-----------|
| redirect        | Yes       |
| redirect_uri    | Yes       |
| redirect_url    | Yes       |
| next            | Yes       |
| return_url      | Yes       |
| continue        | Yes       |
| destination     | Yes       |
| callback        | Yes       |
| goto            | Yes       |
| forward         | Yes       |
| url             | Yes       |

Additional redirect-related parameters are defined
in the REDIRECT_PARAMS constant.

## How It Works

1. Reads Katana output line by line.
2. Extracts URLs from plain text or JSONL.
3. Parses URL query parameters.
4. Matches parameters against known redirect-related names.
5. Removes duplicate findings.
6. Prints potential vulnerabilities.

## Limitations

This tool performs passive detection only.
It does not send HTTP requests, inject payloads,
or confirm actual Open Redirect vulnerabilities.

Findings require manual validation in an authorized
testing environment.

## Disclaimer

This project is intended for educational purposes
and authorized security assessments only.

Only analyze applications that you own or have
explicit permission to test.

## References

- https://cwe.mitre.org/data/definitions/601.html
- https://github.com/projectdiscovery/katana
- https://owasp.org/www-community/attacks/Unvalidated_Redirects_and_Forwards
