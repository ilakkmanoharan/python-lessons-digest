---
title: "Problem 2: The Temperature Sensor"
date: "2026-01-07"
published: true
blog-type : “Python Lesson”
author : "Ilak"
current-publish : true
tags: ["chapter1"]
---

## Story

A sensor reports temperature as "36.5" (a string).
You must convert it to a number and increase it by 1.5.

## Question

Which code correctly produces 38.0?

## Options

**A)**

```bash
temp = "36.5"
print(temp + 1.5)

**B)**

```bash
temp = "36.5"
print(float(temp) + 1.5)

**C)**

```bash
temp = 36.5
print(str(temp) + 1.5)

**D)**

```bash
temp = int("36.5")
print(temp + 1.5)

**Correct Answer**

B

## Explanation

- Strings cannot be added to numbers
- float() converts numeric strings safely
- int("36.5") causes an error