---
title: "Problem 11: Counting Unique Visitors"
date: "2026-01-07"
published: true
blog-type : “Python Lesson”
author : "Ilak"
current-publish : true
tags: ["chapter2", "Functions & Data Structures"]
---

## Story

A website logs visitor IDs, but duplicates exist.
You only want unique IDs.

## Question

Which solution works?

## Options

**A)**

```bash
visitors = [101, 102, 101, 103]
unique = list(visitors)

**B)**

```bash
visitors = [101, 102, 101, 103]
unique = set(visitors)

**C)**

```bash
visitors = (101, 102, 101, 103)
unique = tuple(visitors)

**D)**

```bash
visitors = {101: "A", 102: "B"}

**Correct Answer**

B

## Explanation

- Sets automatically remove duplicates
- Order is not guaranteed