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

So instead of presenting the complicated version of the solution, I am providing a simplified approach with the primary goal of explaining multi-armed bandit algorithms. Let us assume that the creative designer has come up with say 3 new creatives to be tested on various advertising channels (say 5), and we already know the best performing creative for each of the advertising channel. I will first try to walk-through two hypothetical approached, one using the traditional A/B testing approach leading into a multi-armed bandit approach.  

### A/B Testing
In a typical A/B testing setup, we would treat the best performing creative for each advertising channel as a control, and the three new creatives as treatment, so total 4 creatives would be need to be tested on each of the 5 advertising channel, totaling 5*4=20 combinations. The team would then decide on the best way of allocating the traffic, the number of observations (sample size) to each of these combinations, and the stopping criteria. The A/B test would be run till and result computed at the end of the test.  

Personally I like this approach a lot, very simple, elegant and easy to explain it to the managers. Then comes the judgement day, we are all in the meeting to review the results, a lot of us are excited and some of us are anxious, but we all have our own set of questions
1. Did the new creatives perform better than what we have? If yes, then by how much and was the effort worth it?
2. What was the cost of testing? And could we do a better job next time?

To solve the allocation budget problem, if we were to set a marketing target, and then use the conversion rate of the control for each advertising channel, we could calculate the number of impressions per advertising channel required to meet the target and then allocate the budget to the advertising channel Note: We are purposefully ignoring the multi-channel attribution to keep things simple. 

To calculate the cost of the testing, we can easily compute by summing the difference between the conversion rate of the winning creative and the other creatives. If the number of creatives that under-perform with respect to the control, the more the cost and hence the risk of meeting the targets, this is not a desirable outcome, especially if we could somehow find out the losing creatives early-on and stop them prematurely? but what-if the creative performed poorly early-on just-by-chance? 

To put things in perspective, assume that we bought 1M impressions per channel and we randomly assigned an equal number of impressions across the 3 creatives and the control, and the observed conversions is measured as shown in the table below. In the first row for Channel #1, the control was the winner with the 20 conversions per 1000 imp., had we allocated all 1M impressions to the control, we would have got 80 conversions for 4000 imp., but due to testing we got only 60 conversions per 4000 imp., so the loss of 20 conversions per 4000 imp. would be the cost of testing, in totality we lost 219 conversions per 4000 imp to testing or nearly 38% of conversions, this is a huge cost to pay?    

![Table 1](https://github.com/ybhalerao/multi-armed-bandit/blob/master/images/table-1.JPG)

Table-1: Cost of testing 


### Multi-armed bandit testing
Now let us look at using a [multi-armed bandit](https://en.wikipedia.org/wiki/Multi-armed_bandit) algorithm to this experiment, the mathematics is explained in the later section. For simplicity, think of our experiment as a casino, with 20 slot machines each with a single arm, we call this machine a single-armed bandit, pulling an arm is analogous to displaying an impression to a visitor, and a reward would be a conversion, each slot machine would have a different pay out on each lucky pull. The gambler has to balance the act of exploring new slot machines hoping for higher reward versus exploiting the slot machine with the highest pay out. What complicates the scenario is that the gambler is unaware of what the pay out is for each slot machine. Historically the gambler problem was explained as a single giant slot machine with multiple arms and hence the name multi-armed bandit.

To begin with our multi-armed bandit algorithm testing, we would allocate all the impressions on the first day to the control creative for each of the advertising channel, and measure the number of impressions (m) and the conversions (y) for the control arm. So now for the next day we need to define a policy to allocate impressions to each of the 4 creative for each advertising channel. We will use the 'randomized probability matching' algorithm here, for Channel #1 say we obtain a conversion rate of 20 conversions per 1000 imp for control creative, giving us a conversion probability of 0.02 for each impression, so per the rpm policy the algorithm for every 1000 impressions would allocate 20 impressions to control creative and the remaining 980 impressions would be randomly distributed to the remaining 3 creatives. And let us say we observed [20, 10, 10, 20] conversions per 1000 impressions for control, creative #1, creative #2, and creative #3 respectively giving us the probabilities [0.02, 0.01, 0.01, 0.02]. The rpm policy would suggest the following allocation [0.546, 0.004, 0.007, 0.443] for control, creative #1, creative #2, and creative #3 respectively. If on the third day had we observed the same conversion probabilities, the allocation would not change. The allocations for the first 4 days of testing for channel #1 is summarized in the table below

![Table 2](https://github.com/ybhalerao/multi-armed-bandit/blob/master/images/table-2.JPG)

Table-2: Impressions allocations 

Based on the above impressions allocation and the probability of conversion, the cost of testing is shown in the table below

![Table 3](https://github.com/ybhalerao/multi-armed-bandit/blob/master/images/table-3.JPG)

Table-3: RPM policy cost of testing

As you can see, we used 4000 impressions and 4 days for channel #1 on our multi-armed bandit testing, this is the same number of impressions allocated for Channel #1 in our A/B testing example, but at a loss of only 8 conversions per 1000 impressions, contrast that to the loss of 20 conversions per 1000 impressions that is 4% reduction in the cost, and it only took us 4 days to identify the winner.  

We can repeat the above procedure for each of the channel individually or alternatively include all channels into a single large multi-armed bandit experiment to simultaneously optimize across all channels, again I am ignoring the multi-channel attribution and interactions effect. 

In the next section we will focus on the implementation

## Implementation
I am providing an R implementation of the multi-armed bandit algorithm. To start off we will need a function to estimate the number of conversions for every 1000 impressions for each creative for Channel #1 based on the conversion probability. This is also equivalent to simulating a single draw from a [binomial distribution](https://en.wikipedia.org/wiki/Binomial_distribution). The R code for this is 


`     get_conversions <- function(theta, impressions) {

        k <- ncol(theta)

        y <- rep(0.0, k)

        for (i in 1:k) {

            y[i] <- rbinom(1, size=impressions, prob=theta[i])

        }

        return(y)

    }
`

However in our case we don't know the probabilities, but we can learn the probabilities from the testing data that we collect, hence to  do this, we can use [Bayesian Statistics](https://en.wikipedia.org/wiki/Bayesian_statistics). If we think of each impression as a [bernoulli trial](https://en.wikipedia.org/wiki/Bernoulli_trial) with the user converting or non-converting, then the probability of obtaining 'y' conversions in 'n' impressions is simply 'y/n' in a frequentist approach, in a bayesian approach, we would think of this probability as a random variable which could take any value between [0, 1] with equal probability, we refer to this as our prior belief or simply the prior for the probability. Because the prior can take any value between [0, 1] with equal probability we call it as an uniform prior. 

Next we also know that on the first day of the multi-armed bandit testing we observed 20 conversions for 1000 impressions for the control creative on channel #1, thus y=20, and n=1000 is our data, which is a binomial distribution. 

Finally as per the famous [bayes theorem](https://en.wikipedia.org/wiki/Bayes%27_theorem), and applying some math to the problem (as discussed in the later section), we can determine the conversion probability for each creative for channel #1 using the [beta distribution](https://en.wikipedia.org/wiki/Beta_distribution) as beta(y+1, n-y+1) using the above data. The new function to get the probabilities is 
`

     get_probability <- function(conversion, impressions) {

       k <- length(conversion)

       theta <- matrix(nrow=1000, ncol=k)

       for (i in 1:k) {

            theta[,i] <- rbeta(1000, shape1=conversion[i]+1, shape2=impressions[i]-conversion[i]+1)

       } 

       return(theta)

    }
`

Now that we have both the above functions, we need one final function to compute the allocations for the next day. The easiest way is to use simulation. First we draw the conversion probability for each creative in channel 1, we then determine the advertising creative with the max probability and allocate the visitor to this channel, we repeat this process 1000 times, then we determine the count the number of times each advertising creative was allocated, finally from the count we determine the percentage of impressions to be allocated to each advertising channel. The R code for this function is

`
     get_allocations <- function(theta) {
        k <- ncol(theta)
        allocations <- table(factor(max.col(theta), level=1:k))
        return(allocations/sum(allocations))
     }

`
The R code is available in this file [mab-simulation.r](https://github.com/ybhalerao/multi-armed-bandit/blob/master/R/mab-simulation.r)                  
  
## Mathematics
The below image is the math for the multi-armed bandit, where we derive the equation to get the conversion probability given the data (conversions and impressions) from each day.

## Model to get conversion probability
![Math 1](https://github.com/ybhalerao/multi-armed-bandit/blob/master/images/mab-math.jpg)

## Model to get the allocation weight

# References
Steven L. Scott: A modern Bayesian look at the multi-armed bandit

 






  

   

    

  


 


