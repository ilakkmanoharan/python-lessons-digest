---
title: "Problem 8: The Weather Forecast Machine"
date: "2026-01-06"
published: true
blog-type : “Python Lesson”
author : "Ilak"
current-publish : true
tags: ["chapter2", "Functions & Data Structures"]
---

## Story

A weather station repeats the same calculation many times:
convert Celsius to Fahrenheit.

## Question

Which code avoids repetition and works correctly?

## Options

**A)**

```bash
print(30 * 9/5 + 32)
print(25 * 9/5 + 32)

**B)**

```bash
def to_fahrenheit(c):
    return c * 9/5 + 32

print(to_fahrenheit(30))
print(to_fahrenheit(25))

**C)**

```bash
def to_fahrenheit:
    return c * 9/5 + 32

**D)**

```bash
def to_fahrenheit(c)
    print(c * 9/5 + 32)

**Correct Answer**

B

## Explanation

- Functions prevent duplication
- return sends the value back
- Parentheses and colon are mandatory