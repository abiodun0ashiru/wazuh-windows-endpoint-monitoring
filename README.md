# Sanitized Configuration Examples

This directory contains educational configuration examples derived from the Wazuh home lab implementation.

## Configuration Files

| File | Purpose |
|---|---|
| ossec-client-sanitized.xml | Windows agent communication and event collection example |
| dashboard-tls-sanitized.yml | Selected dashboard SSL/TLS configuration |
| dashboard-cert-extensions.cnf | TLS certificate identity and key usage extensions |

## Security Considerations

These files contain selected and sanitized configuration settings.

They are not complete production-ready configuration files and should not be used to overwrite an existing Wazuh installation.

The following sensitive information is intentionally excluded:

- Private certificate keys
- Certificate Authority signing keys
- Wazuh agent enrollment keys
- API credentials
- User passwords
- Authentication tokens
- Unredacted configuration backups

The configuration examples demonstrate the implementation decisions documented throughout the project.

[Return to Project Overview](../README.md)
