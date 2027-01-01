# Hi, I’m Rafay

Software engineer · BSc (Hons) Computer Science, Durham University · [LinkedIn](https://www.linkedin.com/in/m-rafay-abbas/)

I like figuring out what slows software down. So far, that’s taken me from tracking down bottlenecks in a Java backend at Infasol to simulating gravity on Durham’s computing cluster.

[BipedalWalker code](https://github.com/guessedpants33/Artificial-Intelligence) · [Guardian analysis](https://github.com/guessedpants33/CMHSS) · [Dissertation poster](https://github.com/guessedpants33/guessedpants33/blob/main/Federated_Learning_Engineering_Poster.pdf)

## Selected projects

### Parallel N-body simulation

I built a gravitational simulator in C++ that tracks how bodies move and collide. The expensive part is working out how every body pulls on every other one. Doubling the number of bodies roughly quadruples the work.

I used OpenMP to split those calculations across CPU threads. On Durham’s Hamilton cluster, I measured a **9–10× speed-up with 16 threads**.

### Federated learning across devices, edge servers and the cloud

For my dissertation, I wanted to see whether I could speed up training across a network of IoT devices without sacrificing accuracy. I built a simulator in Python and PyTorch and wrote an adaptive controller called JUTO to coordinate training across all three layers.

On an IoT cybersecurity dataset with 1.98 million rows, my model reached **91.3% accuracy**. In simulation, I measured roughly **136× the throughput of FedAvg**.

[View my dissertation poster (PDF)](https://github.com/guessedpants33/guessedpants33/blob/main/Federated_Learning_Engineering_Poster.pdf) · For this earlier experiment, I used synthetic data to compare compression and client selection.

### [Teaching a simulated walker to balance](https://github.com/guessedpants33/Artificial-Intelligence)

I trained a two-legged walker to move forward by controlling its hips and knees. I implemented [Soft Actor-Critic](https://github.com/guessedpants33/Artificial-Intelligence/blob/main/src/agents/sac.py) for standard terrain and [TD3](https://github.com/guessedpants33/Artificial-Intelligence/blob/main/src/agents/td3.py) for a course with obstacles.

[Read my BipedalWalker report (PDF)](https://github.com/guessedpants33/Artificial-Intelligence/blob/main/docs/report.pdf)

### [How The Guardian covered food insecurity](https://github.com/guessedpants33/CMHSS)

When journalists covered food insecurity, how often did they write about neighbours organising help for each other?

I used topic modelling and keyword searches to compare coverage of mutual aid, food banks and welfare policy in *The Guardian* from 1999 to 2025. The share of articles matching my mutual aid keywords peaked in **2020**.

[Read my analysis (PDF)](https://github.com/guessedpants33/CMHSS/blob/main/docs/report.pdf)

### Other work

- **CIFAR-100** — I trained a compact image classifier and a conditional GAN in PyTorch, then explored how the generated images changed as I moved between points in latent space.
- **IBM SkillsBuild** — I built a VR story game in Godot where players explore a 3D environment and interact with objects to move the story forward.

## Experience

**Computer Systems Practical Demonstrator · Durham University**  
Oct 2025 – Mar 2026

I helped students debug C and assembly code in computer architecture, operating systems and embedded systems labs. I also marked practical work and gave individual feedback.

**Java Backend Intern · Infasol Limited**  
Jun – Aug 2025

I developed Java backend components and worked with the engineering team to test and review changes.

**Chief Information Officer · Nixor Hospital, a student-led NGO**  
Oct 2022 – Feb 2023

I automated email workflows and built tools to track patient waiting times and medical supplies.

## Education

**Durham University · BSc (Hons) Computer Science · 2:1 · 2023–2026**

I received a £15,000 merit scholarship and represented the Computer Science department at open days.
