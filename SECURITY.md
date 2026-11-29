# Security policy

## Report a vulnerability

Do not open a public issue for a security problem.

Use one of these channels:

- The private vulnerability report of the repository: Security, Report a vulnerability.
- Email to support@kosken.ai with "Security" in the subject.

Give the tool and its version, the steps that show the problem, and the effect. We reply within 3 working days. We tell you when the fix is ready, and we give you credit in the release notes if you agree.

## Supported versions

We fix security problems in the last minor release of each tool. Use the latest release from the releases page of the repository.

## Scope

mytuner and pgtuner connect to a database and only read from it. A problem where a tool changes data, sends data to a third party, or runs code from the server is in scope.
