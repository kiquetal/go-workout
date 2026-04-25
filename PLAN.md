# Go Channel Ninja: From Fundamentals to Temporal K8s State Machine

## Problem Statement
You've used Go channels with AI assistance but lack the deep mental model to use them confidently on your own. This is a structured, hands-on learning path that builds from channel fundamentals to advanced concurrency patterns, culminating in a real Temporal workflow that orchestrates Helm chart installations on K8s.

## Requirements
- Deep mastery of Go channels and concurrency primitives
- 90-minute hyperfocus sessions, 3 per day, each session different to avoid burnout
- Session types: visual coding exercises + paper/whiteboard exercises + project building
- Final project: Temporal state machine workflow that installs K8s components (Helm charts) with dependency ordering
- Temporal runs via Docker locally
- Exercises live in `go-workout/` as a structured Go module

## Background
- Temporal's Go SDK replaces native `select` with `workflow.Selector` for deterministic replay
- Temporal uses `workflow.Channel` (not native Go channels) inside workflows, but activities use normal Go
- The Selector pattern mirrors Go's `select` — learning native Go channels first maps directly to Temporal
- Helm chart installations have dependency graphs (e.g., cert-manager before ingress) — perfect for channel-based coordination

## Proposed Solution

Structure the learning as 3 phases across ~6 days (18 sessions), with 3 session types rotating each day:

```
Day pattern:
  Session A: 🧠 Paper exercise (draw, trace, predict)
  Session B: 💻 Coding kata (focused exercise with visual output)
  Session C: 🔨 Project increment (build the Temporal K8s installer)
```

```mermaid
graph LR
    subgraph "Phase 1: Channel Foundations (Days 1-2)"
        A1[Unbuffered channels] --> A2[Buffered channels]
        A2 --> A3[Direction & closing]
        A3 --> A4[Select statement]
    end
    subgraph "Phase 2: Patterns (Days 3-4)"
        B1[Fan-out / Fan-in] --> B2[Pipeline]
        B2 --> B3[Context & cancellation]
        B3 --> B4[Worker pools]
    end
    subgraph "Phase 3: Temporal Project (Days 5-6)"
        C1[Temporal setup + basic workflow] --> C2[Signals & selectors]
        C2 --> C3[State machine workflow]
        C3 --> C4[Full K8s installer]
    end
    A4 --> B1
    B4 --> C1
```

## Task Breakdown

### Task 1: Project scaffold + Unbuffered channel fundamentals
- **Objective:** Set up the `go-workout` Go module and build the first exercises around unbuffered channels
- **Implementation guidance:**
  - `go mod init go-workout` with subdirectories: `01-unbuffered/`, `paper/`, `project/`
  - Exercise 1: Two goroutines playing ping-pong over an unbuffered channel, with visual output showing which goroutine holds the ball and the blocking/unblocking moments (print timestamps + goroutine ID)
  - Exercise 2: Deadlock on purpose — write 3 small programs that deadlock, with comments explaining why
- **Paper exercise:** Create `paper/01-unbuffered.md` with diagrams to trace by hand:
  - Draw the goroutine lifecycle of a send/receive on unbuffered channel
  - Predict output order of a given code snippet (provide 3 snippets with answers)
- **Test requirements:** Each exercise should be runnable with `go run .` in its directory
- **Demo:** Run ping-pong, see visual output of channel blocking. Run deadlock examples, see Go's deadlock detection. Paper exercises have answer keys.

### Task 2: Buffered channels + channel direction + closing
- **Objective:** Understand buffered channel capacity, directional channels, and the close/range pattern
- **Implementation guidance:**
  - `02-buffered/`: Visual exercise showing a buffered channel filling up — print the buffer state (`[X][X][_]` style) as items are sent/received
  - `03-direction-close/`: A number generator that sends to a `chan<-` and a consumer that reads with `range` over the channel, printing each value as it arrives. Demonstrate what happens when you forget to close.
- **Paper exercise:** `paper/02-buffered.md`:
  - Given a buffered channel of size 3 and a sequence of sends/receives, draw the buffer state at each step
  - Predict: will this code deadlock? (5 scenarios with answers)
- **Test requirements:** Runnable exercises, visual buffer state output
- **Demo:** See buffer fill/drain visually. Understand close semantics by observing range behavior.

### Task 3: Select statement deep dive
- **Objective:** Master `select` — the multiplexer that makes channels powerful
- **Implementation guidance:**
  - `04-select/`: Build a "race" — 3 goroutines doing work at random speeds, `select` picks the first result. Visual output shows all 3 racing with timestamps.
  - `04-select/timeout.go`: Use `select` with `time.After` to implement a timeout pattern
  - `04-select/default.go`: Non-blocking channel operations using `default` case
- **Paper exercise:** `paper/03-select.md`:
  - Given a select with 3 cases, trace which case fires for different timing scenarios
  - Design exercise: "You have 3 APIs to call, you want the fastest response, how do you structure the select?"
- **Test requirements:** Runnable, visual race output
- **Demo:** See the race visually, see timeout firing, see non-blocking sends.

### Task 4: Fan-out / Fan-in pattern
- **Objective:** Distribute work across multiple goroutines and collect results
- **Implementation guidance:**
  - `05-fanout-fanin/`: Simulate processing URLs — fan out to N workers, fan results back into a single channel. Visual output: show which worker picks up which URL and when results arrive.
  - Use `sync.WaitGroup` to coordinate closing the results channel
- **Paper exercise:** `paper/04-fanout.md`:
  - Draw the channel topology for fan-out/fan-in with 3 workers
  - Trace message flow through the system for 5 input items
- **Test requirements:** Runnable with configurable worker count
- **Demo:** See parallel processing with worker identification in output.

### Task 5: Pipeline pattern + Context cancellation
- **Objective:** Chain processing stages via channels, and learn graceful shutdown with `context`
- **Implementation guidance:**
  - `06-pipeline/`: 3-stage pipeline: generate → transform → output. Each stage is a goroutine connected by channels. Visual output shows data flowing through stages with stage labels.
  - `07-context/`: Wrap the pipeline with `context.WithCancel` and `context.WithTimeout`. Show graceful shutdown — goroutines printing when they receive cancellation.
- **Paper exercise:** `paper/05-pipeline-context.md`:
  - Draw the pipeline topology
  - Trace: what happens when you cancel context at stage 2? Which goroutines leak if you don't handle cancellation?
- **Test requirements:** Runnable, demonstrate both clean completion and mid-pipeline cancellation
- **Demo:** See data flowing through pipeline stages. See clean shutdown on cancel.

### Task 6: Worker pool pattern
- **Objective:** Build a proper worker pool — the bridge pattern to Temporal's activity workers
- **Implementation guidance:**
  - `08-workerpool/`: Job queue with N workers. Jobs have different durations. Visual output: show pool state (idle/busy workers), job queue depth, completion order.
  - Add graceful shutdown: stop accepting jobs, drain queue, wait for in-flight work
- **Paper exercise:** `paper/06-workerpool.md`:
  - Design a worker pool on paper: what channels do you need? How do you signal shutdown?
  - Trace: 5 jobs, 2 workers — draw the timeline of execution
- **Test requirements:** Runnable with configurable pool size and job count
- **Demo:** See workers picking up jobs in parallel, queue draining, graceful shutdown.

### Task 7: Temporal setup + first workflow with activities
- **Objective:** Get Temporal running via Docker and write a basic workflow that executes activities
- **Implementation guidance:**
  - `project/docker-compose.yml`: Temporal server + UI
  - `project/` Go module with a simple workflow that executes 2 sequential activities (simulate "check cluster" and "install component"). Use normal Go channels inside activities for any concurrent work.
  - Wire up worker + starter
- **Test requirements:** Use `testsuite.WorkflowTestSuite` to test the workflow without Temporal server
- **Demo:** Start Temporal, run workflow, see it in Temporal UI. Tests pass.

### Task 8: Temporal signals, selectors, and channels
- **Objective:** Learn Temporal's channel/selector equivalents of Go's native channels/select
- **Implementation guidance:**
  - `project/`: Add a signal channel to the workflow — external approval signal before proceeding with installation
  - Use `workflow.Selector` to race between the approval signal and a timeout timer
  - Add a query handler to check current workflow state
- **Paper exercise:** `paper/07-temporal-channels.md`:
  - Side-by-side comparison: native Go `select` vs Temporal `Selector` — map each concept
  - Why can't Temporal use native `select`? (deterministic replay explanation)
- **Test requirements:** Test signal handling with `WorkflowTestSuite`
- **Demo:** Workflow waits for signal, send signal via CLI, workflow proceeds. Timeout path also works.

### Task 9: State machine workflow for K8s Helm installations
- **Objective:** Build the state machine that manages component installation with dependency ordering
- **Implementation guidance:**
  - `project/`: Define component dependency graph (e.g., cert-manager → ingress-nginx → app). States: `pending → installing → installed → failed`
  - Workflow tracks state of each component. Uses selectors to wait on parallel installations. Components with met dependencies start automatically.
  - Activities simulate `helm install` (with configurable success/failure for testing)
  - Use signals to: retry failed components, add new components dynamically
- **Test requirements:** Test dependency resolution, test failure/retry paths, test parallel installation
- **Demo:** Run the full workflow — see components installing in dependency order, parallel where possible, state transitions visible in logs and Temporal UI.

### Task 10: Polish, error handling, and integration
- **Objective:** Add production-quality error handling, the compensation (saga) pattern for rollback, and wire everything together
- **Implementation guidance:**
  - Add rollback logic: if a component fails, uninstall its dependents in reverse order (saga pattern)
  - Add heartbeating to long-running install activities
  - Create a CLI tool to: start installation workflow, send approval signals, query state, retry failed components
  - Final `paper/08-mastery.md`: design a new concurrent system from scratch on paper (e.g., concurrent log aggregator) — no code, just channel topology and goroutine design
- **Test requirements:** Test saga rollback path, test heartbeat timeout detection
- **Demo:** Full end-to-end: start workflow via CLI → approve → watch components install in order → simulate failure → see rollback → retry → success. All visible in Temporal UI.

## Session Schedule (suggested rotation)

| Day | Session A (🧠 Paper) | Session B (💻 Kata) | Session C (🔨 Project) |
|-----|----------------------|---------------------|------------------------|
| 1 | Paper from Task 1 | Code Task 1 | Code Task 7 (Temporal setup) |
| 2 | Paper from Task 2 | Code Task 2 | Code Task 7 (finish) |
| 3 | Paper from Task 3 | Code Task 3 | Code Task 8 |
| 4 | Paper from Task 4 | Code Task 4 | Code Task 8 (finish) |
| 5 | Paper from Task 5 | Code Tasks 5-6 | Code Task 9 |
| 6 | Paper from Task 6 + 8 | Code Task 6 (finish) | Code Tasks 9-10 |

## O'Reilly Reading Reference
See `contest-by-oreilly.md` for the companion reading order from:
- *Concurrency in Go* (Chapters 1-4 for foundations)
- *Effective Concurrency in Go* (Chapters 1-5, 7-8, 10 for depth)
