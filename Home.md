Welcome to the CampaignScript Wiki. CampaignScript is a [New Campaign Trail](https://www.newcampaigntrail.com/) modding tool based upon the principle of using natural language to script scenarios. It attempts to mimic as "natural" a style as possible to regular scenario writing, thereby minimising time spent on converting your writing to code.

# Quickstart
Here is a simple example script:

```
Question 1: How will you address economics?

- We will run to the left.
(This helps with your base, but may cause issues with moderates.)
Affects self by 0.005

- We will run to the right.
(This helps will crossover, but will demotivate your base.)
Affects self by -0.005

- Let's try to moderate.
(This answer pleases nobody, but also upsets nobody.)
Affects self by 0.01
```

As can be seen, in the script, a question is posed about economics. Three potential answers are then offered, with each presenting a different effect for the candidate. Feedback is placed in the brackets.

Comments can be presented like so:

```
# this is a comment and ignored

Question: Example question # this comment is also ignored
- Example answer
```