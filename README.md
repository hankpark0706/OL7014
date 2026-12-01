# OL7014 Integer Programming

<p align="center">
  <img src="assets/qrcode.png" alt="Repository QR code" width="220"/>
</p>

Course materials for **OL7014 Integer Programming** — lecture notes, interactive Python
demos, and Colab-ready notebooks, updated weekly as the course progresses.

📄 [Syllabus (PDF)](syllabus/%5B%EA%B0%95%EC%9D%98%EA%B3%84%ED%9A%8D%EC%84%9C%5D%EC%A0%95%EC%88%98%EA%B3%84%ED%9A%8D%EB%B2%95%28OL7014%29_26_2.pdf)

🎮 [IP Games](https://hankpark0706.github.io/ip-games/) — browser-based games for the classic IP models (knapsack, assignment, shortest path, transportation, min-cost flow). Nothing to install.

---

## Weekly materials

| Week | Date | Topic | Lecture note | Notebook | Video <img width="320" alt=""> | Misc |
|---|---|---|:---:|:---:|:---:|---|
| 1 | 8/25 | Optimization is everywhere; what is a convex problem | [week01](lecture-notes/week01-note.pdf) | | [Optimization: A Bootcamp for Machine Learning, Inverse Problems, and Control](https://www.youtube.com/watch?v=lPBPbGmw1_4) | |
| 2 | 9/1 | LP vs IP; reformulation tricks | [week02](lecture-notes/week02-03-note.pdf) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hankpark0706/OL7014/blob/main/notebooks/week1_knapsack.ipynb) | 1. [Optimization with Linear Programming (and the Simplex Algorithm), Main Ideas](https://www.youtube.com/watch?v=h5o1n1QMcmM)<br>2. [George Dantzig, The Accidental Maths Genius (Good Will Hunting in Real Life)](https://www.youtube.com/watch?v=xynFFqcSZDY) | **[HW#1](homework/hw01.pdf) out** (due 9/15) |
| 3 | 9/15 | Guest lecture and Gurobi tutorial | 1. [Gurobi Intelligence](lecture-notes/2609_KNDU_Gurobi%20Intelligence.pdf)<br>2. [Trusted AI for Defense Decisions](lecture-notes/2609_KNDU_Trusted%20AI%2BDefense%20Decisions.pdf) | | | **[HW1 solution](homework/hw01-sol.pdf)** |
| 4 | 9/18 | ML is optimization; classification as MILP | [week04](lecture-notes/week04-slide.pdf) | | | [TensorFlow Playground](https://playground.tensorflow.org/#activation=tanh&batchSize=10&dataset=circle&regDataset=reg-plane&learningRate=0.03&regularizationRate=0&noise=0&networkShape=4,2&seed=0.11962&showTestData=false&discretize=false&percTrainData=50&x=true&y=true&xTimesY=false&xSquared=false&ySquared=false&cosX=false&sinX=false&cosY=false&sinY=false&collectStats=false&problem=classification&initZero=false&hideText=false) |
| 5 | 9/22 | Classic IP models; network problems | [week05](lecture-notes/week05-note.pdf) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hankpark0706/OL7014/blob/main/notebooks/week5_transportation.ipynb) | | **[HW#2](homework/hw02.pdf) out** (due 10/13) |
| 6 | 9/29 | Deterministic location–allocation problem (LAP) | [week06](lecture-notes/week06-note.pdf) | | | |
| 7 | 10/6 | Alternative formulations; branch-and-bound | [week07](lecture-notes/week07-note.pdf) | [![Open In Colab](https://colab.research.google.com/assets/colab-badge.svg)](https://colab.research.google.com/github/hankpark0706/OL7014/blob/main/notebooks/week6_lap.ipynb) | 1. [Branch and bound in 3 mins](https://youtube.com/shorts/9-mG47YD61Q?si=RJ9YEXIhpd8nitPj)<br>2. [Branch and bound (full video)](https://www.youtube.com/watch?v=uCmGDXuEQic) | |
| 8 | 10/13 | Midterm review | | | | **[HW2 solution](homework/hw02-sol.pdf)** |
| 9 | 10/20 | **Midterm** | | | | Written exam |
| 10 | 10/27 | **Project topic pitch** | [Project pitch template](final-project/OL7014_project_template.pdf) | | | Oral presentation |
| 11 | 11/3 | Conference attendance | | | | - KNDU-KAIST : 11/3<br>- IAMSEC : 11/4 |
| 12 | 11/10 | - Project topic pitch (2nd round)<br>- Data-driven two-stage LAP 1 | [week12](lecture-notes/week12-note.pdf) | | | Oral presentation |
| 13 | 11/17 | Data-driven two-stage LAP 2 — out-of-sample evaluation, VSS, sample size | | | 1. [Two-stage stochastic facility location (Linderoth, from 47:24)](https://youtu.be/830fnYOJEZQ?t=2844)<br>2. [Bilevel programs under uncertainty: facility location and demand response (Zhang)](https://www.youtube.com/watch?v=rRzYETwoTHg)<br>3. [On-demand multimodal transit systems (Van Hentenryck)](https://sites.gatech.edu/pascal-van-hentenryck/2021/01/20/inaugural-informs-tsl-virtual-seminar-series)<br>4. [Kidney exchange (Dickerson, slides)](https://www.cs.cmu.edu/~arielpro/15896s16/slides/896s16-14.pdf)<br>5. [Integer programming for locating ambulances (Albert, slides)](https://www.slideshare.net/slideshow/integer-programming-for-locating-ambulances/53328884)<br>6. [Multi-stage stochastic programming for hurricane relief logistics (Song)](https://www.youtube.com/watch?v=6f6J2Z8oITw)<br>7. [Bounding and counting linear regions of deep neural networks (Serra)](https://mathinstitutes.org/videos/15140/view/) | Project prelim presentation 1 (oral) |
| 14 | 11/24 | Benders decomposition | | | | Project prelim presentation 2 (oral) |
| 15 | 12/1 | Cutting planes (branch-and-cut) | | | | |
| 16 | 12/8 | **Final project presentation** | [Team peer evaluation (Google Form)](https://docs.google.com/forms/d/e/1FAIpQLSc8rFXX29O6tMh5biKHm8EFQbhJ6STodunU23WNidaveMf51A/viewform) | | | Final slides & report due |

Lecture notes, notebooks, and demos are posted week by week — check back after each lecture.
