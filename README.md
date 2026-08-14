# Jenkins: 

Perfect! This is one of the highest ROI topics for experienced Java backend interviews because **almost every enterprise company uses Jenkins**.

---

# Topic 71: Jenkins

> **Interview Importance:** ⭐⭐⭐⭐⭐ (Very High)

Interviewers ask:

* What is Jenkins?
* Why do we use Jenkins?
* What is CI/CD?
* What is a Jenkins Pipeline?
* How did you use Jenkins?
* How does Jenkins work with Git, Maven, and Docker?

---

# The Problem Before Jenkins

Suppose your team has finished a feature.

Without Jenkins, every deployment is manual.

```text
Developer

↓

Copy latest code

↓

Compile manually

↓

Run tests manually

↓

Create JAR

↓

Deploy manually

↓

Start application
```

Problems:

* Time-consuming
* Human errors
* Different developers may skip steps
* Slow releases

---

# Solution

Use

## Jenkins

Jenkins automates the entire build and deployment process.

---

# What is Jenkins?

Jenkins is an **open-source Continuous Integration and Continuous Delivery (CI/CD) automation server**.

Simply remember:

> **Jenkins automatically builds, tests, and deploys applications whenever code changes are merged.**

---

# Real-Life Example

Imagine a factory.

Without automation,

workers perform every task manually.

With automation,

machines perform the same tasks consistently.

Jenkins is that automation machine for software development.

---

# High-Level Architecture

```text
Developer

↓

GitHub / Bitbucket

↓

Jenkins

↓

Maven Build

↓

Run Tests

↓

Create JAR

↓

Docker

↓

Deploy
```

---

# Why Do We Use Jenkins?

Jenkins automates:

* Building
* Testing
* Packaging
* Deployment
* Notifications

---

# What is Continuous Integration (CI)?

Suppose

5 developers

work on the same application.

Everyone pushes code daily.

Instead of manually combining code,

Jenkins automatically

```text
Pull Latest Code

↓

Build

↓

Run Tests

↓

Report Success/Failure
```

This is called

## Continuous Integration

---

# What is Continuous Delivery (CD)?

After the build succeeds,

Jenkins prepares

the application

for deployment.

```text
Build Success

↓

Create Deployable Artifact

↓

Ready for Production
```

Deployment may still require approval.

---

# What is Continuous Deployment?

Here

no manual approval.

```text
Merge Code

↓

Jenkins

↓

Deploy Automatically

↓

Production
```

---

# CI vs CD

| CI                            | CD                                |
| ----------------------------- | --------------------------------- |
| Integrates code automatically | Deploys application automatically |
| Build + Test                  | Release + Deploy                  |

---

# Jenkins Pipeline

A Pipeline

is simply

a sequence of automated steps.

Example

```text
Code

↓

Build

↓

Test

↓

Package

↓

Deploy
```

---

# Typical Pipeline

```text
Developer

↓

Commit

↓

Push

↓

Pull Request

↓

Code Review

↓

Merge

↓

Jenkins Trigger

↓

Maven Build

↓

JUnit Tests

↓

Create JAR

↓

Docker Image

↓

Deploy Container
```

---

# What Triggers Jenkins?

Usually

one of these:

* Code merged into main
* Scheduled time
* Manual trigger
* GitHub/Bitbucket webhook

Most companies use

```text
Merge

↓

Webhook

↓

Jenkins Starts Automatically
```

---

# Jenkins + Maven

Jenkins executes

```bash
mvn clean install
```

Maven

* Compiles
* Runs Tests
* Creates JAR

---

# Jenkins + Docker

After Maven creates

```text
application.jar
```

Jenkins

builds

```text
Docker Image

↓

Docker Container

↓

Deploy
```

---

# Spring Boot Example

```text
Developer

↓

GitHub

↓

Jenkins

↓

mvn clean install

↓

application.jar

↓

Docker Image

↓

Docker Container

↓

Embedded Tomcat Starts

↓

Application Running
```

---

# Banking Example

Suppose you finish

Employment Earnings enhancement.

Workflow

```text
Jira Story

↓

Feature Branch

↓

Code

↓

Pull Request

↓

Review

↓

Merge

↓

Jenkins

↓

Build

↓

JUnit Tests

↓

Package

↓

Deploy
```

Everything happens automatically.

---

# What if Build Fails?

Suppose

JUnit test fails.

Pipeline stops.

```text
Compile

✓

↓

Tests

✗

↓

Pipeline Stops
```

No deployment.

This prevents bugs

from reaching production.

---

# Interview Questions

## Q1. What is Jenkins?

**Answer**

> Jenkins is an open-source CI/CD automation server that automates software builds, testing, packaging, and deployment.

---

## Q2. Why do we use Jenkins?

**Answer**

> Jenkins automates repetitive tasks such as building applications, executing tests, packaging artifacts, and deploying applications, reducing manual effort and improving consistency.

---

## Q3. What is CI?

**Answer**

> Continuous Integration is the practice of automatically building and testing code whenever developers integrate changes into a shared repository.

---

## Q4. What is CD?

**Answer**

> Continuous Delivery prepares applications for deployment automatically, while Continuous Deployment automatically releases them to production without manual intervention.

---

## Q5. How did you use Jenkins?

**Answer**

> We used Jenkins to automatically build our Spring Boot applications using Maven, execute JUnit test cases, generate deployable JAR files, and trigger deployment through our CI/CD pipeline after approved code changes were merged.

---

# Scenario-Based Question

### Interviewer

**Explain your deployment process.**

### Strong Answer

> Developers worked on feature branches and submitted Pull Requests through Bitbucket. After peer review and approval, the changes were merged into the main branch. This triggered Jenkins through a webhook. Jenkins executed the Maven build, ran unit tests, created the application JAR, built a Docker image, and deployed the updated container. Since our application was built with Spring Boot, the embedded Tomcat started automatically when the container launched.

---

# Jenkins vs Maven

| Maven                | Jenkins                                   |
| -------------------- | ----------------------------------------- |
| Build tool           | Automation server                         |
| Compiles code        | Runs the build automatically              |
| Manages dependencies | Orchestrates the pipeline                 |
| Creates JAR/WAR      | Executes Maven, Docker, tests, deployment |

A simple way to remember it:

> **Maven knows *how* to build the application; Jenkins knows *when* and *in what order* to run the build and deployment steps.**

---

# Summary

| Concept          | Purpose                                            |
| ---------------- | -------------------------------------------------- |
| Jenkins          | CI/CD automation server                            |
| CI               | Automatically build and test code                  |
| CD               | Automatically prepare or deploy releases           |
| Pipeline         | Sequence of automated stages                       |
| Webhook          | Automatically triggers Jenkins after a code change |
| Jenkins + Maven  | Builds and packages the application                |
| Jenkins + Docker | Builds and deploys containerized applications      |

---

## 📍Progress

### Day 5 – DevOps & Tools

* ✅ Git
* ✅ GitHub
* ✅ Bitbucket
* ✅ Maven
* ✅ Jenkins
* ⏳ **Tomcat (Next)**
* ⏳ Jira
* ⏳ Confluence
* ⏳ Kafka (Interview Revision)
* ⏳ SSMS
* ⏳ SQuirreL SQL

---

### ⭐ Interview Tip

One of the most common senior-level questions is:

> **"Can you explain the complete flow from writing code to production?"**

By combining what we've covered so far, you can confidently explain the entire pipeline from **Git → Pull Request → Jenkins → Maven → Docker → Spring Boot/Tomcat → Production**, which is exactly the level of understanding interviewers expect from a Java backend engineer with around 4 years of experience.
