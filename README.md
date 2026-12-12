# Sensitivity analysis in a pipe network

An interactive web page that explains **sensitivity analysis for implicit responses**, the topic of Lecture 5 (Engineering Optimisation), made for Assignment 5.

**Live page:** https://merpe24.github.io/EngOpt_workshop_AI_sensitivity/

## What it explains

When an objective such as a junction pressure only comes out of solving a system `A(x) p = q`, there is no formula to differentiate. The page uses a small four-junction, five-pipe water network to show:

- how the pressures and flows respond when you change a pipe's conductance;
- the gradient `df/dx_e` as engineering advice (widen or narrow each pipe);
- three ways to compute it: finite differences, direct differentiation and the adjoint method, and how their results and costs compare;
- why finite differences depend on the step size `h`;
- what the adjoint variable means, and the self-adjoint shortcut;
- when to choose direct vs. adjoint, by counting solves.

All numbers are computed live in the browser. The page is a single `index.html`, so there is nothing to install.

## Files

- `index.html`: the page
- `prompts.md`: every prompt given to the AI tool, in order, and the tool used
