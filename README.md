# Hello, I’m Rafay, Sofware Engineer from Durham University

### Computer Science graduate from Durham University&nbsp;<img src="https://github.com/user-attachments/assets/df9f22c8-32b1-4198-88ba-aa5a6e55dff3" height="18" align="absmiddle" alt="" title="Durham University">

I like figuring out what slows software down. So far that’s taken me from tracking down bottlenecks in a Java backend to simulating how objects move under gravity.

My interests span **artificial intelligence**, **distributed systems**, **high-performance computing** and **immersive technologies**.

[LinkedIn](https://www.linkedin.com/in/m-rafay-abbas/) · [Dissertation](#dissertation) · [Projects](#projects) · [Experience](#experience)

## 🛠️ My Tech Stack

**Languages**

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/java/java-original.svg" width="38" height="38" alt="Java" title="Java">&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/python/python-original.svg" width="38" height="38" alt="Python" title="Python">&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/c/c-original.svg" width="38" height="38" alt="C" title="C">&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/cplusplus/cplusplus-original.svg" width="38" height="38" alt="C++" title="C++">&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/haskell/haskell-original.svg" width="38" height="38" alt="Haskell" title="Haskell">&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/javascript/javascript-original.svg" width="38" height="38" alt="JavaScript" title="JavaScript">

I’ve also worked with assembly and SQL.

**Libraries, engines and tools**

<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/pytorch/pytorch-original.svg" width="38" height="38" alt="PyTorch" title="PyTorch">&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/numpy/numpy-original.svg" width="38" height="38" alt="NumPy" title="NumPy">&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/godot/godot-original.svg" width="38" height="38" alt="Godot" title="Godot">&nbsp;&nbsp;
<img src="https://cdn.jsdelivr.net/gh/devicons/devicon@v2.16.0/icons/git/git-original.svg" width="38" height="38" alt="Git" title="Git">

I use OpenMP for parallel programming and Gymnasium with Box2D for reinforcement learning.

## 🎓 Durham University&nbsp;<img src="https://github.com/user-attachments/assets/df9f22c8-32b1-4198-88ba-aa5a6e55dff3" height="21" align="absmiddle" alt="" title="Durham University">

**BSc (Hons) Computer Science · 2:1 · 2023–2026**

I received a £15,000 merit scholarship and represented the Computer Science department at open days. In my final year, I also taught practical labs in computer systems.

### Dissertation

**Improving throughput in edge–cloud IoT systems using federated learning**

> When devices train a shared model, how much work can the system get through while keeping predictions accurate?

I built a hierarchical federated learning simulator in Python and PyTorch. To coordinate training across devices, edge servers and the cloud, I implemented an adaptive controller called JUTO.

On an IoT cybersecurity dataset with **1.98 million rows**, my system reached **91.3% accuracy**. In simulation, it achieved roughly **136× the throughput of FedAvg**.

[**Week 10 poster (PDF)**](https://github.com/guessedpants33/guessedpants33/blob/main/Federated_Learning_Engineering_Poster.pdf) · The poster uses a separate synthetic benchmark to compare compression and client selection.

[![Federated learning architecture and synthetic benchmark results](https://raw.githubusercontent.com/guessedpants33/guessedpants33/main/Federated_Learning_Engineering_Poster.png)](https://github.com/guessedpants33/guessedpants33/blob/main/Federated_Learning_Engineering_Poster.pdf)

## Projects

### 🦿 Teaching a two-legged robot to walk

I trained a simulated walker to balance and move forward by controlling its hips and knees. I used Soft Actor-Critic on standard terrain and TD3 on the harder course, tracking how quickly each agent learned.

[Standard terrain · SAC](https://github.com/guessedpants33/Artificial-Intelligence/blob/main/Reinforcement%20Learning%20Bipedal%20Walker/djsh68-agent-code-final.py) · [Hardcore terrain · TD3](https://github.com/guessedpants33/Artificial-Intelligence/blob/main/Reinforcement%20Learning%20Bipedal%20Walker/djsh68-agent-code-hardcore.py) · [Project report (PDF)](https://github.com/guessedpants33/Artificial-Intelligence/blob/main/Reinforcement%20Learning%20Bipedal%20Walker/rl_report.pdf)

### 🪐 Simulating gravity in parallel

In an N-body simulation, every object pulls on every other object. Double the number of objects and you roughly quadruple the number of pairs to consider.

I built a C++ simulator that updates positions and handles collisions, then used OpenMP to share the work across threads. On Durham’s Hamilton computing cluster, I measured a **9–10× speed-up with 16 threads**.

### 🖼️ Small neural networks for CIFAR-100

How much can a network learn with a tight parameter budget? I trained PyTorch models to classify and generate images. For the generators, I checked sample diversity, measured FID and looked at how one generated image changed into another as I moved between points in latent space.

### 🎮 A VR story game for IBM SkillsBuild

I built a learning experience in Godot where players explore a 3D environment and interact with objects as the story unfolds.

## Experience

**Computer Systems Practical Demonstrator · Durham University**&nbsp;<img src="https://github.com/user-attachments/assets/df9f22c8-32b1-4198-88ba-aa5a6e55dff3" height="14" align="absmiddle" alt="" title="Durham University">  
_Oct 2025 – Mar 2026_

I helped students debug C and assembly code in computer architecture, operating systems and embedded systems labs. I also marked practical work and gave individual feedback.

**Intern, Java Backend Development · Infasol Limited**  
_Jun – Aug 2025_

I developed Java backend components, investigated performance bottlenecks and worked with the engineering team to test and review changes.

**Chief Information Officer · Nixor Hospital, a student-led NGO**  
_Oct 2022 – Feb 2023_

I automated email workflows, patient wait-time tracking and medical stock monitoring so the team spent less time on manual administration.

