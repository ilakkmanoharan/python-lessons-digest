---
title: "Problem 13: Flexible Payment Calculator"
date: "2026-01-07"
published: true
blog-type : “Python Lesson”
author : "Ilak"
current-publish : true
tags: ["chapter2", "Functions & Data Structures"]
---

## Story

A billing function should accept any number of charges.

## Question

Which function handles this correctly?

## Options

**A)**

```bash
def total(a, b):
    return a + b

**B)**

```bash
def total(*charges):
    return sum(charges)

**C)**

```bash
def total(charges):
    return charges.sum()

**D)**

```bash
def total(**charges):
    return sum(charges)

**Correct Answer**

B

## Explanation

- *args captures variable positional arguments
- sum() works on numeric iterables