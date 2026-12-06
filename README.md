# NEUON

NEUON is a Linux desktop assistant built with Java 21, JavaFX, and Groq. Its interface brings the chat, workspace, command output, and system monitor into one window. It also supports voice input and spoken replies.

![NEUON’s JavaFX window with its hardware monitor, sample workspace, and chat and command output panels](docs/screenshots/desktop.webp)

## Run on Linux

Install JDK 21 and Maven on a Linux machine with a graphical session. From the repository root:

```bash
mvn clean verify
mkdir -p ~/Desktop/workspace
export GROQ_API_KEY='<your Groq API key>'
mvn javafx:run
```

Enter a prompt and select **FIRE**. To use the microphone, select **SPEAK** or press **Ctrl+M**. The output panel shows replies, and the **STDOUT** and **STDERR** panels show command output. Automated tests run with `mvn test`.

## What you can do

- Chat from the JavaFX window and review the session's prompt history.
- Inspect files in the current workspace and use the assistant's file and shell tools.
- Monitor CPU, memory, disk, and network activity from the hardware panel.
- Use Vosk for speech input and listen to spoken responses.
- Keep long-term memory between sessions. NEUON stores it under `~/.neuon/LongTermMemory.json`.

## Project layout

| Path | Role |
|---|---|
| [pom.xml](pom.xml) | Maven dependencies and JavaFX launcher |
| [src/main/java/com/neuon/UI/](src/main/java/com/neuon/UI/) | Desktop UI, panels, and voice integration |
| [src/main/java/com/neuon/agent/](src/main/java/com/neuon/agent/) | Agent loop and orchestration |
| [src/main/java/com/neuon/core/](src/main/java/com/neuon/core/) | LLM client, message handling, and memory |
| [src/main/java/com/neuon/tools/](src/main/java/com/neuon/tools/) | Tool registry and handlers |
| [src/test/java/com/neuon/](src/test/java/com/neuon/) | JUnit tests |

Open [docs/architecture.html](docs/architecture.html) locally in a browser for the architecture overview. See [CONTRIBUTING.md](CONTRIBUTING.md) for the development workflow and [LICENSE](LICENSE) for the MIT terms.
