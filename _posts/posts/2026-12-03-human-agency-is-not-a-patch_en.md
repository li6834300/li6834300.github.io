---
layout: blog_post
title: "Human Agency Is Not a Patch"
author: Zhien Li
category: blog
lang: en
tags:
  - generative AI
  - simulation
  - medical education
  - educational technology
  - human oversight
---

This summer, at AMEE in Vienna, the lecture rooms and the exhibition hall were having two different conversations. Upstairs, almost every session I attended found its way to the same word: *human*. Human in the loop, human judgement, human validation, human agency. Downstairs, between the publishers and the university stands, the floor belonged to simulation: virtual patients at every level of authenticity, and, noticeably more than in previous years, AI simulation. The promises on the banners were remarkably uniform. Generate cases fast. Give feedback automatically. Scale.

I asked at several stands where the teacher fits in. Where does a tutor edit a case, overrule a piece of feedback, decide that this cohort needs something different? The answers came in two flavours. Putting a human in is expensive. And: that is on the roadmap.

---

![An architectural blueprint in which a human figure is drawn into the foundation of a building, beside a finished building with a small makeshift shed bolted onto its side, flat minimal illustration in purple and white](/images/2026-12-03-human-agency-is-not-a-patch.png)

## A roadmap is not an architecture

I believe the first answer. Cost is a real constraint, and nobody running a company is obliged to build what customers do not yet pay for. It is the second answer that worries me, because it treats human agency as a missing feature, something you add in version three. Software people have a name for that move. Security and privacy, we learned the hard way, are built in or they are bolted on, and the bolted-on kind is the kind people learn to click past.

Agency works the same way. If the teacher's judgement is not a first-class object in the system, something the data model knows about and the workflow waits for, then a review button added later is decoration. Picture a feedback engine whose output goes straight to the student. Two years later a "teacher may review" option appears. Review of what, exactly? The student has already read the feedback. The default, the thing that happens when nobody intervenes, is still the machine. The button exists; the authority does not.

## An irony that is forty years old

None of this is new. In 1983 Lisanne Bainbridge wrote a short paper called *Ironies of Automation*. Her point was that designers automate what they can and leave the human operator with whatever they could not, which tends to be the rare, messy, high-stakes part. The more automated the system, the less practice the human gets at exactly the moments their judgement matters.

A case-generating, feedback-giving simulation is a fine example. It handles the routine. The teacher is left with the student who argues back, the case that is subtly wrong for this curriculum, the feedback that is technically correct and pedagogically disastrous, and has the least context about any of them.

## What meaningful control would actually require

The idea of *meaningful human control*, developed by Filippo Santoni de Sio and Jeroen van den Hoven, offers two tests I find useful. *Tracking*: does the system respond to the reasons of the people responsible for it, not just to its own optimisation? *Tracing*: can an outcome be traced back to a person who understood enough to answer for it? Ben Shneiderman makes the complementary point that high automation and high human control are not opposite ends of one slider; good design gets both.

Translated into the questions I would want a university to ask before buying:

1. Can a teacher edit a case before students see it, and does the edit stick?
2. Can a teacher overrule a feedback judgement, and does the system learn the rule or only that one instance?
3. Can behaviour be changed per context: cohort, year, local guideline?
4. When feedback is wrong, can the system show what it did and why, so that someone can answer for it?

My guess is that the difference between simulation products, a few years from now, will not be how clever the model is. It will be whether a teacher, a supervisor or an assessor can genuinely step in.

A caveat, in fairness: this is an impression from walking a hall and talking to people, not a systematic product review, and individual products differ more than a blog post can show. But the pattern was visible enough to name. Agency that arrives in version three arrives as a patch.

*References:* Bainbridge, L. (1983). Ironies of automation. *Automatica, 19*(6), 775–779. · Santoni de Sio, F., & van den Hoven, J. (2018). Meaningful human control over autonomous systems: A philosophical account. *Frontiers in Robotics and AI, 5*, 15. · Shneiderman, B. (2020). Human-centered artificial intelligence: Reliable, safe & trustworthy. *International Journal of Human–Computer Interaction, 36*(6), 495–504.
