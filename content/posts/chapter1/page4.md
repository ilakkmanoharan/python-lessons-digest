---
title: "Problem 4: Robot Energy Countdown"
date: "2026-01-07"
published: true
blog-type : “Python Lesson”
author : "Ilak"
current-publish : true
tags: ["chapter1"]
---

## Story

A robot must count down its energy from 5 to 1 and then stop.

## Question

Which loop works correctly?

## Options

**A)**

```bash
energy = 5
while energy > 0:
    print(energy)

**B)**

```bash
energy = 5
while energy > 0:
    print(energy)
    energy -= 1

**C)**

```bash
energy = 5
for energy > 0:
    print(energy)

**D)**

```bash
energy = 5
while energy < 0:
    print(energy)

**Correct Answer**

B

## Explanation

- Loop condition must change
- Without decrement → infinite loop
- for needs an iterable
- Condition must start as True