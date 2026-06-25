# Kubernetes + Playwright Projects

A hands-on learning repository that combines **Kubernetes**, **Playwright**, **DevOps**, and **Platform Quality Engineering** concepts through progressively advanced real-world projects.

The goal of this repository is to help engineers understand how automated testing workloads can be designed, deployed, scaled, and managed in cloud-native environments.

---

## 🎯 Learning Path

This repository contains multiple projects, each building upon concepts learned in previous projects.



---

# Project 1: Basic Test Pod Deployment

## 📖 Overview

The first project introduces the foundational Kubernetes concepts required to run Playwright tests inside a Kubernetes cluster.

You will learn how to package Playwright tests into a Docker image and deploy them as Kubernetes workloads using Pods, Deployments, Services, and ConfigMaps.

This project serves as the starting point for the entire Kubernetes testing journey.

---

## 🎯 Core Concepts Covered

* Kubernetes Pods
* Kubernetes Deployments
* Kubernetes Services
* ConfigMaps
* Containerized Test Execution
* Environment Variable Injection
* Basic Service Discovery
* Docker Image Creation
* Playwright Test Packaging

---

## 🚀 Project Information

### Project Name

`01-basic-test-pod`

### Description

Deploy Playwright tests as Kubernetes Pods with basic configuration and internal service communication.

---

## 🏗️ What You'll Build

### Dockerized Playwright Test Runner

A container image containing:

* Node.js
* Playwright
* TypeScript
* Automated test suite

### Kubernetes Resources

* Pod Manifest
* Deployment Manifest
* ConfigMap
* ClusterIP Service


---

## 🧠 Key Concepts Practiced

### Building Test Containers

Learn how Playwright tests are packaged into Docker images for portable execution.

### Pod Lifecycle Management

Understand how Kubernetes schedules, starts, and manages test containers.

### Configuration Management

Use ConfigMaps to inject:

* Base URLs
* Environment variables
* Timeout settings

### Basic Resource Allocation

Configure CPU and memory requests for test workloads.

### Service Discovery

Learn how Kubernetes Services enable communication between workloads inside the cluster.

---

## 📦 Deliverables

By the end of this project you will have:

* Dockerfile for Playwright test image
* deployment.yaml for test execution
* configmap.yaml for test configuration
* service.yaml for internal cluster access
* Working Playwright test container running in Kubernetes
* Project documentation and deployment instructions

---

## 🎓 Skills Gained

After completing this project, you will be able to:

* Build Playwright Docker images
* Deploy workloads to Kubernetes
* Manage Pods and Deployments
* Configure applications using ConfigMaps
* Understand Kubernetes networking basics
* Run automated tests in cloud-native environments

---

## ➡️ Next Project

### Project 2: Multi-Environment Test Execution

In the next project, you'll learn how to manage separate testing environments using:

* Namespaces
* Dev environments
* Staging environments
* Production environments
* Environment-specific configurations

This introduces real-world deployment strategies used by DevOps and Platform Engineering teams.

---

## 👨‍💻 Author

**Sangamnath Ingalalli**

Platform Quality Engineering | DevOps Testing | Kubernetes | Playwright
