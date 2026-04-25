# Go Channel Ninja: A Learning Journey to Concurrency Mastery

This repository documents a structured, hands-on learning path to master Go's concurrency primitives, especially channels. The goal is to progress from a theoretical understanding to the confident, practical application of advanced concurrency patterns in a real-world project.

## Problem Statement

While it's easy to use Go channels with AI assistance, building a robust mental model to use them confidently and independently is a different challenge. This project aims to bridge that gap through a deliberate, structured practice.

## The Learning Plan

The learning process is divided into three distinct phases, moving from fundamental concepts to a complex, real-world application.

### The Three Phases

1.  **Phase 1: Channel Foundations (Days 1-2)**: Mastering the basics, including unbuffered and buffered channels, channel direction, closing semantics, and the `select` statement.
2.  **Phase 2: Concurrency Patterns (Days 3-4)**: Building common and powerful patterns like Fan-out/Fan-in, Pipelines, Worker Pools, and handling cancellation with `context`.
3.  **Phase 3: The Temporal Project (Days 5-6)**: Applying all the learned concepts to build a final project.

![Learning Progression](learning-progression.png)

### Session Structure

Learning is structured into 90-minute hyperfocus sessions, rotating between three types to maintain engagement and reinforce concepts in different ways:
*   🧠 **Paper Exercises**: Drawing, tracing, and predicting the behavior of concurrent code.
*   💻 **Coding Katas**: Focused, hands-on coding exercises with visual feedback.
*   🔨 **Project Increments**: Building the final project step-by-step.

![Gantt Schedule](schedule-gantt.png)

## The Final Project: Temporal K8s State Machine

The culmination of this learning journey is a real-world workflow built with [Temporal](https://temporal.io/). The project is a state machine that orchestrates the installation of Kubernetes components via Helm charts, respecting their dependency graph.

For example, `cert-manager` must be installed before `ingress-nginx`. The workflow manages this dependency-driven installation, running components in parallel where possible.

## Technology Stack

*   **Language**: Go
*   **Concurrency**: Go Channels, `select`, `context`
*   **Orchestration**: Temporal (Go SDK)
*   **Deployment**: Kubernetes, Helm
*   **Local Environment**: Docker

## Recommended Reading

The practical exercises in this repository are designed to be supplemented by the following excellent books on Go concurrency:
- *Concurrency in Go* by Katherine Cox-Buday
- *Effective Concurrency in Go* by The Go Team (Packt)

A detailed reading plan is available in `PLAN.md`.
