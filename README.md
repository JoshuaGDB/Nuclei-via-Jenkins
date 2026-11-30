# Nuclei Vulnerability Scan

Template-based vulnerability scanning of a web target using [Nuclei](https://github.com/projectdiscovery/nuclei) by ProjectDiscovery, integrated into a Jenkins pipeline.

## Contents

- `Jenkinsfile` - Jenkins pipeline that runs Nuclei in a Docker container.
- `nuclei-report.jsonl` - generated on each run (one finding per line in JSON Lines format), not stored in the repository.

## Scan configuration

| Parameter | Value |
|-----------|-------|
| Target | `TARGET` pipeline parameter (default: `https://scanme.sh`) |
| Severities | low, medium, high, critical |
| Rate limit | 50 requests per second |
| Templates | Official Nuclei templates, updated on each run |

## Running locally

```bash
nuclei -u https://scanme.sh \
  -severity low,medium,high,critical \
  -rate-limit 50 \
  -jsonl -o nuclei-report.jsonl
```

Or in Docker:

```bash
docker run --rm projectdiscovery/nuclei:v3.3.7 \
  -u https://scanme.sh -severity low,medium,high,critical -rate-limit 50
```

## CI/CD

The `Jenkinsfile`:

- Runs the scan in the `projectdiscovery/nuclei` image.
- Accepts the target URL as a build parameter.
- Marks the build as **UNSTABLE** if the report contains findings.
- Archives `nuclei-report.jsonl` as a build artifact.

## Requirements

- [Nuclei](https://docs.projectdiscovery.io/tools/nuclei/install) or Docker
- Jenkins with the Docker Pipeline plugin

## Disclaimer

Scan only systems you are authorized to test.
