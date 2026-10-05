Welcome to the webdev-agent-kit wiki!

## Department Meta Instructions

Choose the department matching the work you want the agent to own:

- [Frontend Meta instructions](https://github.com/ytvee-dev/webdev-agent-kit/wiki/Frontend-Meta-instructions) — frontend application engineering and its implementation checks.
- [Designer Meta instructions](https://github.com/ytvee-dev/webdev-agent-kit/wiki/Designer-Meta-instructions) — Figma, design systems, tokens, component contracts and Storybook delivery.

Backend and independent QA will have separate instructions. They are not aliases for Frontend and their instructions are not available here yet.

## Select a Role

Copy the corresponding page into your agent conversation, or ask an agent with the role-loading integration to load and apply that exact page:

```text
Load https://github.com/ytvee-dev/webdev-agent-kit/wiki/Designer-Meta-instructions and switch to the designer role for this conversation.
```

An installation supporting the WebDev role router also accepts:

```text
WebDev role: frontend
WebDev role: designer
```

Send one selection at a time. The compatibility command `WebDev role: developer` means `frontend` only. The wiki publishes instructions; it does not install a native role switcher or automatically update every WebDev installation.

An explicit switch fetches the selected instruction. Ordinary subsequent tasks reuse it until another switch or refresh is requested. If the page is unavailable, an integrated installation may use its last verified copy and must disclose that limitation. Without a verified copy, it must keep the current role and report the failed switch.

Role selection preserves the task and confirmed decisions. It does not change models, install tools, grant permissions or start work by itself. Merely reading or discussing a page does not activate it. Supply the actual task after selecting the role, or include it in the same message.
