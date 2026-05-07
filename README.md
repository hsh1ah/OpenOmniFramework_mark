# OpenOmni Framework

Multimodal Open Source Framework for Conversational Agents Research and Development.

[![Demo](https://img.shields.io/badge/Demo-Available-blue)](https://openomni.ai4wa.com)
[![Documentation](https://img.shields.io/badge/Documentation-Available-blue)](https://openomnidocs.ai4wa.com/)
[![Video](https://img.shields.io/badge/Video-Available-blue)](https://www.youtube.com/watch?v=zaSiT3clWqY&ab_channel=AI4WA)
![Deployment](https://github.com/AI4WA/OpenOmniFramework/actions/workflows/deploy.yml/badge.svg)
![Lint](https://github.com/AI4WA/OpenOmniFramework/actions/workflows/tox.yml/badge.svg)
![Status](https://img.shields.io/badge/Status-Work%20in%20Progress-yellow)
[![Paper](https://img.shields.io/badge/Paper-View-green?style=flat&logo=adobeacrobatreader)](https://aclanthology.org/2024.emnlp-demo.5.pdf)

## News

- **2024-11-15**: OpenOmni Framework has been awarded the Best Demo Paper Award at EMNLP 2024. [Award](https://2024.emnlp.org/program/best_papers/)
- **2024-10-06**: OpenOmni Framework is accepted by EMNLP 2024 Demo Track. [Paper](https://aclanthology.org/2024.emnlp-demo.5.pdf)

----

- [Motivation](#motivation)
- [Video Demonstration](#video-demonstration)
- [Approaches](#approaches)
    - [Traditional conversational AI](#traditional-conversational-ai)
    - [OpenAI GPT-4o](#openai-gpt-4o)
    - [Hybrid Approach](#hybrid-approach)
    - [Summary](#summary)
- [Our System Design](#system-design)
    - [Requirements](#requirements)
    - [System Architecture](#system-architecture)
    - [Main Components](#main-components)
        - [Client](#client)
        - [API](#api)
        - [Agent](#agent)
- [Benchmark Examples](#benchmark-examples)
- [Deployment Options](#deployment-options)
- [Tutorial](./docs/Tutorial/index.md)

----

## Motivation

The development of Multimodal Large Language Models (LLMs) is opening new frontiers in conversational agent research and
applications. Multimodal end-to-end conversational agents represents a significant advancement in our pursuit of general AI.
This progress, however, is not without its challenges. Balancing cost, accuracy, and latency remains a difficult task.

<div style="text-align: center;">
  <img src="./docs/images/Triangle.jpg" alt="OpenOmni" width="300"/>
</div>


GPT-4 has demonstrated the capability of a fully end-to-end multimodal model to handle complex multimodal inputs,
including audio and images, and generate coherent and contextually appropriate responses in a timely manner. Compared to
traditional approaches such as speech-to-text, text generation, and text-to-speech, which suffer from latency issues
that hinder their real-world applicability, GPT-4 has shown the potential to overcome these challenges. This showcases
the potential of advanced AI models to navigate the rough path towards a bright future in conversational agents.

Despite these advancements, achieving the right balance between cost, accuracy, and latency is a significant hurdle.
This difficulty is the motivation behind our project. We aim to establish an open-source framework that allows
researchers to easily test their contributions and collaborate effectively. By doing so, we hope to facilitate the
research and development process, accelerating the journey towards more efficient and capable multimodal conversational
Agent systems.

---

## Video Demonstration

[![OpenOmni](https://img.youtube.com/vi/zaSiT3clWqY/0.jpg)](https://www.youtube.com/watch?v=zaSiT3clWqY&ab_channel=AI4WA)

----

## Approaches

- Traditional approach is to **Divide and Conquer**, however it suffers from the latency issue
- GPT-4o is **End-to-End** model, which is different from the traditional approach, and overcomes the latency issue

### Traditional conversational AI

The traditional approach typically involves three stages:

1. **Speech-to-Text (STT):** Convert the speaker's audio input into text.
2. **Text Generation:** Process the transcribed text with an LLM to generate a text response.
3. **Text-to-Speech (TTS):** Convert the text response back into audio for the user.

This pipeline can be visualized as follows:

```mermaid
graph LR
    A[Audio Input] --> B[STT]
    B --> C[LLM]
    C --> D[TTS]
    D --> E[Audio Output]
```

### OpenAI GPT-4o

GPT-4o is a fully end-to-end multimodal model that can directly accept multimodal input (audio, images, text) and
generate multimodal output.

```mermaid
graph LR
    A[Multimodal Input] --> B[GPT-4o]
    B --> C[Multimodal Output]
```

### Hybrid Approach

Our hybrid approach combines the best of both worlds:

- **STT** for converting audio to text
- **LLM** for text generation
- **TTS** for converting text to audio
- **Emotion Detection** for detecting user emotions from speech
- **RAG** for retrieving external knowledge

```mermaid
graph TD
    A[Audio Input] --> B[STT]
    A --> C[Emotion Detection]
    B --> D[LLM]
    C --> D
    D --> E[RAG]
    E --> D
    D --> F[TTS]
    F --> G[Audio Output]
```

### Summary

| Feature | Traditional | GPT-4o | Hybrid |
|---------|-------------|--------|--------|
| Latency | High | Low | Medium |
| Accuracy | High | High | High |
| Cost | Low | High | Medium |
| Data Privacy | High | Low | High |
| Customizability | High | Low | High |

----

## Our System Design

### Requirements

- Python 3.10+
- Node.js 18+
- Docker

### System Architecture

Our system consists of three main components:

1. **Client**: A web-based user interface for interacting with the system.
2. **API**: A backend API that orchestrates the various services.
3. **Agent**: The core agent that processes multimodal inputs and generates responses.

### Main Components

#### Client

The client is a React-based web application that provides:

- Audio recording and playback
- Real-time transcription display
- Emotion visualization
- Conversation history

#### API

The API is a FastAPI-based backend that provides:

- STT service integration (Whisper)
- TTS service integration
- Emotion detection service
- RAG service
- LLM integration (OpenAI, Anthropic, etc.)

#### Agent

The agent is the core component that orchestrates the entire pipeline:

- Manages the conversation state
- Coordinates between services
- Implements the hybrid approach
- Provides benchmarking capabilities

----

## Benchmark Examples

Our framework provides built-in benchmarking tools to measure:

1. **Latency**: End-to-end response time
2. **Accuracy**: Quality of responses
3. **Cost**: Token usage and API costs
4. **Resource Usage**: CPU, memory, and GPU utilization

----

## Deployment Options

OpenOmni supports multiple deployment options:

- **Local Deployment**: Run everything on your local machine for maximum data privacy
- **Docker Deployment**: Use Docker containers for easy setup
- **Cloud Deployment**: Deploy to cloud providers (AWS, GCP, Azure)

For detailed deployment instructions, please refer to our [Tutorial](./docs/Tutorial/index.md).

----

## Citation

If you use OpenOmni Framework in your research, please cite our paper:

```bibtex
@inproceedings{sun-etal-2024-openomni,
    title = "{OpenOmni: A Collaborative Open Source Tool for Building Future-Ready Multimodal Conversational Agents}",
    author = "Sun, Qiang and Luo, Yuanyi and Li, Sirui and Zhang, Wenxiao and Liu, Wei",
    booktitle = "Proceedings of the 2024 Conference on Empirical Methods in Natural Language Processing: System Demonstrations",
    month = nov,
    year = "2024",
    address = "Miami, Florida, USA",
    publisher = "Association for Computational Linguistics",
    url = "https://aclanthology.org/2024.emnlp-demo.5",
    doi = "10.18653/v1/2024.emnlp-demo.5",
    pages = "46--52",
}
```

----

## License

This project is licensed under the MIT License - see the [LICENSE](LICENSE) file for details.

----

## Acknowledgments

We thank the EMNLP 2024 Demo Track chairs and reviewers for their valuable feedback. This project was supported by AI4WA.
