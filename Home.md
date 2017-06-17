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

## Approach
Surprisingly, when I first started my research on Multi-armed bandit algorithms for online advertising, I quickly found out that the solution would involve the knowledge of following
1. Hierarchical Logistic Regression
2. Bayesian statistics
3. Markov Chain Monte Carlo Simulation
4. Reinforcement Learning
5. Multi-criteria Optimization
6. Clustering
7. Fractional factorial experimental setup

So instead of presenting the complicated version of the solution, I am providing a simplified approach with the primary goal of explaining multi-armed bandit algorithms. Let us assume that the creative designer has come up with say 3 new creatives to be tested on various advertising channels (say 5), and we already know the best performing creative for each of the advertising channel

### A/B Testing
In a typical A/B testing setup, we would treat the best performing creative for each advertising channel as a control, and the three new creatives as treatment, so total 4 creatives would be need to be tested on each of the 5 advertising channel, totaling 5*4=20 combinations. The team would then decide on the best way of allocating the traffic, the number of observations (sample size) to each of these combinations, and the stopping criteria. The A/B test would be run till and result computed at the end of the test.  

Personally I like this approach a lot, very simple, elegant and easy to explain it to the managers. Then comes the judgement day, we are all in the meeting to review the results, a lot of us are excited and some of us are anxious, but we all have our own set of questions
1. Did the new creatives perform better than what we have? If yes, then by how much and was the effort worth it?
2. What was the cost of testing? And could we do a better job next time?

Based on our A/B test, we found that the creative 2 out-performed the control by 10% for a specific advertising channel, but under performed in another channel. Also we found that creative 1, under-performed in all but one channel, where the performance was equal to the control.  Finally creative 3 under-performed consistently. Now if we were to allocate a specific advertising budget to each channel say based on the click-thru-rate of the customers in that channel and the number of impressions to be bought to meet the marketing target, then it would be easy to allocate the budget to the creatives based on their performance. Note: We are purposefully ignoring the multi-channel attribution.

    

  


 


