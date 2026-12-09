# xai repository hardening

## Native transport result verification

Reviewed this boundary on `main` at `d772b0630fedf5bfd96104f1975e2b31004ad354`. When a native transport returned a plain dictionary, the Result match did not handle that value. The public method returned no usable failure envelope and the fixture failed when it tried to read the result. The request boundary now checks for a Result before matching and uses its established failure shape.

The added test failed with an invalid index operation before the change. The offline release gate passed 14 tests afterward on Kujo 1.10.0 with the SDK source at the manifest pin. `git diff --check` passed. No live calls or performance measurements were needed for this error-path correction.

## Provider and package verification

Default branch baseline `d772b0630fedf5bfd96104f1975e2b31004ad354`. Verified implementation `30feae88350e2f12226e38574d2fd7d8b4a9adfd`. Reviewed native chat and model listing, SDK chat and stream hooks, public shims, fixtures, example, manifest and release scripts.

The native request boundary now rejects a non-Result transport reply. Streaming parses original event frames before sanitizing diagnostic output, and JSON receipts preserve numeric and boolean literals. Native regression fixtures first failed on an absent failure envelope, a malformed decoded stream or a changed JSON body.

The manifest now pins AI SDK to `2295433e185e117106c9c90a1e10b5eba937955a`, the peeled GitHub commit of v1.1.0. This keeps the same dependency content if a tag moves. A fresh local Kennel consumer installed and validated the package, used that exact SDK commit in its lockfile, and passed the installed consumer smoke (2/2). The installed manifest and native source matched the verified checkout.

The provider validates HTTPS, credentials and transport responses, disables redirects and caps native response size. Error and success fixtures cover redaction. Stream parsing is buffered and tool fragment indexes are bounded. Provider driver hooks are pure and leave prompt assembly and retry policy to the caller or SDK. There is no local state, worker queue, MCP server or generated output. Public entry points, tool metadata and provider options retain their existing contracts. No performance improvement is claimed.

`bash scripts/release_quality_gate.sh` passed 16 tests and the VM smoke on Kujo 1.4.0 and 1.10.0 using the exact SDK source at the manifest pin. `git diff --check` passed. The changes were verified offline and through local package installation. Live requests and publication of a new public tag were outside this pass.
