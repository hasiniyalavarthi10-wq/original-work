# Behavior Cloning vs. Inverse Reinforcement Learning

Original work (ISM) by Hasini Yalavarthi.

A simulated two-joint robot arm reaches a goal while a hand (the obstacle) moves through its workspace.
One arm is trained with behavior cloning (BC) and one with inverse reinforcement learning (IRL).
Both train on two obstacle types (straight, wandering) and are tested on all four, including two they never saw
(stop-and-go, sudden-turn), with 100 matched test runs per method and obstacle type.

## View the website

Live page (GitHub Pages): https://hasiniyalavarthi10-wq.github.io/original-work/

The website is `index.html` with `data.json`, 12 side-by-side clips (`.mp4`) and 12 stills (`.jpg`).

## Notes

- Results come from one training run per method; 100 test runs gives roughly +/-10 percentage points.
- The simulator is a simplified discrete model. The 3D lab scenes only replay its runs.
- The simulation code was written with help from an AI assistant (Claude); the analysis and written text are my own.
