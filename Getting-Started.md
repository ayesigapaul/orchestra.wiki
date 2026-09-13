# Getting Started

From a fresh clone to a passing local stack. The versions live in
[`tech-stack.md`](https://github.com/ayesigapaul/orchestra/blob/main/docs/10-architecture/tech-stack.md)
section 1.1, and the exact commands CI runs are in
[`CLAUDE.md`](https://github.com/ayesigapaul/orchestra/blob/main/CLAUDE.md#commands). This page only
puts them in order.

1. **Install the pinned toolchain.** You need Node.js, pnpm, uv and Docker with Compose, at the
   versions `tech-stack.md` pins rather than whatever is installed. uv runs through its pinned
   version with `uvx uv@<version>`.
2. **Set up commit signing.** `main` accepts only signed commits, and a signing key is registered
   with GitHub separately from an authentication key. See
   [`CONTRIBUTING.md`](https://github.com/ayesigapaul/orchestra/blob/main/CONTRIBUTING.md#signed-commits).
3. **Run the documentation checks.** Use the commands under "Run exactly what CI runs" in
   `CLAUDE.md`, in that order.
4. **Test a service alone,** from its own directory and lockfile. Its README has the commands:
   [Gateway](https://github.com/ayesigapaul/orchestra/blob/main/services/gateway/README.md) or
   [Tenant User Management](https://github.com/ayesigapaul/orchestra/blob/main/services/tenant-user-management/README.md).
5. **Bring up the local stack** with `infra/compose/smoke.sh`. It builds and starts everything, then
   proves the path end to end. See
   [`infra/compose/README.md`](https://github.com/ayesigapaul/orchestra/blob/main/infra/compose/README.md).
6. **Try the API.** Import a document from
   [`docs/30-protocol/openapi/`](https://github.com/ayesigapaul/orchestra/tree/main/docs/30-protocol/openapi)
   into Postman, Insomnia or Bruno. Its README explains how to get a token from the local Keycloak.

## When something costs you time

Read the "Gotchas that have already cost time" section of `CLAUDE.md` first. If your problem is not
there, and a note would have saved you the time, add the note to `CLAUDE.md`, not to this wiki.
