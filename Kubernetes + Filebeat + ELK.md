# 🐳✨ Kubernetes + Filebeat + ELK — Clean Notes (With Emojis) 🚀

These notes explain **how Filebeat collects container logs in Kubernetes** and ships them to **Logstash → Elasticsearch → Kibana**. Based on your handwritten diagram! 🙌

---

# 🟦 **1️⃣ Filebeat in Kubernetes (DaemonSet)**

In Kubernetes, Filebeat is deployed as a **DaemonSet**, meaning:

- 📌 **One Filebeat pod runs on every worker node**
- 📥 It reads logs for **all containers** running on that node
- 🚚 Sends them to Logstash → Elasticsearch → Kibana

This ensures **full cluster log collection**.

---

# 🟩 **2️⃣ Where Container Logs Live in Kubernetes**

All container logs are written by Docker / container runtime to this path:

### 📂 **Log Path on Worker Nodes:**

```
/var/log/containers/*.log
```

Examples:

```
boardgame-app-xyz123.log
nginx-frontend-pod123.log
mongo-backend-abc456.log
```

✔ Each container gets its own log file.
✔ Filebeat watches this directory automatically.

---

# 🟧 **3️⃣ How Filebeat Reads These Logs**

### Filebeat → Logstash → Elasticsearch → Kibana

Flow:

```
📄 Pod Logs
   ↓
🐳 Container Runtime writes logs to /var/log/containers/
   ↓
🌍 Filebeat (DaemonSet) collects logs
   ↓
🔧 Logstash parses + filters
   ↓
🗄️ Elasticsearch stores
   ↓
📊 Kibana visualizes
```

---

# 🟪 **4️⃣ Pods → Containers Mapping**

A **Pod** may have:

- One container 🟦
- Multiple containers 🟨🟧

But **each container** has its own `.log` file under:

```
/var/log/containers/
```

Filebeat reads **every container log** on that node.

---

# 🟥 **5️⃣ Why Filebeat Is Perfect for Kubernetes**

- 🐳 Works as a DaemonSet → automatic log collection
- 📂 Reads logs directly from container runtime
- 🚀 Lightweight, fast, efficient
- 🔧 Integrates smoothly with Logstash for parsing
- 📊 Sends clean logs to ELK for visualization

---

# ⭐ **Summary**

| Component                   | Role                                    |
| --------------------------- | --------------------------------------- |
| `/var/log/containers/*.log` | Container logs directory on worker node |
| Filebeat (DaemonSet)        | Collects container logs                 |
| Logstash                    | Parses & enriches logs                  |
| Elasticsearch               | Stores indexed logs                     |
| Kibana                      | Dashboard UI                            |

---

If you want, I can add:

- A full Kubernetes ELK architecture diagram
- Filebeat DaemonSet YAML manifest
- Best practices for Kubernetes logging

Just tell me! 😊

# 🟦 Additional Notes Based on the Diagram

- 📦 **Pods contain one or more containers**, and each container writes its logs to the worker node.
- 📂 All container logs are stored under:

```
/var/log/containers/*.log
```

- 🐳 These log files are named after the pod + container, for example:

```
boardgame-app-12345.log
```

- 🚀 Filebeat (DaemonSet) runs on every worker node and automatically collects all container logs from this directory.
- 🔧 Logs are forwarded to **Logstash**, where parsing and enrichment happen.
- 🗄️ Then logs go to **Elasticsearch**, where they are indexed.
- 📊 Finally, logs become visible in **Kibana** dashboards.

# ⭐ Kubernetes Logging Flow Summary

```
Pod → Container → /var/log/containers/*.log → Filebeat (DaemonSet) → Logstash → Elasticsearch → Kibana
```
