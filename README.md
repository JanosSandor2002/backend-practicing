🇬🇧 English | [🇭🇺 Magyar](README_HU.md)

# backend-practicing

This repository is my backend development practice space — a place to experiment with different technologies and frameworks in order to deepen my understanding and compare approaches side by side.

## Repository Purpose

Unlike a production project, this repo is intentionally a **sandbox**. Each branch represents a separate learning track, focused on mastering a specific technology stack or framework in isolation. The goal is to build enough confidence and hands-on experience with each one that I can make informed decisions when applying them to real projects — for example, the NestJS and Spring Boot experience gained here feeds directly into my own SaaS projects.

## Branch Structure

There are currently **three active branches**, each dedicated to a different stack:

### `nodejs`
Raw Node.js practice, without a framework (or with minimal tooling). The goal here is to understand the underlying fundamentals — HTTP handling, routing, middleware logic, request/response lifecycle — without the abstractions that frameworks like NestJS or Express normally provide. This branch is meant to build a solid low-level foundation before relying on higher-level tools.

### `nestjs`
NestJS practice — covering modules, controllers, services, dependency injection (the IoC container), DTOs, and validation. A CRUD API is being built here (currently a Tasks CRUD), and I'm learning it in direct comparison with my Spring Boot background — many concepts (IoC, modular architecture, decorators) map surprisingly well onto what I already know from the Spring ecosystem.

### `spring-boot`
Spring Boot practice, following along with an **Udemy course**. The lessons and exercises from the course structure what gets built on this branch, focusing on layered architecture (controller–service–repository), JPA/Hibernate, and related best practices.

## Switching Between Branches

```bash
# List all branches
git branch -a

# Switch to a specific branch
git checkout nodejs
git checkout nestjs
git checkout spring-boot

# Pull down a branch that doesn't exist locally yet
git fetch origin
git checkout -b spring-boot origin/spring-boot
```

Since these branches represent independent practice tracks (and are not meant to be merged into one another), it's a good idea to run `git status` before switching, to make sure you're starting from a clean working directory.

## Notes

- Each branch is self-contained — code, dependencies, and structure differ intentionally between them.
- Commit history within each branch reflects incremental learning steps rather than a single coherent feature roadmap.
- This repo will likely grow over time as new technologies or frameworks are added as new branches.
