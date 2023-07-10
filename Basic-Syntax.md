The basic syntax of CampaignScript is very simple. Here is a commented example:
```
# Comments should be ignored

# Blank lines are also ignored (like above)

Question 1: Do you like the hit game Among Us? # opening a line with "Question" indicates that a new question is beginning, and ends the previous question. you can write anything you want until the first ":", so technically both "Question amogus sus:" and just "Question:" are valid

- no # the "-" denotes the start of an answer, and any space after that is truncated
(fuck you) # what is inside the brackets denotes the feedback for the answer
- yes
(sus)
- maybe # this answer has no feedback

Question 2: Another question! # this terminates the previous question and starts the new one.

- some answer
(cool)
- another one
(also cool)
```

# Questions

Questions are initiated by the phrase `Question`, followed by any length of a user-defined string (usually just a number), and then terminated by a colon (`:`), finally concluded by the question text. To clarify, here are some equally valid examples:

```
Question: How will you handle economics?
# The parser reads the question "How will you handle economics?"
```

```
Question 1: What is your opinion on public works?
# The parser reads the question "What is your opinion on public works?"
```

```
Question 1a: Why did you start a space war?
# The parser reads the question "Why did you start a space war?"
```

```
Question 17 (this one needs some extra work): President Biden just called you and offered you his endorsement. Response?
# The parser reads the question "President Biden just called you and offered you his endorsement. Response?"
```

# Answers

Answers are initiated by a dash (`-`), and then the answer text follows. They must be contained within a question. Here are some examples:

```
Question: Example question.
- Answer!
```

```
Question: Another example question.
-Answer without space following the dash.
```

# Feedback

Feedback is contained within answers, and is enclosed within parentheses (`()`). Feedback **is not mandatory** for answers (but is encouraged). Examples:

```
Question: Example question.
- Answer!
(You shot yourself in the foot with this one!)
```

```
Question: Another example question.
-Answer without space following the dash.
( Feedback with spaces inside the brackets. )
```