> Source: moved verbatim on 2026-12-29 from *Harnessing the Horse* manuscript `chapters/ch04-foundations.md` lines 198–256 (commit 3cb6f9f), when the restructured book cut it from the text.

### Reference Configuration with Annotations

The following configuration illustrates structural guardrails for an agentic workflow. **Treat it as illustrative pseudocode, not copy-paste configuration**: the permission names below describe *categories of operations*, and the exact syntax of permission rules differs by tool and version (Claude Code, for example, expresses rules as tool-and-command patterns). Consult your tool's current permission schema when implementing; the categories and rationale transfer directly.

```jsonc
// .claude/settings.json — ILLUSTRATIVE PSEUDOCODE
{
  "permissions": {
    "allow": [
      // READ operations: the agent needs to understand the codebase
      "read",           // Read any file in the project
      "inspect_git",    // View git status, log, diff -- read-only git

      // WRITE operations: the agent needs to produce code
      "write",          // Create or modify files
      "edit",           // Edit existing files (some tools distinguish
                        //   write from edit)

      // VERIFY operations: the agent needs to validate its output
      "test",           // Run the project's test suite
      "lint",           // Run linters and static analysis
      "build",          // Compile or bundle the project
      "type_check"      // Run type-checking (tsc, mypy, etc.)
    ],

    "deny": [
      // DESTRUCTIVE operations: the agent must not destroy state
      "rm -rf",         // Recursive force-delete. No legitimate
                        //   agentic use case.
      "git clean -fdx", // Deletes untracked files. Irreversible in
                        //   the wrong context.

      // PUBLICATION operations: the agent must not publish artifacts
      "git push",       // Pushing is a human decision. The agent
                        //   generates; the human publishes.
      "git merge",      // Merging is a human decision. Separates
                        //   generation from integration.
      "npm publish",    // Publishing a package is irreversible.
      "docker push",    // Publishing an image is irreversible.
      "twine upload",   // Publishing to PyPI is irreversible.

      // EXECUTION-FROM-UNTRUSTED-SOURCE operations
      "curl | sh",      // Downloading and executing arbitrary scripts
      "curl | bash",    //   from the internet is the canonical supply
      "wget | sh",      //   chain attack vector.
      "wget | bash",

      // PRIVILEGE ESCALATION operations
      "sudo",           // The agent should never need root privileges.
      "chmod 777",      // World-writable permissions are never correct.
      "chown"           // Ownership changes require human judgment.
    ]
  }
}
```

The allow list is intentionally narrow: exactly the operations an agent needs to generate and validate code. The deny list covers the categories that are destructive, irreversible, or security-sensitive.

Note what is *not* on the allow list: network requests to arbitrary URLs, package installation, service restarts, environment variable modification, database access. These may be necessary for specific tasks, but they should be granted per-session with explicit justification, not blanket-allowed in project configuration. The default posture is deny. Exceptions are documented.
