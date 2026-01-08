---
title: "Problem 3: Secure Door Access"
date: "2026-01-07"
published: true
blog-type : “Python Lesson”
author : "Ilak"
current-publish : true
tags: ["chapter1"]
---

## Story

A secure lab opens only if:
- The badge is valid
- AND the person is an employee

## Question

Which condition correctly enforces this rule?

## Options

**A)**

```bash
if badge_valid or is_employee:

**B)**

```bash
if badge_valid and is_employee:

**C)**

```bash
if badge_valid == is_employee:

**D)**

```bash
if badge_valid & is_employee:

**Correct Answer**

B

## Explanation

- Both conditions must be True
- or allows unauthorized access
- == compares values, not logic intent
- & is not logical AND