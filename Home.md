# Multi-armed bandit algorithms

## Introduction
I was first introduced to the concept of multi-armed bandit algorithms, when we were brainstorming on how to efficiently allocate the marketing budget across various advertising channels, although I had built models to measure the various effects of advertising, and could be used to allocate the marketing budget efficiently, we always knew that there must be a better way to balance the two objectives, namely 
1. Efficiently allocate the budget to the advertising channels combination based on their utility to meet the marketing targets set for the team
2. Enable simultaneous exploration of newer combinations without overdue risking the first objective 

We had a model based on [game theory](https://en.wikipedia.org/wiki/Game_theory) to help us efficiently and fairly allocate the budget to solve for the first objective, and the exploration part was done my our marketers based on their research. So we were looking for a better solution that would enable us to:
1. Use a data-driven approach to balance the two objectives
2. Keep the cost of explorations to the minimum, so the ability to quickly test our hypothesis and eliminate the non-preforming tests early-on
3. Enable us to use human-judgement in the process

We started to look for a solution and the answers pointed towards programmatic advertising, but between now and programmatic advertising we had the multi-armed bandit algorithms that could come to our rescue.

## Solution
Surprisingly, when I first started my research on Multi-armed bandit algorithms for online advertising, I quickly found out that the solution would involve the knowledge of following
1. Hierarchical Logistic Regression
2. Bayesian statistics
3. Markov Chain Monte Carlo Simulation
4. Reinforcement Learning
5. Multi-criteria Optimization
6. Clustering
So instead of presenting the complicated version of the solution, I am providing a simplified approach with the primary objective of explaining multi-armed bandit algorithms. 

  


 


