---
title: "Three Go Job Events Don't Prove Concurrent Workers"
draft: false
slug: go-entered-events-worker-concurrency
description: "One Go worker and three worker goroutines can produce the same entered-event list. Two runnable programs reveal what channel logs establish, and what they cannot."
author: "Jack Li"
categories: ["Go"]
tags: ["Go", "Concurrency", "Goroutines", "Worker Pool", "Observability"]
date: 2026-11-27T19:23:20-05:00
lastmod: 2026-11-27T19:23:20-05:00
---

A job runner prints three entry events:

```text
main observed entered jobs: [1 2 3]
```

Did three workers run at once? The log looks suggestive, but it only records which job IDs reached a reporting point. The same output is possible with **one worker processing all three jobs sequentially**.

I ran both versions on Go 1.27.2, Linux/amd64. Neither relies on timing guesses. Their differing worker counts are explicit in source code, while the observed ID lists match.

## One worker can report three entries

The first program queues three jobs, then starts **one** worker goroutine. The worker receives a job, sends its ID to `entered`, and moves to the next job. When `jobs` is closed and drained, the worker closes `entered`, allowing the main goroutine's `range` to finish.

Save this as `serial/main.go`:

```go
package main

// JACK-LI::PROVENANCE
// DOC-ID: 2026-GO-ENTERED-OBSERVATION
// AUTH-SIG: 0x738D9CC80934ABB8
// SOURCE: https://jack-li.me
// CONTACT: jack@jack-li.me

import "fmt"

func worker(jobs <-chan int, entered chan<- int) {
	defer close(entered)
	// Only one worker exists; it takes jobs one at a time.
	for job := range jobs {
		// Emit an entry event for each job the worker reaches.
		entered <- job
	}
}

func main() {
	jobs := make(chan int, 3)
	entered := make(chan int)

	jobs <- 1
	jobs <- 2
	jobs <- 3
	close(jobs)

	// Exactly one worker goroutine is started.
	go worker(jobs, entered)

	var observed []int
	for job := range entered {
		observed = append(observed, job)
	}

	fmt.Println("worker count:", 1)
	fmt.Println("main observed entered jobs:", observed)
}
```

Its output is:

```text
worker count: 1
main observed entered jobs: [1 2 3]
```

There is no overlap between tasks *inside this worker*: the single goroutine executes the loop one iteration at a time. An `entered <- job` is a report that the worker reached that line. It does not say the task finished.

Also note the buffered `jobs` channel: main can queue all three values before the worker receives any of them. A successful enqueue is not evidence that a worker has started the job.

## Three workers can produce the same observed IDs

The second program launches **three** worker goroutines, each assigned one ID. Each worker sends one entry event into a channel with room for all three events. There is no shared job queue in this deliberately minimal comparison; we are testing what the receiver can infer from the event IDs alone.

Save this separately as `three-workers/main.go`:

```go
package main

import (
	"fmt"
	"sort"
)

func worker(id int, entered chan<- int) {
	// Three worker goroutines are launched; each sends one entry event.
	entered <- id
}

func main() {
	entered := make(chan int, 3)

	go worker(1, entered)
	go worker(2, entered)
	go worker(3, entered)

	observed := make([]int, 0, 3)
	for i := 0; i < 3; i++ {
		observed = append(observed, <-entered)
	}

	// Scheduling order varies; sort to compare the observed IDs, not arrival order.
	sort.Ints(observed)

	fmt.Println("worker count:", 3)
	fmt.Println("main observed entered jobs:", observed)
}
```

The normalized output is:

```text
worker count: 3
main observed entered jobs: [1 2 3]
```

The `sort.Ints` call removes arrival-order differences. Without that normalization, the three goroutines can report their IDs in different orders. After sorting, the result matches the one-worker experiment exactly.

Three goroutines were **created**, but the output does not prove they executed simultaneously. The Go scheduler may run runnable goroutines at different times. Nor do these messages report how long any worker stayed inside a task.

## The log leaves out the worker topology

| What you know | What the entry events alone cannot establish |
| --- | --- |
| Three entry reports were received | Whether there were one or three workers |
| The IDs were 1, 2, and 3 | Whether any task executions overlapped |
| The reporting sends completed | Whether the jobs finished successfully |
| The three-worker code launched three goroutines | That all three were running at the same instant |

The `worker count` labels above come from **reading the code**; they are not inferred from the `entered` list. In the three-worker example, each goroutine sends one event. In the serial example, the same goroutine sends three.

For reproducibility, put the files in separate directories and run each program independently:

```sh
go run serial/main.go
go run three-workers/main.go
```

The verified reproduction also includes a Go module and focused tests, but the two standalone programs can run without one. No real-time scheduler measurements or benchmark numbers are involved.

## What evidence would establish overlap?

A log of *arrivals* is a history of events, not a snapshot of active work. To test an actual in-flight bound, instrument the **begin and end of the work interval** you care about. A controlled test could hold admitted tasks behind an explicit release gate, record that the first `N` tasks have entered, and check that task `N+1` cannot enter while all `N` worker slots remain occupied.

That is a **separate experiment**. It needs its own synchronization and termination evidence; these two examples do **not** prove a worker-pool concurrency limit. Even a proven overlap of goroutines does not by itself prove simultaneous execution on multiple CPU cores.

When an operational dashboard reports “three tasks started,” read it as three start events until the system also records worker identity, start/end intervals, and the conditions needed to establish concurrent occupancy.

Related Go sources: [Go language specification (channels and goroutines)](https://go.dev/ref/spec) and [Go Concurrency Patterns: Pipelines and cancellation](https://go.dev/blog/pipelines).
