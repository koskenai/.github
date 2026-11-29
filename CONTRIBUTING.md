# Contributing

Thank you for your help with the Kosken open source tools. This guide applies to all repositories of the koskenai organization, unless a repository has its own guide.

## Before you start

- For a question about Kosken or a tool, use [Kosken Community](https://github.com/orgs/koskenai/discussions).
- For a bug, open an issue in the repository of the tool. Give the version (`<tool> -version`), the server version and the output.
- For a large change, open an issue first. Then we can agree on the design before you write the code.
- For a security problem, do not open an issue. Read [SECURITY.md](SECURITY.md).

## Pull requests

1. Fork the repository and make a branch from `main`.
2. Keep each pull request to one change.
3. Run the checks of the repository. For the Go tools:

   ```bash
   gofmt -l .   # prints nothing
   go vet ./...
   go test ./...
   ```

4. Add a test for a bug fix or a new check when it is possible.
5. Write the user-facing text in Simplified Technical English: short sentences, active voice, no semicolons.
6. Open the pull request and say what changes and why.

A maintainer reviews each pull request. The CI must pass before the merge.

## License

When you send a contribution, you agree that it uses the license of the repository. For mytuner this is GPL-3.0-or-later. For pgtuner this is Apache-2.0.

## Conduct

All contributors follow the [code of conduct](CODE_OF_CONDUCT.md).
