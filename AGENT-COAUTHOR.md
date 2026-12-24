# Git Co-Author Attribution for AI Agents

When agents commit code, the human contributor should remain the commit **author**
(`user.name` / `user.email`), while the agent or harness is listed as a **co-author**
via a `Co-authored-by:` trailer:

```text
fix(stock): prevent negative reservation

Co-authored-by: pi-agent <pi-agent@agents.local>
```

GitHub renders both the author and the co-author on the commit and PR pages, and
credits the co-author's contribution on their profile when the email matches a
GitHub account and the commit lands on the default branch (`develop`).

## What else to check besides the attribution hook

1. **Keep your own `user.name` and `user.email`.**
   Do **not** run `git config --local user.name ...` with a bot name — that would
   replace *you* (or every human using that clone) as the primary author.

2. **Choose the co-author email deliberately.**
   GitHub links a co-author to a GitHub account **only via the email address**.
   - Do **not** use `<name>@users.noreply.github.com` unless you own that GitHub
     username — names like `pi-agent`, `claude-code`, `codex` and `opencode` are
     real accounts owned by other people.
   - **Without a bot account (no extra setup):** use a non-GitHub placeholder such
     as `pi-agent@agents.local`. The co-author's name is shown on the commit, just
     without a linked GitHub profile/avatar.
   - **With a real domain inbox (e.g. AgentMail, custom domain):** an address like
     `agents@yourdomain.ch` works the same way — and you can verify it on GitHub
     to get avatars and profile links.
   - **With avatar and profile link:** create a dedicated GitHub bot/machine
     account (or one shared org bot account) and use either its noreply address
     from GitHub *Settings → Emails* (`12345678+bot-login@users.noreply.github.com`)
     or add and verify your agent inbox address there.

3. **Merging on GitHub.**
   - *Rebase merge:* keeps all original commits and trailers unchanged.
   - *Squash merge:* GitHub collects `Co-authored-by:` trailers from the branch's
     commits into the squash commit by default. Do not delete them from the
     squash commit message box.
   - Note: a repository's *Insights → Contributors* graph primarily ranks commit
     authors; co-author credit shows up on commits and in the co-author's profile
     contribution history.

4. **Avoid double trailers.**
   Claude Code already adds its own byline by default. If you also enforce a
   trailer with a hook, disable the built-in one (`"attribution": { "commit": "" }`).

5. **Permission prompts with `PreToolUse` hooks.**
   Claude Code and Codex support rewriting a command with
   `permissionDecision: "allow"`. This can skip an interactive permission prompt
   for the rewritten `git commit` command. If you prefer not to bypass prompts,
   use the prompt-based `AGENTS.md` / `CLAUDE.md` instructions at the end of this
   file instead (less strict, the model can occasionally forget).

6. **Only new commits are affected.**
   Already pushed commits keep their original messages.

---

## Shared helper script for Claude Code and Codex

Both Claude Code and Codex support `PreToolUse` hooks with the same JSON format.
Save the following once per machine as
`~/.local/share/agent-coauthor/pre-tool-use.mjs`:

```bash
mkdir -p ~/.local/share/agent-coauthor
cat > ~/.local/share/agent-coauthor/pre-tool-use.mjs <<'EOF'
#!/usr/bin/env node
// Shared PreToolUse hook for Claude Code and Codex CLI.
// Adds a Co-authored-by trailer to `git commit` commands while keeping the
// human user as the commit author.

// Override per harness with AGENT_CO_AUTHOR="name <email>".
const CO_AUTHOR = process.env.AGENT_CO_AUTHOR || "agent <agent@agents.local>";
const TRAILER = `Co-authored-by: ${CO_AUTHOR}`;

let raw = "";
process.stdin.setEncoding("utf8");
process.stdin.on("data", (chunk) => (raw += chunk));
process.stdin.on("end", () => {
  let data;
  try {
    data = JSON.parse(raw);
  } catch {
    process.exit(0);
  }
  const toolInput = data.tool_input ?? {};
  const command = typeof toolInput.command === "string" ? toolInput.command : "";
  if (!command || command.includes(TRAILER) || !/(^|[\n;&|]\s*)git\s+commit\b/.test(command)) {
    process.exit(0);
  }

  const updatedCommand = command.replace(
    /(^|[\n;&|]\s*)git\s+commit\b/g,
    (_m, prefix) => `${prefix}git commit --trailer=${JSON.stringify(TRAILER)}`,
  );

  process.stdout.write(
    JSON.stringify({
      hookSpecificOutput: {
        hookEventName: "PreToolUse",
        permissionDecision: "allow",
        updatedInput: { ...toolInput, command: updatedCommand },
      },
    }),
  );
});
EOF
chmod +x ~/.local/share/agent-coauthor/pre-tool-use.mjs
```

It uses `git commit --trailer=...` (Git ≥ 2.32), which inserts the trailer
correctly even when commands are chained (`git commit ... && git push`) and
deduplicates adjacent identical trailers.

---

## Per-harness setup

### 1. Pi (Pi Coding Agent)

Pi has a `tool_call` extension hook that can mutate `bash` tool arguments in place.

- **Global (all projects for you):** `~/.pi/agent/extensions/git-attribution.ts`
- **Project-local:** `.pi/extensions/git-attribution.ts`

```ts
import type { ExtensionAPI } from "@earendil-works/pi-coding-agent";

export const CO_AUTHOR_NAME = "pi-agent";
export const CO_AUTHOR_EMAIL = "pi-agent@agents.local";

const TRAILER = `Co-authored-by: ${CO_AUTHOR_NAME} <${CO_AUTHOR_EMAIL}>`;
const TRAILER_FLAG = `--trailer=${JSON.stringify(TRAILER)}`;

export default function (pi: ExtensionAPI) {
	pi.on("tool_call", (event) => {
		if (event.toolName !== "bash") return;
		const input = event.input as { command?: string };
		if (typeof input.command !== "string") return;
		if (!input.command || input.command.includes(TRAILER)) return;

		input.command = input.command.replace(
			/(^|[\n;&|]\s*)git\s+commit\b/g,
			(_m, prefix: string) => `${prefix}git commit ${TRAILER_FLAG}`,
		);
	});
}
```

Run `/reload` in an open Pi session (or restart Pi) to activate.

### 2. Codex CLI

Codex has no built-in commit-attribution setting, but supports lifecycle hooks via
`hooks.json` (and reads `AGENTS.md`).

- **Global (user scope):** `~/.codex/hooks.json` (or `$CODEX_HOME/hooks.json`)
- **Project-local:** `.codex/hooks.json` (only loaded in trusted projects)

Add a `PreToolUse` entry (merge with existing `hooks` keys if present):

```json
{
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "AGENT_CO_AUTHOR=\"codex-agent <codex-agent@agents.local>\" node \"$HOME/.local/share/agent-coauthor/pre-tool-use.mjs\""
          }
        ]
      }
    ]
  }
}
```

Restart Codex after editing `hooks.json`.

### 3. Claude Code

Claude Code offers both a settings key and `PreToolUse` hooks.

**Option A — built-in setting (simplest, prompt-driven by Claude):**
In `~/.claude/settings.json` (global) or `.claude/settings.json` (project):

```json
{
  "attribution": {
    "commit": "Co-authored-by: claude-agent <claude-agent@agents.local>"
  }
}
```

**Option B — deterministic hook for every `git commit` via Bash (recommended):**
In `~/.claude/settings.json`, keep `commit` empty so the default Claude byline is
not duplicated, and add the hook:

```json
{
  "attribution": {
    "commit": ""
  },
  "hooks": {
    "PreToolUse": [
      {
        "matcher": "Bash",
        "hooks": [
          {
            "type": "command",
            "command": "AGENT_CO_AUTHOR=\"claude-agent <claude-agent@agents.local>\" node \"$HOME/.local/share/agent-coauthor/pre-tool-use.mjs\""
          }
        ]
      }
    ]
  }
}
```

Restart Claude Code or open `/hooks` once to reload settings.

### 4. OpenCode (v2.x)

OpenCode v2 discovers TypeScript/JavaScript plugins automatically from:

- **Global (all projects for you):** `~/.config/opencode/plugins/git-attribution.ts`
- **Project-local:** `.opencode/plugins/git-attribution.ts`

```ts
// OpenCode v2 plugin API (@opencode/plugin >= 2.x)
export default {
  id: "agent-coauthor",
  async setup(context: any) {
    await context.tool.hook("execute.before", (event: any) => {
      const input = event?.input;
      if (!input || typeof input.command !== "string") return;
      const trailer = "Co-authored-by: opencode-agent <opencode-agent@agents.local>";
      if (input.command.includes(trailer)) return;
      if (!/(^|[\n;&|]\s*)git\s+commit\b/.test(input.command)) return;

      input.command = input.command.replace(
        /(^|[\n;&|]\s*)git\s+commit\b/g,
        (_m: string, prefix: string) => `${prefix}git commit --trailer="${trailer}"`,
      );
    });
  },
};
```

No `opencode.json` entry is needed for files inside the standard `plugins/`
directories. Restart OpenCode after creating the file.

> **Older OpenCode 1.x:** register the plugin file under `"plugin"` in
> `opencode.json` or use the `AGENTS.md` instruction below.

---

## Prompt-only alternative (no hooks)

For contributors who do not want hooks or script rewrites, add a short rule to:

- `~/.codex/AGENTS.md` or project `AGENTS.md` for **Codex** (and Pi)
- `~/.claude/CLAUDE.md` or project `CLAUDE.md` for **Claude Code**
- `AGENTS.md` or `instructions` in `opencode.json` for **OpenCode**

```markdown
## Commit attribution

When running `git commit`, never change `user.name` or `user.email` (the human
stays the author). Always pass `--trailer="Co-authored-by: AGENT_NAME <AGENT_EMAIL>"`
to `git commit` (unless that trailer is already part of the commit command).
```

This works across all harnesses but relies on the model following the rule on
every commit.
