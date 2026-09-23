# Methodology

Here's how this project actually works, step by step.

## 1. Look at what's on the network
First, I look at real traffic from our lab's testbed to see what's actually there, what devices are running, what protocols they use, and how they talk to each other. This tells me what kind of environment I'm working with.

## 2. Figure out which threats actually matter
CISA (the federal agency that publishes cybersecurity threats) puts out a huge list of known vulnerabilities. Most of them don't apply to our specific setup. This step narrows that list down to the ones that actually matter to the project, instead of treating every advisory as equally important.

## 3. Test the real ones
For the vulnerabilities that do look relevant, I try to actually recreate them on the testbed. This is where we stop guessing and start seeing what really happens.

## 4. See what actually breaks
When we observe the data, we watch what happens, does a device stop working, does the network act weird, or does something fail. This is the real-world proof that tells us how serious a threat actually is.

## 5. Teach a model to do this automatically
Once we have enough examples of "this environment + this vulnerability = this real impact," we use that to train a model. The goal is for it to eventually look at a new environment and predict which threats matter most and how bad they'd actually be.

## What I'm doing
I'm focused on steps 1 and 2 which has to do with looking at the data and building the features. Steps 3, 4 and 5 (actually testing things on the testbed) get done together with the networking side of the lab, but I use whatever data comes out of it.

## Tools I'm using
- **Python / pandas** — cleaning and analyzing the data
- **Our lab's ICS testbed** — where the real traffic and testing happens
- **CISA's ICS advisories** — the list of known threats we're comparing against