---
title: "Problem 14: Modifying Data Inside a Function"
date: "2026-01-07"
published: true
blog-type : “Python Lesson”
author : "Ilak"
current-publish : true
tags: ["chapter2", "Functions & Data Structures"]
---

## Story

A function adds a new shipment count to the list.

## Question

What happens after calling this function?
```bash
def add_shipment(data):
    data.append(20)

shipments = [10, 15]
add_shipment(shipments)
print(shipments)

## Options

**A)**

[10, 15]

**B)**

[20]

**C)**

[10, 15, 20]

**D)**

Error

**Correct Answer**

C

## Explanation

- Lists are mutable
- Functions receive references to mutable objects