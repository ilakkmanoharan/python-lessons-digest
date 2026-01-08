---
title: "Problem 10: Protecting Critical Coordinates"
date: "2026-01-07"
published: true
blog-type : “Python Lesson”
author : "Ilak"
current-publish : true
tags: ["chapter2", "Functions & Data Structures"]
---

## Story

Satellite launch coordinates must never change after assignment.

## Question

Which structure guarantees this?

## Options

**A)**

```bash
coords = [41.9, -87.6]

**B)**

```bash
coords = (41.9, -87.6)

**C)**

```bash
coords = {"lat": 41.9, "lon": -87.6}

**D)**

```bash
coords = {41.9, -87.6}

**Correct Answer**

B

## Explanation

- Tuples are immutable
- Lists and dictionaries can be modified
- Sets are unordered