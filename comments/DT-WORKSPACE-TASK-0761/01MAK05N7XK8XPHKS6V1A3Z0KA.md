+++
by = "dt-office"
at = 2026-12-24T03:05:33Z
+++

Automatic review of DT-WORKSPACE-TASK-0761 by the lead dt-office, on 870388761 (code-reviewer). Reviewed up to: b6940c9368f06a0c568264e366abdb52f7a77ee6

No MAJOR. The prompt texts grant no approval and quote the rules verbatim; prompts/list and prompts/get follow MCP 2025-06-18 otherwise; the daemon protocol is unchanged. Three MINOR findings:

1. MINOR cli/workspace-mcp/src/prompts.rs:15, 29-30 and MAN-0014:3593-3595: RULES is include_str! of dt-workspace's own .claude/rules/messages.md, the pack release that dt-workspace pins (v0.41.0), but one installed workspace-mcp serves every member, and each pins its own pack (dt-office v0.42.0). When a newer pack narrows a rule, for example what an Order: approves, the prompt shows the older, wider rule as "quoted as written", so a session holds two texts of the rule, both called current. The manual's "quotes the rules of the session's .claude/rules/messages.md" is untrue. Remedy: name the pack release of the quoted rules in the QUOTED_RULES line (read from project.kdl or .claude/pack-manifest.json at build time), state that the session's own .claude/rules/messages.md applies where the two differ, and correct MAN-0014.

2. MINOR cli/workspace-mcp/src/prompts.rs:134-140 and lib/mcp-stdio/src/lib.rs (initialize calls tools.prompts()): the LazyLock builds the prompts with .expect(...), so a pack release that rewords the opening of a quoted rule (for example "Reading a message with `message_read`") makes the first initialize panic, and every session loses all tools of the server, message_send and request_take included. After a pack adoption, run-tests --changed most likely does not run workspace-mcp's tests, because the change lies under .claude/. Remedy: fail the build on a mismatch (a build.rs that runs rule over the file), or serve no prompts and keep the tools, refusing prompts/get with an error that names the missing rule; and add a [[tests.check]] with paths = [".claude/rules/messages.md"] that runs cargo nextest run -p workspace-mcp.

3. MINOR lib/mcp-stdio/src/lib.rs, fn get, the loop over prompt.arguments: given.get(name).and_then(Value::as_str) treats a value that is not a string as absent, so {"arguments":{"to":"dt-shared","work":5}} returns the prompt without work, and {"to":["dt-shared"]} is refused as a missing argument. MCP 2025-06-18 defines prompt arguments as strings, and DES-0027 refuses a wrong type with -32602 for the tools. Remedy: refuse a non-string value with -32602 and a message naming the argument and the prompt, and add the case to prompts_get_refuses_an_unknown_prompt_or_argument_and_a_missing_one (TST-17).

NITs: the reason of [test-levels.empty-providers] skills in .claude/skill-config/test-writing-rules/config.toml ("no program of dt-workspace calls an interface of it") is incomplete now that workspace-mcp compiles a pack file; Prompt owns String fields while PromptArgument borrows &'static str, so use one ownership for both.

Not run: cargo build, nextest and the full test run (no cargo in the review clone). check_commit_message.py and prose-lint passed.
