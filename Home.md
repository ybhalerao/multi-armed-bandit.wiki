# Multi-armed bandit testing

## Introduction
I was first introduced to the concept of multi-armed bandit testing, when we were brainstorming on how to efficiently allocate the marketing budget across various TV network/program/creative combinations, though I had built a [hierarchical linear model](https://en.wikipedia.org/wiki/Multilevel_model) to measure the various effects of advertising, and could be used to allocate the marketing budget efficiently, we always knew that there must be a better way to balance the two objectives, namely 
1. Efficiently allocate the budget to the TV Network/Program/Creative combination based on their utility to meet the marketing targets set for the team
2. Enable simultaneous exploration of newer combinations without overdue risking the first objective 

We had a [linear program](https://en.wikipedia.org/wiki/Linear_programming) to help us efficiently allocate the budget to solve for the first objective, and the exploration part was done my our marketers based on their research. So we were looking for a better solution that would enable us to:
1. Use a data-driven approach to balance the two objectives
2. Keep the cost of explorations to the minimum, so the ability to quickly test our hypothesis and eliminate the non-preforming tests early-on
3. Enable us to use human-judgement in the process

We started to look for a solution and the answers pointed towards [Addressable TV](http://altitudedigital.com/company-blog/programmatic-tv-definitions-projections-and-resources/), but between now and addressable TV we had the multi-armed bandit algorithms that could come to our rescue.

  


 


