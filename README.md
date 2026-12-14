# Maximum Numerical Discrepancy(Max-MND)

This repository provides an exact algorithm and two approximation algorithms for the Maximum Numerical Discrepancy (Max-MND) problem. Given a set `P` of `n` points on a two-dimensional grid, the goal is to find an axis-aligned rectangle `R` that maximizes the absolute difference between the number of points inside `R` and the expected count under a uniform distribution. The expected count is `n` times the fraction of the grid domain's area covered by `R`.

The two approximation algorithms use ε-sampling with ε-covers and the Range Counting Oracle (RCO) model, respectively. All implementations are written in C++17 and support research experiments that compare runtime and discrepancy across input sizes.

## Requirements

## Data Structure & Algorithm

## How to run(On Mac)
