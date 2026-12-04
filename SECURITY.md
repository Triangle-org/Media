# Security policy

## Supported versions

The latest published release is `v2.0.0`, which targets Triangle Engine 9 and Localzet Server 7. The earlier `v1.1.0` release targets Engine `^8.1`. Include the exact package and runtime versions in a vulnerability report.

## Report a vulnerability

Please report suspected vulnerabilities privately by emailing [security@localzet.com](mailto:security@localzet.com). Include the affected version, the relevant endpoint or configuration, and a minimal reproduction. Do not include real project tokens, uploaded private images, or production data.

## Deployment guidance

- Keep project registration disabled unless the application intentionally offers public registration.
- Protect upload and registration routes with application authentication or an appropriate reverse-proxy policy.
- Configure only trusted reverse proxies in the Engine request settings; forwarded client-IP headers are ignored for untrusted peers.
- Enable the plugin rate limiter and configure its backing cache before exposing public upload routes.
- Replace the example `image_uri`, use a private writable storage directory where possible, and restrict outbound network access from the server.
- Keep `ext-imagick` patched and apply conservative ImageMagick policy limits in addition to the per-request limits configured by the plugin.
- Treat project tokens as bearer credentials; do not place them in logs, public links, or analytics events.

The URL downloader blocks non-public destinations, pins a validated address, disables redirects and proxies, and enforces transfer limits. These controls do not replace network egress filtering or application-level authorization.
