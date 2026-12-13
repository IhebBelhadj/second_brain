---
type: compare
created: 2026-12-13
topic: Containers
subtopic: Kubernetes
confidence: 1
tags: [containers, kubernetes, kubectl, debugging]
aliases: [kubectl get vs describe, kubectl describe vs logs, kubectl events, Kubernetes events]
---
# kubectl get vs describe vs logs

> [!abstract] The short answer
> `kubectl get` says **what** state a pod is in, in one line. `kubectl describe` says **why** Kubernetes thinks so: its configuration, container states and **events**. `kubectl logs` shows what the **application inside the container** printed. kubectl is the Kubernetes command-line client. I go in that order: `get` → `describe` (or only its events) → `logs`.

## Side by side

| | `kubectl get pod <pod>` | `kubectl describe pod <pod>` | `kubectl logs <pod>` |
|---|---|---|---|
| Source | The pod object, summarized | The Kubernetes API (application programming interface): the pod object plus its events | The container's stdout and stderr |
| Answers | **What** state is it in? | **Why** is Kubernetes unhappy? | **Why** is the app unhappy? |
| Shows | Name, `READY`, `STATUS`, `RESTARTS`, `AGE` | Image, ports, env vars, requests/limits, volumes, node, IP (Internet Protocol) address, container states with reasons (`OOMKilled`, exit codes), conditions, **Events** | App errors, stack traces, request logs |
| Works if the container never started | Yes | Yes | No: there's nothing to show |
| Many pods at once | Yes (`kubectl get pods`) | Yes, but very long | One pod (or a label selector with `-l`) |
| Scriptable | Yes (`-o json`, `-o jsonpath`) | No, it's for people | Yes (plain text) |

`get` output:

```
NAME   READY   STATUS    RESTARTS   AGE
web    1/1     Running   0          5m
```

`READY` is ready containers / total containers. A `RESTARTS` count that keeps climbing means the container keeps crashing.

## Which one, by symptom

| What `get` shows | Look with | What I find there |
|---|---|---|
| `Pending` | `describe` (events) | No node with enough requests left, taints, affinity, an unbound PVC (PersistentVolumeClaim) |
| `ImagePullBackOff` / `ErrImagePull` | `describe` (events) | Wrong image name or tag, registry needs credentials |
| `ContainerCreating` that never finishes | `describe` (events) | A missing ConfigMap, Secret or volume |
| `CrashLoopBackOff` | `logs --previous`, then `describe` | The app's startup error; the exit code and reason (`137` + `OOMKilled` = memory limit) |
| `Running` but `0/1` ready | `describe` | Readiness probe failures in the events |
| `Running`, ready, but wrong behaviour | `logs` | The app's own errors |

## Only the events

`describe` prints everything; to read only the events:

```bash
kubectl events --for pod/<pod>                                   # kubectl 1.26+
kubectl get events --field-selector involvedObject.name=<pod>    # any version
kubectl get events --field-selector involvedObject.name=<pod> --sort-by=.lastTimestamp
kubectl events --for pod/<pod> --types=Warning                   # warnings only
kubectl events --for pod/<pod> -w                                # follow live
kubectl get events --sort-by=.lastTimestamp                      # the whole namespace
```

> [!warning] Events expire
> The API server deletes events after about **1 hour** by default. A problem from yesterday won't be in `describe` any more: the logs, or a monitoring system that stores events, are the only trace.

## Useful flags

```bash
kubectl get pod <pod> -o wide        # + pod IP and node
kubectl get pod <pod> -o yaml        # the whole raw object (more than describe, but no events)
kubectl get pod <pod> -w             # watch the status change

kubectl logs <pod> --previous        # the crashed run, before the restart
kubectl logs <pod> -c <container>    # pick a container in a multi-container pod
kubectl logs <pod> -f                # follow
kubectl logs <pod> --tail=100        # last 100 lines
```

All of them use the current namespace; `-n <namespace>` picks another.

## What they share
All three are read-only and safe to run in production. All three use the current namespace unless `-n` is given.

## Where they actually differ
`get` and `describe` read **Kubernetes' view** of the pod (the API object). `logs` reads **the application's output**, fetched from the kubelet on the node. When the container never started, only the Kubernetes view has anything to show. When the container runs but the app fails, Kubernetes sees nothing wrong and only the logs do.

To find out **what a field means** rather than what its value is, there's a fourth command, `kubectl explain pod.spec.containers.ports` (see [[Kubernetes manifest syntax]]).

## If you have to choose
- If I need to know whether it's running, or list many pods → **get**
- If the pod isn't running (`Pending`, `ImagePullBackOff`, `ContainerCreating`, not ready) → **describe** (or just its events)
- If the container starts but crashes or misbehaves → **logs** (`--previous` after a crash)

## Easy to get wrong
- Plain `logs` on a `CrashLoopBackOff` pod can be empty: the container just restarted. `--previous` shows the run that crashed
- `logs` on a pod that never started (`Pending`, `ImagePullBackOff`) returns an error: there's no container yet. Look at events instead
- `get -o yaml` has more detail than `describe` but no events
- Events are kept for about an hour only
- `logs` on a pod with several containers needs `-c <container>`

## Related
- The object:: [[Kubernetes Pod]] (phases, container states, probes, QoS)
- Fields and `kubectl explain`:: [[Kubernetes manifest syntax]]
- The classic failures:: [[Kubernetes basics]]
- Where events come from:: [[Kubernetes architecture]] (kubelet, scheduler, controllers)
- Subtopic:: [[Kubernetes]]

## Flashcards
#flashcards

What's the difference between kubectl get pod and kubectl describe pod? :: get prints a one-line summary (what state: READY, STATUS, RESTARTS, AGE); describe prints a full report with config, container state reasons and events (why)
What's the difference between kubectl describe pod and kubectl logs? :: describe is Kubernetes' view of the pod (config, states, events); logs is the app's stdout/stderr
Pod is Pending or ImagePullBackOff: describe or logs? :: describe (the events). logs has nothing: the container never started
Pod is in CrashLoopBackOff: which command first? :: kubectl logs <pod> --previous (the crashed run), then describe for the exit code and reason
How do I see only a pod's events, without the whole describe? :: kubectl events --for pod/<pod> (1.26+), or kubectl get events --field-selector involvedObject.name=<pod>
How long are Kubernetes events kept by default? :: About 1 hour
What does READY 1/2 mean in kubectl get pods? :: 1 of the pod's 2 containers is ready
What does kubectl get pod -o yaml show that describe doesn't, and vice versa? :: -o yaml: the whole raw object. describe: the events
How do I read the logs of one container in a multi-container pod? :: kubectl logs <pod> -c <container>
How do I add the pod IP and node to kubectl get? :: -o wide
