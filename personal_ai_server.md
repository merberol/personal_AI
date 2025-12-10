# Personal Agentive AI Server

## Purpose

Personal AI orchestration hub with hybrid local/cloud routing. A single interface powered by multiple AI solutions working "under the hood".

## Architecture Overview

```
[You] → [Orchestrator/Router]
              ↓
        [MCP Servers]        ← Tools/context gathering
        [RAG/Vector DB]      ← Retrieve relevant docs
              ↓
    ┌─────────┼─────────────┐
    ↓         ↓             ↓
[Ollama]  [Claude API]  [Other APIs]
 Local     Complex       Specialized
 Fast      Reasoning     (Whisper, TTS)
    ↓         ↓             ↓
    └─────────┴─────────────┘
              ↓
         [Response]
```

## Core Software Stack

| Component | Purpose |
|-----------|---------|
| Ollama | Local LLM inference (Llama 3.1, Mistral, etc.) |
| Claude API | Complex reasoning, fallback for difficult queries |
| MCP Servers | Tool integrations (file access, web, home automation) |
| ChromaDB / Qdrant | Vector store for RAG |
| Whisper | Speech-to-text |
| TTS Service | Text-to-speech (ElevenLabs, OpenAI TTS, Coqui) |
| Home Assistant | Smart home integration (optional) |

## Hardware Recommendation

### Target Build (~$1500-2000)

| Component | Recommendation | Rationale |
|-----------|---------------|-----------|
| GPU | RTX 3090 24GB | Best VRAM/$ for local models |
| CPU | Ryzen 7 7700 / Intel i5-13600K | Fast for orchestration, MCP servers |
| RAM | 64GB DDR5 | RAG vector stores need RAM |
| Storage | 2TB NVMe + 4TB HDD | Models on NVMe, RAG corpus on HDD |
| PSU | 850W 80+ Gold | Headroom for GPU spikes |
| Case | Good airflow, quiet fans | Running 24/7 in home |

### GPU Options by Budget

| Tier | GPU | VRAM | Models You Can Run |
|------|-----|------|-------------------|
| Budget | RTX 3060 12GB | 12GB | Llama 3.1 8B, Mistral 7B |
| Mid | RTX 3090 | 24GB | Llama 3.1 70B Q4, Mixtral 8x7B |
| High | RTX 4090 | 24GB | Same as 3090, 2x faster |
| Pro | 2x RTX 3090 | 48GB | Llama 3.1 70B full precision |

## Key Considerations

1. **VRAM is the bottleneck** - Models must fit in VRAM for fast inference
2. **64GB RAM minimum** - Vector stores and multiple services need headroom
3. **Quiet operation** - Noctua fans, good case for 24/7 home use
4. **Power consumption** - Idle: ~100W, Load: ~450W
5. **UPS recommended** - Protect RAG database from power blips
6. **Dual NIC useful** - Separate network for IoT/home automation
7. **Container-ready** - Docker for isolating services

## Router Logic (Future Implementation)

Route to local Ollama when:
- Simple queries (quick lookups, basic chat)
- Privacy-sensitive requests
- Offline operation needed

Route to Claude API when:
- Complex reasoning required
- Long context (>8K tokens)
- Code generation/review
- Local model response was uncertain

## Next Steps

1. [ ] Acquire hardware
2. [ ] Install Ubuntu Server / Proxmox
3. [ ] Set up Ollama with initial models
4. [ ] Deploy vector database (ChromaDB/Qdrant)
5. [ ] Build orchestrator/router logic
6. [ ] Create MCP server integrations
7. [ ] Add voice interface (Whisper + TTS)
8. [ ] Integrate with home automation (optional)

---

*Created: 2025-12-10*
