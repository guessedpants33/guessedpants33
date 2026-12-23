# Hello, I’m Rafay, Sofware Engineer from Durham University

### Computer Science graduate from Durham University&nbsp;<img src="https://github.com/user-attachments/assets/df9f22c8-32b1-4198-88ba-aa5a6e55dff3" height="18" align="absmiddle" alt="" title="Durham University">

I like figuring out what slows software down. So far that’s taken me from tracking down bottlenecks in a Java backend to simulating how objects move under gravity.

My interests span **artificial intelligence**, **distributed systems**, **high-performance computing** and **immersive technologies**.

[LinkedIn](https://www.linkedin.com/in/m-rafay-abbas/) · [Dissertation](#dissertation) · [Projects](#projects) · [Experience](#experience)

## Tech Stack

<table>
  <tr><td><strong>Languages</strong></td><td><img src="icons/java.svg" width="32" height="32" align="middle" alt="Java" title="Java">&nbsp;&nbsp;&nbsp;<img src="icons/python.svg" width="32" height="32" align="middle" alt="Python" title="Python">&nbsp;&nbsp;&nbsp;<img src="icons/c.svg" width="32" height="32" align="middle" alt="C" title="C">&nbsp;&nbsp;&nbsp;<img src="icons/cplusplus.svg" width="32" height="32" align="middle" alt="C++" title="C++">&nbsp;&nbsp;&nbsp;<img src="icons/haskell.svg" width="32" height="32" align="middle" alt="Haskell" title="Haskell">&nbsp;&nbsp;&nbsp;<img src="icons/javascript.svg" width="32" height="32" align="middle" alt="JavaScript" title="JavaScript">&nbsp;&nbsp;&nbsp;<img src="icons/assembly.svg" width="32" height="32" align="middle" alt="Assembly" title="Assembly">&nbsp;&nbsp;&nbsp;<img src="icons/bash.svg" width="32" height="32" align="middle" alt="Bash" title="Bash"></td></tr>
  <tr><td><strong>AI &amp; Machine Learning</strong></td><td><img src="icons/pytorch.svg" width="32" height="32" align="middle" alt="PyTorch" title="PyTorch">&nbsp;&nbsp;&nbsp;<img src="icons/tensorflow.svg" width="32" height="32" align="middle" alt="TensorFlow" title="TensorFlow">&nbsp;&nbsp;&nbsp;<img src="icons/scikitlearn.svg" width="32" height="32" align="middle" alt="scikit-learn" title="scikit-learn">&nbsp;&nbsp;&nbsp;<img src="icons/gymnasium.svg" width="32" height="32" align="middle" alt="Gymnasium" title="Gymnasium"></td></tr>
  <tr><td><strong>Scientific Computing</strong></td><td><img src="icons/numpy.svg" width="32" height="32" align="middle" alt="NumPy" title="NumPy">&nbsp;&nbsp;&nbsp;<img src="icons/pandas.svg" width="32" height="32" align="middle" alt="pandas" title="pandas">&nbsp;&nbsp;&nbsp;<img src="icons/matplotlib.svg" width="32" height="32" align="middle" alt="Matplotlib" title="Matplotlib">&nbsp;&nbsp;&nbsp;<img src="icons/jupyter.svg" width="32" height="32" align="middle" alt="Jupyter" title="Jupyter">&nbsp;&nbsp;&nbsp;<img src="icons/openmp.svg" width="32" height="32" align="middle" alt="OpenMP" title="OpenMP"></td></tr>
  <tr><td><strong>Databases</strong></td><td><img src="icons/sql.svg" width="32" height="32" align="middle" alt="SQL" title="SQL">&nbsp;&nbsp;&nbsp;<img src="icons/postgresql.svg" width="32" height="32" align="middle" alt="PostgreSQL" title="PostgreSQL">&nbsp;&nbsp;&nbsp;<img src="icons/mysql.svg" width="32" height="32" align="middle" alt="MySQL" title="MySQL">&nbsp;&nbsp;&nbsp;<img src="icons/mongodb.svg" width="32" height="32" align="middle" alt="MongoDB" title="MongoDB"></td></tr>
  <tr><td><strong>Web &amp; Typesetting</strong></td><td><img src="icons/html5.svg" width="32" height="32" align="middle" alt="HTML5" title="HTML5">&nbsp;&nbsp;&nbsp;<img src="icons/css3.svg" width="32" height="32" align="middle" alt="CSS3" title="CSS3">&nbsp;&nbsp;&nbsp;<img src="icons/latex.svg" width="32" height="32" align="middle" alt="LaTeX" title="LaTeX"></td></tr>
  <tr><td><strong>Graphics &amp; Simulation</strong></td><td><img src="icons/godot.svg" width="32" height="32" align="middle" alt="Godot" title="Godot">&nbsp;&nbsp;&nbsp;<img src="icons/box2d.svg" width="32" height="32" align="middle" alt="Box2D" title="Box2D">&nbsp;&nbsp;&nbsp;<img src="icons/blender.svg" width="32" height="32" align="middle" alt="Blender" title="Blender"></td></tr>
  <tr><td><strong>Developer Tools</strong></td><td><img src="icons/git.svg" width="32" height="32" align="middle" alt="Git" title="Git">&nbsp;&nbsp;&nbsp;<img src="icons/github-contrast.svg" width="32" height="32" align="middle" alt="GitHub" title="GitHub">&nbsp;&nbsp;&nbsp;<img src="icons/linux.svg" width="32" height="32" align="middle" alt="Linux" title="Linux">&nbsp;&nbsp;&nbsp;<img src="icons/docker.svg" width="32" height="32" align="middle" alt="Docker" title="Docker">&nbsp;&nbsp;&nbsp;<img src="icons/maven.svg" width="32" height="32" align="middle" alt="Maven" title="Maven">&nbsp;&nbsp;&nbsp;<img src="icons/gradle.svg" width="32" height="32" align="middle" alt="Gradle" title="Gradle"></td></tr>
</table>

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

### Year 3

#### 🦿 Reinforcement learning with BipedalWalker

I trained a simulated walker to balance and move forward by controlling its hips and knees. I used Soft Actor-Critic on standard terrain and TD3 on the harder course, tracking how quickly each agent learned.

[Standard terrain · SAC](https://github.com/guessedpants33/Artificial-Intelligence/blob/main/Reinforcement%20Learning%20Bipedal%20Walker/djsh68-agent-code-final.py) · [Hardcore terrain · TD3](https://github.com/guessedpants33/Artificial-Intelligence/blob/main/Reinforcement%20Learning%20Bipedal%20Walker/djsh68-agent-code-hardcore.py) · [Project report (PDF)](https://github.com/guessedpants33/Artificial-Intelligence/blob/main/Reinforcement%20Learning%20Bipedal%20Walker/rl_report.pdf)

#### 🪐 Parallel N-body simulation

In an N-body simulation, every object pulls on every other object. Double the number of objects and you roughly quadruple the number of pairs to consider.

I built a C++ simulator that updates positions and handles collisions, then used OpenMP to share the work across threads. On Durham’s Hamilton computing cluster, I measured a **9–10× speed-up with 16 threads**.

#### 🖼️ Deep learning on CIFAR-100

How much can a network learn with a tight parameter budget? I trained PyTorch models to classify and generate images. For the generators, I checked sample diversity, measured FID and looked at how one generated image changed into another as I moved between points in latent space.

#### 📰 Food insecurity and mutual aid in The Guardian (CMHSS)

I used topic modelling and keyword searches to analyse **13,670 articles** from *The Guardian* (1999–2025). I compared coverage of community-led support with coverage of food banks and welfare policy. The share of articles matching mutual aid keywords peaked in **2020**.

[Source code](https://github.com/guessedpants33/CMHSS) · [Project report (PDF)](https://github.com/guessedpants33/CMHSS/blob/main/report.pdf)

### Other projects

#### 🎮 A VR story game for IBM SkillsBuild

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

