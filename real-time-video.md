Markdown

# Project Plan: Real-Time Video Translation System

**Version:** 1.0
**Frontend:** Angular 20.3 (Zoneless/Signals)
**Backend:** Node.js Custom MCP Server
**Architecture:** Event-Driven / Agentic

---

## 1. Executive Summary

This project aims to build a low-latency, context-aware video translation system. Unlike traditional pipelines that hardcode API calls, this system utilizes the **Model Context Protocol (MCP)**. This allows an AI Agent to orchestrate tools for transcription and translation dynamically, maintaining context (memory) of the video stream for higher-quality subtitles.

The frontend leverages **Angular 20.3** to utilize the latest Zoneless architecture, ensuring that high-frequency subtitle updates do not trigger unnecessary Change Detection cycles, resulting in smooth video playback.

---

## 2. System Architecture

The system is divided into three distinct layers:

1.  **Presentation Layer (Client):** Handles media capture, UI rendering, and streaming.
2.  **Orchestration Layer (Middleware):** Manages WebSockets, audio buffering, and AI Agent state.
3.  **Capability Layer (MCP Server):** A standardized server exposing "Tools" (Transcribe, Translate) and "Resources" (Context Memory).

### Architectural Diagram (Mermaid)

```mermaid
graph TD
    subgraph Client [Angular 20.3 Frontend]
        UI[Video Player & Subtitle Overlay]
        Media[MediaRecorder API]
        SocketC[Socket.io Client]
    end

    subgraph Middleware [Node.js Orchestrator]
        SocketS[Socket.io Server]
        Buffer[Audio Buffer Strategy]
        Agent[AI Agent / LLM Client]
    end

    subgraph Backend [MCP Server]
        MCPS[MCP Host Process]
        Tool1[Tool: transcribe_segment]
        Tool2[Tool: translate_contextual]
        Resource[Resource: Translation Memory]
    end

    UI --> Media
    Media -- Binary Audio Stream --> SocketC
    SocketC -- Websocket --> SocketS
    SocketS --> Buffer
    Buffer --> Agent
    Agent -- MCP Protocol (SSE) --> MCPS
    MCPS --> Tool1
    MCPS --> Tool2
    MCPS -- Results --> Agent
    Agent -- JSON Subtitles --> UI
3. Technology Stack
Frontend (Client)
Framework: Angular 20.3 (Stable/RC)

Architecture: Zoneless (No zone.js), Signal-based Reactivity.

Build System: Esbuild (Native in v20).

APIs:

navigator.mediaDevices (Screen/Audio Capture).

MediaRecorder (Stream Chunking).

Styling: TailwindCSS (for overlay positioning).

Backend (Server)
Runtime: Node.js v22+ (LTS).

Communication:

Client <-> Orchestrator: Socket.io (Low latency binary streaming).

Orchestrator <-> MCP: Server-Sent Events (SSE).

MCP Implementation: @modelcontextprotocol/sdk.

AI Models:

Transcription: OpenAI Whisper (API) or Local Whisper via node-gyp.

Translation: GPT-4o or Claude 3.5 Sonnet (Context-aware).

4. Implementation Phases
Phase 1: The Capability Layer (MCP Server)
Goal: Create the "hands" of the system that perform the actual work.

Initialize MCP Host: Setup a Node.js server implementing the MCP standard.

Define Tool transcribe_segment:

Accepts base64/binary audio.

Returns raw text with start/end timestamps.

Define Tool translate_contextual:

Accepts source text + target language.

Accepts a context parameter (previous 3 lines).

Returns translated text aligned with the source's tone.

Define Resource conversation_history:

A running log of the video transcript to ensure terminology consistency (e.g., ensuring "Apple" is treated as a company, not a fruit, based on context).

Phase 2: The Orchestration Layer
Goal: Manage the data flow and audio accumulation.

WebSocket Setup: Create a Socket.io server to accept binary streams.

Buffering Strategy:

Audio chunks arrive every 100ms.

Server accumulates them until a "silence" is detected or a 3-second threshold is reached.

Agent Logic:

The Agent acts as the MCP Client.

When the buffer is full, the Agent calls transcribe_segment.

The Agent takes the output and immediately calls translate_contextual.

The Agent pushes the final JSON object back to the WebSocket.

Phase 3: The Angular 20.3 Frontend
Goal: A high-performance, non-blocking UI.

Media Service:

Implement getDisplayMedia to capture system audio.

Stream data to the WebSocket.

Zoneless Rendering:

Use ChangeDetectionStrategy.OnPush (or native Zoneless).

Store subtitles in a Signal<Subtitle[]>.

Update the signal only when the socket emits data.

Subtitle Overlay:

Use the @for control flow block for rendering.

Latency Compensation: Display "..." or a "Listening" indicator while the buffer is filling to keep the user engaged.

5. Data Flow Lifecycle
Capture: Angular captures a 3-second slice of audio.

Transport: Data travels via Socket.io to the Node Orchestrator.

Identification: Orchestrator identifies the active session and loads previous context.

MCP Request: Orchestrator (Client) sends a Request to MCP Server (Host).

Processing:

MCP runs Whisper (Speech-to-Text).

MCP runs LLM (Text-to-Text with Context).

Response: JSON data { original: "...", translated: "..." } returns to Orchestrator.

Update: Orchestrator emits event to Angular.

Render: Angular Signal updates; UI refreshes instantly without a Zone.js tick.

6. Project Structure (Monorepo)
Plaintext

/root
  ├── /apps
  │   ├── /client-angular          # Angular 20.3 Application
  │   │     ├── src/app/core/      # Signals and Socket Services
  │   │     └── src/app/overlay/   # Subtitle Components
  │   │
  │   └── /orchestrator            # Node.js WebSocket Server + AI Agent
  │
  ├── /packages
  │   └── /mcp-server              # The MCP Standard Implementation
  │         ├── /tools/            # Transcribe/Translate Logic
  │         └── /resources/        # Context Memory Logic
  │
  └── README.md
7. Key Design Decisions
Why Angular 20.3? Real-time subtitles require frequent DOM updates. Traditional Angular (Zone.js) triggers app-wide change detection on every WebSocket event. Angular 20.3 Signals allow us to update only the specific text node for the subtitle, drastically reducing CPU usage during video playback.

Why MCP? Standardizing the backend tools via MCP allows the AI Agent to "decide" how to handle edge cases. For example, if the audio is unclear, the Agent can decide to retry or ask for a longer context window, rather than failing silently in a rigid imperative code block.