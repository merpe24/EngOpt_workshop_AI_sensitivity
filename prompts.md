# Prompts

**Tool:** Claude Code (CLI in Windows PowerShell), model Claude Opus 5.5.
Claude read the assignment brief and the Lecture 5 slides from my local folder (the course files are not in this repository), wrote `index.html`, and published previews. I reviewed each version and asked for changes.

Prompts are listed in the order I gave them. Prompts that only dealt with setup (installing Git, creating the repository) are kept too, marked *setup*.

---

## 1. First prototype

> hey, i want your help on the fifth assignment of optimization course, the detail could be found on C:\Users\Asus\Uni\Year 3\Sem 1\Optimization\A5 folder. I want to make a webpage to explain the fifth slide, which is sensitiviy because it is one of the topic that i dont fully understand. Lets start with the prototype and we will work from that

Result: first version of `index.html` with the interactive 4-junction pipe network, gradient bars, a finite-difference / direct / adjoint comparison table, a finite-difference error plot, an adjoint breakdown, a solve-count calculator and a "does the gradient predict reality?" check.

## 2. *setup* — GitHub

> I should start the github first right? So i create a repo?

## 3. *setup* — installing Git, keeping prompts

> (pasted a PowerShell error from running `! winget install ...` in a normal PowerShell window)
>
> And keep related prompt in prompt.md

## 4. *setup* — connect the repository

> already created on https://github.com/merpe24/EngOpt_workshop_AI_sensitivity.git

Result: `.gitignore` (blocks PDFs, MATLAB files and a `course/` folder), `README.md`, first commit pushed, GitHub Pages turned on.

## 5. Intuition first, calmer design

> I think right now there is too many numbers and ambiguity. I want you to make this intuitive and introduce number and example later, explain first why we need this and what could we benefit from using sensitivity. Also, make the page more minimalistic and easy for the eye so that it doesnt overwhelm you visually because the subject already is

Result: page rewritten in story order (the question, why sensitivity helps, play without numbers, the three methods as ideas, maths and numbers folded at the end). Minimal white design with one accent colour; numbers hidden behind a toggle.

## 6. Make the "three methods" section actually explain something

> really like the design but the Three ways to get the slope section doesnt help me understand anything, what are you tryna get at?

Result: the section now shows each method working on the same network. Wiggle: five mini-networks, each with one pipe widened and the customer's response. Ripple: five mini-networks showing how every junction's pressure shifts. Adjoint: one influence map plus a "water pushed × influence gain = effect" breakdown per pipe. The solve-count slider moved to the end as "why the count matters".
