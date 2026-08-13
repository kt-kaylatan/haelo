# Haelo

A multimodal AI support agent that makes device setup and troubleshooting intuitive by combining voice and vision understanding directly on edge hardware.

## Overview

Haelo addresses the friction points in device setup and troubleshooting by giving users an intelligent AI agent that understands both what they say and what they see. Rather than navigating complex menus or searching documentation, users can speak naturally about their problem while pointing their device camera at the hardware they're trying to set up or fix.

## Core Capabilities

### Voice Understanding
- **Speech Recognition**: Powered by OpenAI's Whisper for accurate natural language input
- **Context-Aware Responses**: Understands user intent and technical terminology
- **Conversational Interface**: Enables natural back-and-forth dialogue for troubleshooting

### Vision Understanding
- **Hardware Recognition**: LLaVA-based vision-language model identifies devices and components
- **Visual Problem Identification**: Detects cables, ports, connections, and physical issues
- **Real-time Processing**: Analyzes camera feed on-device for immediate feedback

### Intelligent Troubleshooting
- **Scenario Detection**: Recognizes common setup and troubleshooting scenarios
- **Guided Solutions**: Provides step-by-step instructions tailored to what's visible
- **Multi-modal Learning**: Combines voice commands with visual context for smarter assistance

## Technical Stack

- **Edge AI**: Runs entirely on local hardware—no cloud dependency, faster responses, better privacy
- **Speech**: Whisper for robust speech-to-text across accents and environments
- **Vision**: LLaVA for efficient vision-language understanding on edge devices
- **Modular Architecture**: Designed for integration into various edge AI hardware platforms

## Design Philosophy

Haelo shifts the burden away from the user. Instead of "read the manual" or "find the right support article," the AI meets users where they are—literally seeing their setup and hearing their questions. This reduces friction and makes support more accessible to all users, regardless of technical background.

## Use Cases

- **Initial Device Setup**: Connect peripherals, configure networks, install software
- **Troubleshooting**: Diagnose connection issues, identify faulty components, guide repairs
- **Accessibility**: Voice and visual feedback help users with different abilities
- **Support at Scale**: Reduces support ticket volume by solving common issues in real-time
