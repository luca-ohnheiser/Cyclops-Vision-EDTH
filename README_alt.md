<p align="center">
	<img src="Logo_hackathon.png" alt="EuroDefense Hackathon logo" width="220" />
</p>

<h1 align="center">
	<img src="logo.png" alt="Cyclops Vision logo" width="64" />
	&nbsp;
	Cyclops Vision
</h1>

<p align="center">
	Monocular depth estimation for autonomous systems.<br />
	Passive, lightweight, edge-ready.
</p>

<p align="center">
	<a href="https://eurodefense.tech/">EuroDefense</a>
	·
	<a href="Presentation/index.html">Open slide deck</a>
</p>

<p align="center">
	<img src="Vortrag.jpg" alt="Cyclops Vision team presenting the project live at the EuroDefense hackathon" width="1000" />
</p>

<p align="center">
	Cyclops Vision presented live at the EuroDefense hackathon.
</p>

## Overview

Cyclops Vision is a software-defined depth sensing stack built during the EuroDefense hackathon. Instead of relying on stereo rigs, LiDAR, or laser rangefinding, we estimate depth from a single camera and turn a cheap passive sensor into a usable distance signal for autonomous platforms.

The core pitch is simple: a drone still needs to know how far an obstacle is, but hardware-heavy sensing is expensive, fragile, power-hungry, and often tactically visible. Cyclops Vision moves that problem into software.

## What We Built

- A monocular depth pipeline that recovers scene distance from a single RGB camera.
- A compact edge model optimized down to roughly `5 MB`.
- A passive alternative to active emitters, suited for small, attritable systems.
- A presentation demo that shows refined depth output directly in the browser via `Presentation/index.html` and `Presentation/depth_widget.html`.

## Why It Matters

Cyclops Vision is designed for environments where conventional sensing breaks the cost, size, or signature budget.

- Stereo needs two cameras, calibration, and loses usefulness at range.
- LiDAR is expensive, heavier, and actively emits.
- A single-camera software stack is cheaper, smaller, and easier to integrate on edge hardware.

In short: stereo-class utility, LiDAR-class ambition, without the usual payload and visibility penalties.

## Technical Summary

Our prototype focuses on three technical ideas.

1. Single-camera depth recovery.
	 We start from the observation that depth can be inferred monocularly from learned visual priors. The system takes one RGB stream and predicts scene depth without a stereo baseline.

2. Model optimization for edge deployment.
	 A central part of the project was compressing and refining the model so it becomes deployable on constrained hardware. In the deck, Cyclops is positioned at about `5 MB`, compared with much larger monocular depth baselines.

3. Passive sensing for real deployment.
	 The output is meant to serve as a software-defined depth sensor for platforms where active emission is undesirable and every gram, euro, and watt matters.

## Demo

The repository includes the full presentation deck in the `Presentation/` folder.

<p align="center">
	<img src="Software.png" alt="Cyclops Vision software demo showing depth output and finetuned comparison" width="1000" />
</p>

The software demo visualizes the predicted depth field and compares the standard model against the finetuned output used in the presentation.

- `Presentation/index.html` loads the full slide deck.
- `Presentation/depth_widget.html` contains the depth comparison widget used in the demo.
- `Presentation/slides/` contains the individual slides that explain the problem, the single-camera approach, the optimized model, and the cost/form-factor argument.

If you want to run the deck locally, start a static server in this folder and open `Presentation/index.html` in the browser.

## Project Context

This project was created in the context of the EuroDefense hackathon. The broader motivation behind the work is that three trends are colliding at once: low-cost autonomous systems are becoming mainstream, active-spectrum environments are getting harsher, and foundation-model-style perception is finally small enough to reach the edge.


