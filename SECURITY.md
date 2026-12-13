# Security policy

## Scope

`qtmath` is an offline numerical library and the MCP server communicates over
the caller's standard input/output streams. It does not make network requests,
store credentials, or execute user-provided code.

## Reporting a vulnerability

Please do not open a public issue for a security vulnerability. Use GitHub's
private vulnerability reporting for this repository, or contact the maintainer
privately through the repository owner's GitHub profile. Include a minimal
reproduction, affected version, and impact. Do not include secrets or personal
data in the report.

## Safe use

The strategy checker is statistical analysis, not proof of a trading edge. Do
not connect this package directly to live order execution without independent
risk controls, input validation, limits, and paper-trading validation.
