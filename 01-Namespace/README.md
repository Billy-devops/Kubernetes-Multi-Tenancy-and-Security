# Kubernetes Namespace

## 📌 Objective

This project demonstrates how Kubernetes **Namespaces** provide logical isolation inside a single Kubernetes cluster.

Instead of creating multiple clusters for different teams or environments, Kubernetes allows us to divide one cluster into multiple isolated sections called **Namespaces**.

This is one of the core concepts used in enterprise Kubernetes environments to achieve multi-tenancy, security, and resource organization.

---

# 📖 Business Problem

Imagine an organization with three teams:

- 👨‍💻 Development Team
- 🧪 QA Team
- 🚀 Production Team

All teams need Kubernetes.

Without Namespaces:

- Every Pod exists together.
- Resource names conflict.
- Teams can accidentally modify each other's resources.
- Managing hundreds of applications becomes difficult.

Creating three separate clusters solves this problem but significantly increases infrastructure cost and operational complexity.

Kubernetes solves this using **Namespaces**.

---

# 🏢 Production Story

Suppose your company is running a single Kubernetes cluster.

Inside that cluster:

- Development team deploys microservices.
- QA team performs testing.
- Production team serves live customer traffic.

Instead of creating three Kubernetes clusters, the platform team creates three Namespaces.

```
Kubernetes Cluster

├── dev
├── qa
└── production
```

Each team works independently while sharing the same cluster.

This approach is called **Multi-Tenancy**.

---

# 🎯 What is a Namespace?

A Namespace is a **logical partition** inside a Kubernetes cluster.

It helps organize resources and isolate workloads.

Resources like:

- Pods
- Deployments
- Services
- ConfigMaps
- Secrets

can belong to different Namespaces.

---

# 🏗 Architecture

```
                 Kubernetes Cluster

        ┌──────────────────────────────┐

              dev Namespace
         Pods
         Deployments
         Services

        ──────────────────────────────

              qa Namespace
         Pods
         Deployments
         Services

        ──────────────────────────────

            production Namespace
         Pods
         Deployments
         Services

        └──────────────────────────────┘
```

---

# 📂 Files

```
01-Namespace/

README.md

namespace.yaml

deployment.yaml

service.yaml

screenshots/
```

---

# 🚀 Practical Overview

We will perform the following tasks:

1. Create a Namespace.
2. Deploy an Nginx application inside the Namespace.
3. Expose the application using a Service.
4. Verify that resources exist only inside that Namespace.
5. Observe isolation from the default Namespace.

---

# 💡 Production Use Cases

Namespaces are commonly used to separate:

- Development
- QA
- Staging
- Production
- Different business teams
- Multiple customers (Multi-Tenant Platforms)

---

# ✅ Advantages

- Logical Isolation
- Better Resource Organization
- Supports RBAC
- Works with ResourceQuota
- Supports LimitRange
- Simplifies Cluster Management
- Reduces Infrastructure Cost

---

# ⚠ Limitations

Namespaces do **not** provide complete network isolation.

To isolate network traffic, Kubernetes uses **NetworkPolicy**.

---

# Interview Questions

### What is a Namespace?

### Why do we need Namespaces?

### Namespace vs Cluster?

### Can Pods from different Namespaces communicate?

### What resources are Namespaced?

### What resources are Cluster-wide?

---

# Summary

Namespaces are the foundation of Kubernetes Multi-Tenancy.

Instead of creating multiple Kubernetes clusters, enterprises logically divide a single cluster into multiple Namespaces, making Kubernetes easier to manage, more secure, and cost-effective.