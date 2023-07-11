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

Answers are initiated by a dash (`-`), and then the answer text follows. They must be contained within a question. You can only have a maximum of four answers per question. Here are some examples:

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
-Answer without space following the dash.
( Feedback with spaces inside the brackets. )
```

# Answer Effects

There are currently three types of answer effects supported by CampaignScript (this is at the time of writing; this may be out of date): global effects, state effects, and issue effects.

## Global effects

Global effects can be initiated by the phrase `Affects` within an answer. Subsequently, the candidate must be specified by name, pk, or `self` (for affecting the player's candidate). The connective may be excluded for shorthand, and `Affects` may be shortened to `+`. Examples:

```
Question: Example question.
- Answer 1.
(Feedback)
Affects self by 0.1
Affects Trump by -0.05

- Answer 2!
(More feedback.)
+ Biden 0.05
+ 301 by -0.01
```

## State effects

State effects can be initiated by the phrase `Affects state` within an answer. Subsequently, specify the state (by name or pk; use "_" in place of spaces for places like "New York"). Then specify the amount by, and then then the affected candidate (connectives may be excluded for shorthand, and `Affects state` may be shortened to `+*`). Examples:

```
Question: Example question.
- Answer 1.
(Feedback)
Affects state Alabama by -0.2 for Trump
+* New_York 0.1 self
+* 1101 0.2 Biden
```

## Issue effects

State effects can be initiated by the phrase `Affects issue` within an answer. Subsequently, specify the issue in order of its display on the map list (or more precisely, its order; counting starts from 1), or its pk. The pk must be placed in the format of `pk_[pk goes here]`, for example: `pk_100`. Then specify the issue score to apply, and then then the affected candidate (connectives may be excluded for shorthand, and `Affects issue` may be shortened to `+-`). Examples:

```
Question: Test
- Answer
(Feedback)
+ self 0.1
Affects issue 2 by 0.5 with 1
+- 1 0.5 1
+- pk_114 by -0.6 with 2
```

**IMPORTANT:** If you are inserting issue effects via the list rather than pk, **ENSURE YOUR ISSUES_JSON DECLARATION COMES BEFORE THE ISSUE EFFECTS WHEN PASTING THE CODE 2.**