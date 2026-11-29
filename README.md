# Observability

Material from the AI Yatra community sessions: slides, the papers we discussed, and a short guide to building
observability into an application.

## What's here

| File | What it is |
|---|---|
| [slides/observability-in-applications.pdf](slides/observability-in-applications.pdf) | **Observability in applications.** What your app is telling you, and what we can do when it breaks. Covers metrics, logs and traces, a live demo shop, and AI agents that investigate and fix incidents with a person signing off. |
| [slides/how-a-model-learns.pdf](slides/how-a-model-learns.pdf) | **How a model learns.** One language model followed through pretraining, bridge training, supervised fine-tuning and reinforcement learning, and what to watch at each stage. |
| [papers/beam-model-tech-report.pdf](papers/beam-model-tech-report.pdf) | *Beam Model Technical Report*, Reflection AI. Pretraining, midtraining and post-training of a large model, end to end. |
| [papers/RL-Infrastructure-at-Microsoft-AI.pdf](papers/RL-Infrastructure-at-Microsoft-AI.pdf) | *RL infrastructure at Microsoft AI*, Microsoft AI. Running long, stable reinforcement learning at scale. |

The two papers belong to their authors and are shared here as reading material for the sessions.

---

## How to build observability into an application

This is the idea behind the talk, without the implementation.

### 1. Know the difference between monitoring and observability

- **Monitoring** answers questions you thought of in advance: *"Are errors above 5%?"* It tells you **that**
  something is broken.
- **Observability** lets you ask new questions without shipping new code: *"Which users? Which part? Since when?"*
  It tells you **why**.

On your laptop you have one app, one user, and a debugger. In production you have many services, thousands of users
at once, servers that come and go, and a system you can't pause to look inside. Everything you will ever know about
it comes from the signals it sends out.

### 2. Collect the three signals

| Signal | What it is | What it answers |
|---|---|---|
| **Metrics** | Numbers over time: request rate, error rate, latency, saturation | *Is something wrong?* |
| **Logs** | A timestamped record of each event, with context | *What went wrong?* |
| **Traces** | The journey of one request across every service it touches, broken into timed spans | *Where did it go wrong?* |

A useful way to remember them: **your app is a patient.** Metrics are the vitals monitor, logs are the patient's
chart, traces are the patient's path through the hospital (ER → X-ray → lab), and an alert is the monitor beeping.

The signals are most useful when they link to each other: a spike on a metric points to the logs from that minute,
and a log line carries the trace ID of the request that wrote it.

### 3. Build the pipeline in five steps

1. **Instrument.** Make the app emit signals. Use an open standard (OpenTelemetry) so you aren't locked to one vendor.
   Start with automatic instrumentation for HTTP, databases and queues, then add your own business events
   (orders placed, payments failed).
2. **Collect.** Send everything to a collector that sits between your app and your storage. It batches, samples,
   enriches with metadata (service, version, region) and routes each signal to the right backend.
3. **Store.** Keep each signal in a store suited to it: a time-series database for metrics, a log store and a trace
   store. Open-source options include Prometheus, Loki and Tempo.
4. **Connect.** Put all three on one screen (for example Grafana), so a person can jump from a graph to the logs
   to the trace without switching tools.
5. **Alert.** Alert on symptoms users feel (failed checkouts, slow pages), not on every internal number. Every alert
   should say what is wrong and where to start looking.

### 4. Decide what to measure

- For every service, the **golden signals**: traffic, errors, latency, saturation.
- For the business: the things that cost money when they break, such as checkouts per minute and payment success rate.
- Tag every signal with the **release version**, so *"since when?"* becomes *"since the 2:05 PM release"*.
- Write down what "healthy" looks like (your service level objectives) before you need it at 2 AM.

### 5. Close the loop: from noticing to fixing

Every minute you can't see costs money. Industry surveys put the cost of a major outage in the tens of thousands of
dollars per minute, with teams taking well over half an hour just to notice. Observability shortens both the time to
notice and the time to fix.

The talk goes one step further: **AI agents that read the same signals people read.** When an alert fires, agents
triage it from the metrics, logs and traces, protect users (for example by switching a feature flag off), find
the commit that caused it, write a fix with a test, verify it, and watch the deploy. The idea is a junior doctor on
night shift: they do the work, and **a senior, a person, signs off on every risky step.**

### 6. Make it safe by design

If you let automation act on production, design for safety first:

- **People hold the keys.** Each agent has an explicit allow and deny list. Switching a feature flag off, merging and
  deploying always wait for a person.
- **Agents live in sandboxes.** Each one runs isolated, and can reach only the tools it needs.
- **Every change is checked** before it leaves the sandbox: what it touches, how big it is, and what it's based on.
- **Secrets stay inside.** Agents get short-lived credentials, never long-lived passwords.
- **Observe the agents too.** Record what every agent saw, decided and did, so you can trust the fix, or find out
  why not.

### 7. Lessons from running it for real

- Some bugs only show up live. Hundreds of passing tests didn't catch the ones that broke on the real system.
- Practise on a realistic system: a shop with real traffic, real bugs and a real alert teaches more than any diagram.
- Start small. One service, the three signals, one good alert. Then grow.

> **Detect. Protect. Fix. Prove.** Observe the app to know what broke. Observe the AI to know whether to trust the fix.
