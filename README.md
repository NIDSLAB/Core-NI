# Core-NI

**Core Network Intelligence** — the core research repository for the NSF CAREER project [*In-network GPU Integration for Vision-inspired Generative Inference*](https://www.nsf.gov/awardsearch/show-award/?AWD_ID=2542128) (Award #2542128), directed by the [NIDS Lab](https://github.com/NIDSLAB) at Wayne State University.

## Purpose

This repository anchors the CAREER project's effort to embed GPUs directly into programmable network routers, enabling real-time, in-network analysis of traffic as it passes through the network. It tracks the project's core research artifacts, ties together the sub-projects produced under this award, and serves as the entry point for anyone looking to understand or build on this line of work.

## Current Outcomes

- **[SketchVision](https://github.com/NIDSLAB/SketchVision)** — A vision-inspired detection framework that defends Content Delivery Networks (CDNs) against slow-and-low attacks. It encodes packet-level temporal patterns of all flows into a compact sketch image, applies a diffusion model tailored for sketch denoising, and runs a generative inference pipeline that forecasts each flow's mature state from early, partial observations, enabling early and robust detection under resource-constrained settings. (USENIX NSDI '26)
