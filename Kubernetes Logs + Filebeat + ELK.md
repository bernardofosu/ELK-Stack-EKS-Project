# 📘✨ Complete Notes: Kubernetes Logs + Filebeat + ELK (With Emojis) 🚀📊

A fully simplified and complete explanation of **how Kubernetes generates logs**, **where they are stored**, and **how Filebeat sends them to ELK**, all with clean notes and emojis! 😄🔥

---

# 🟦 1️⃣ Kubernetes Logging — How It Works

Kubernetes does **not** store logs inside containers permanently. Instead:

### 📌 A container writes logs to **stdout** and **stderr**.

### 📌 Kubelet collects these logs and saves them as files.

The logs are stored on the **worker node**, not inside the pod.

📁 **Main log storage paths:**

### **A. Raw logs (pod-level):**

```
/var/log/pods/<namespace>/<pod-name>/<container-name>/0.log
```

### **B. Symlinked logs (for log collectors):**

```
/var/log/containers/
```

This is the **standard location** for tools like Filebeat, Fluentd, and Loki. 🎯

---

# 🟩 2️⃣ What Do Kubernetes Log File Names Look Like?

Inside `/var/log/containers/`, each container gets **one log file**:

```
<pod-name>_<namespace>_<container-name>-<container-id>.log
```

### Example:

```
boardgame-deployment-6c78c5f48d-abcde_default_boardgame-12345.log
```

📝 Breakdown:

- `pod-name` → boardgame-deployment-6c78c5f48d-abcde
- `namespace` → default
- `container-name` → boardgame
- `container-id` → Docker/CRI runtime ID

✔ **One container = one log file**
✔ **Two replicas = two log files**

---

# 🟧 3️⃣ Why `/var/log/containers/*boardgame*.log` Works

If your container name is **boardgame**, Kubernetes will generate log files that contain the word **boardgame**.

So Filebeat can filter logs like this:

```
/var/log/containers/*boardgame*.log
```

This matches:

```
boardgame-deployment-xxxx_default_boardgame-yyyy.log
```

🎯 Useful when you only want logs for a specific application.

---

# 🟦 4️⃣ How Filebeat Collects Logs

Filebeat runs as a **DaemonSet** → meaning it runs on **every worker node**.

### Filebeat steps:

1️⃣ **Harvester** reads logs line-by-line 📝
2️⃣ **Spooler** stores logs temporarily 📦
3️⃣ **Publisher** sends logs in batches 🚚

---

# 🟪 5️⃣ Filebeat Configuration Example

```yaml
filebeat.inputs:
  - type: container
    paths:
      - /var/log/containers/*boardgame*.log
    processors:
      - add_kubernetes_metadata:
          host: ${NODE_NAME}
```

✔ Collects logs only for **boardgame** containers.
✔ Adds Kubernetes metadata (pod name, namespace, labels).
✔ Perfect for searching in Kibana. 🔍

---

# 🟫 6️⃣ Log Flow in Kubernetes + ELK

```
Pod → Container → /var/log/pods → /var/log/containers
       ↓
   Filebeat (DaemonSet)
       ↓
   Logstash (parsing)
       ↓
   Elasticsearch (indexing)
       ↓
   Kibana (visualization)
```

### ✔ Filebeat reads logs from the worker node path

### ✔ Logstash parses logs using grok filters

### ✔ Elasticsearch stores logs using inverted indexing

### ✔ Kibana displays logs beautifully with filters & dashboards

---

# 🔍 7️⃣ Verify Logs on Worker Node

SSH into a worker node:

```bash
ls /var/log/containers/
```

You will see log files like:

```
boardgame-deployment-xxxx_default_boardgame-yyyy.log
```

To read logs directly:

```bash
cat /var/log/containers/*boardgame*.log
```

---

# ⭐ FINAL SUMMARY

| Concept         | Explanation                                               |
| --------------- | --------------------------------------------------------- |
| 📦 Pods         | Run containers that generate logs                         |
| 📝 Logs stored  | In `/var/log/pods` and symlinked in `/var/log/containers` |
| 🔗 Log files    | One per container                                         |
| 📤 Filebeat     | Reads from `/var/log/containers/*.log`                    |
| 🎯 Filter logs  | `*boardgame*.log` matches specific app logs               |
| 🚀 ELK Pipeline | Filebeat → Logstash → Elasticsearch → Kibana              |

### **YES — Every Kubernetes container creates a log file in `/var/log/containers`.**

### **YES — Filebeat reads logs from this directory to ship them to ELK.**

---

If you want, I can also add:

- 📊 Kibana index pattern guide
- 🧠 Logstash grok parsing examples
- 🖼️ Architecture diagrams

Just tell me! 😊
