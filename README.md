# Arm MCP Gemini CLI extension

Use `/arm-migration` to migrate an x86 project to Arm. This extension requires Arm MCP Server 4.0.0 or later. Docker runs the server for documentation search and skill instructions. Gemini CLI runs analysis commands in the shell where you opened the project.

## Set up the extension

Start Docker. For a new installation, run the following command in a terminal.

```sh
gemini extensions install https://github.com/arm/arm-mcp-gemini
```

If you already installed the extension, run `gemini extensions update arm-mcp-gemini`. To test a local checkout, use `gemini extensions link /path/to/arm-mcp-gemini`.

Start or restart Gemini CLI in your project and run `/mcp`. Check that `arm_mcp_server` is connected and lists `knowledge_base_search` as its only tool. The [manifest](gemini-extension.json) pulls `armlimited/arm-mcp:latest` at startup. If you still see the old tools, check the server version and look for duplicate Arm MCP entries in your Gemini settings.

## Migrate a project

Run `/arm-migration` and provide the target CPU and operating system if Gemini asks. The workflow uses `knowledge_base_search` for Arm documentation and loads the skills relevant to the project.

| Skill | Purpose |
| --- | --- |
| `arm-migrate-ease-scan` | Check source files and Dockerfiles for portability issues |
| `arm-container-inspect` | Verify that an image tag or digest supports the target platform |
| `arm-assembly-analyze` | Analyze assembly for a specific CPU |

Skills supply instructions. You can load a skill from its MCP resource or select its prompt in Gemini CLI, for example `/arm-migrate-ease-scan`. If only tools are available, [install or attach the skills locally](https://github.com/arm/mcp/blob/main/docs/skills.md#installing-the-same-skills-locally). Check the command prerequisites in your shell and review scan reports against the source.

## Changes in 4.0.0

The extension no longer requests project or SSH paths or mounts them into Docker. The only bundled custom command is `/arm-migration`. For runtime profiling, configure [Arm Performix](https://learn.arm.com/install-guides/performix/) separately.
