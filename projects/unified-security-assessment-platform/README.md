# Unified Security Assessment Platform

**One platform for two distinct security assessment modes: web application security and AI agent security.**

## Overview

The platform is intended to bring web and AI agent security assessments under one interface. A user selects an assessment mode when creating a run. Each mode has its own testing engine, workflow, evidence, and report, while shared platform services can handle the user interface, job orchestration, authorization and scope, run budgets, configuration, run history, and report export.

## Assessment modes

### Web Application Security Assessment

The web mode is intended to assess authorized websites and APIs, identify and analyze potential vulnerabilities, collect supporting evidence, and produce a findings report. The proposed workflow includes planning and reconnaissance, asset and endpoint exploration, HTTP interaction recording, and scoped testing with approval controls.

### AI Agent Security Assessment

The agent mode builds on AASF, the Agentic AI Security Assessment Framework. It is intended to assess agents used for tasks such as office assistance, coding, or research, focusing on risks such as indirect prompt injection, unauthorized tool use, and exposure of protected information.

AASF records agent inputs, tool calls, tool outputs, blocked actions, and final responses as structured traces. Assessment outcomes are determined from observed actions and supporting evidence with deterministic checks, rather than relying only on the agent's final response. The current AASF implementation is an early phase and does not represent a complete assessment platform.

## Design principles

- Keep web and AI agent assessment engines and their evidence models distinct.
- Share platform services only where they fit both modes.
- Use explicit authorization, scope controls, and run limits for assessments.
- Base findings on recorded evidence and explain the limits of each assessment.
- Restrict testing to systems and agents that the operator owns or is authorized to assess.

## Project status

This page describes the product direction and proposed architecture. It does not claim that the unified platform, web testing engine, shared dashboard, or reporting workflow is already implemented. AASF is the existing foundation for the AI agent security mode; the web assessment mode and shared platform are planned work.

## Source

The implementation repository is private. This page is a public-facing project overview and does not contain or expose private source code.
