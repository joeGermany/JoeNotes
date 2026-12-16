I am Joe Germany, a third-year undergraduate student at the American University of Beirut, double majoring in Mathematics and Physics.

# Research Interests
Broadly, I am interested in the intersections of machine learning, physics, and rigorous mathematics. My "basin of attraction" is around machine learning algorithms in application to physics and PDEs, but I greatly enjoy wandering off into new areas!

My work thus far can be viewed through the lens of four groups of collaborators.

With [Joseph Bakarji](https://www.josephbakarji.com/) and [Sara Najem](https://scholar.google.com/citations?user=SqWOv0cAAAAJ&hl=en), I have worked on developing data-driven techniques for Hamiltonian systems that respect their underlying geometric properties (symplecticity) and explicitly impose dimensional consistency in discovering Hamiltonian expressions from data. Check out Paper [5].

With [Elie Abdo](https://sites.google.com/view/elie-abdo-website/) and other collaborators, I work on two main frameworks:
- the analysis of nonlinear and nonlocal partial differential equations, addressing questions of well-posedness and long-time behavior of solutions (see papers [4, 8]), and 
- the theory of (oft physics-informed) machine learning models, as demonstrated by paper [7] (and other projects in preparation!).

With [Sara Najem](https://scholar.google.com/citations?user=SqWOv0cAAAAJ&hl=en) (again :)), [Amer Mouawad](https://scholar.google.com/citations?user=MK6WseUAAAAJ&hl=en), and an incredible team, we have tried to attack the graph isomorphism problem (and the related vertex orbit partition problem) through diffusion-based signatures. We delineate the construction of the signatures and report extensive numerical experiments in paper [9]. We are working on follow-ups to better understand the strengths and limitations of our signatures and where they can lead us theoretically. Stay tuned!

With [Nathan Kutz](https://scholar.google.com/citations?user=kfT42KEAAAAJ&hl=en) and a team of collaborators, we have worked on creating a common task framework for evaluating scientific machine learning architectures, in an effort to provide a standardized way to compare the performance of these algorithms. Check out Papers [1, 2, 3, 6].

My network of collaborators (including for work in progress)!
![Collaborators Graph](Collaborations/CollaborationGraph.jpg)
**Navigate to the [[Collaborators and Acknowledgements]] page, where I explain the construction of the graph and include acknowledgements to the mentors that have impacted me the most.** 

# Publications*
<style>
ol[reversed] {
    padding-inline-start: 3rem;
}

@counter-style starred-decimal {
    system: extends decimal;
    suffix: "\2005. ";
}

ol[reversed] > li.starred {
    list-style-type: starred-decimal;
    position: relative;
}

ol[reversed] > li.starred::before {
    content: "*";
    position: absolute;
    right: calc(100% + 0.93em);
    top: 0.2em;
    font-size: 0.75em;
    line-height: 1;
}
</style>

<ol reversed>
	<li class="starred">R. Dbouk, <strong>J. Germany</strong>, A. E. Mouawad, S. Najem. <em>Probing the Symmetries of Strongly Regular Graphs and a Resolution of Two Conjectures of Babai</em>, 2026. <a href="https://arxiv.org/pdf/2612.24914">preprint</a></li>
	<li class="starred">E. Abdo, L. Chai, <strong>J. Germany</strong>, R. Hu, X. Yang. <em>Periodic and Divergence-Free Neural Networks: Approximation Theory and Applications to Nonlocal PDEs</em>, submitted, 2026. <a href="https://arxiv.org/pdf/2612.23977">preprint</a></li>
	<li><strong>J. Germany</strong>, M. Al Sayed, R. Dbouk, A. E. Mouawad, S. Najem. <em>A Hierarchy of Fast and Strong Signatures for Vertex Orbits</em>, submitted, 2026. <a href="https://arxiv.org/pdf/2611.12653">preprint</a></li>
	<li class="starred">E. Abdo, <strong>J. Germany</strong>, Q. Lin. <em>Magnetically Forced Electroconvection on Bounded Domains</em>, submitted, 2026. <a href="https://arxiv.org/pdf/2611.36119">preprint</a></li>
	<li><strong>J. Germany</strong>, E. Abdo, J. Bakarji. <em>EML Trees are Universal Approximators</em>, submitted, 2026. <a href="https://arxiv.org/pdf/2606.23179">preprint</a></li>
	<li>S. Riva, C. Introini, A. Cammi, D. Price, A. Yermakov, Y. Zhao, P. M. Wyder, J. Goldfeder, J. Williams, A. S. Rude, M. Tomasetto, <strong>J. Germany</strong>, J. Bakarji, G. Maierhofer, M. Cranmer, J. N. Kutz. <em>CTF4Nuclear: Common Task Framework for Nuclear Fission and Fusion Models</em>, submitted, 2026. <a href="https://arxiv.org/abs/2605.15549">preprint</a></li>
	<li><strong>J. Germany</strong>, J. Bakarji, S. Najem. <em>Discovery of Symbolic Hamiltonian Expressions with Buckingham-Symplectic Networks</em>, submitted, 2026. <a href="https://arxiv.org/abs/2604.00576">preprint</a></li>
	<li class="starred">E. Abdo, <strong>J. Germany</strong>, M. K. Hamdan, K. Kontar. <em>Long-time dynamics of the Nernst-Planck-Darcy System on </em>ℝ³, <strong>Physica D: Nonlinear Phenomena</strong>, 2026. <a href="https://arxiv.org/abs/2601.02208">preprint</a>; <a href="https://www.sciencedirect.com/science/article/pii/S0167278926002162">paper</a></li>
	<li>A. Yermakov, Y. Zhao, M. Denolle, Y. Ni, P. M. Wyder, J. Goldfeder, S. Riva, J. Williams, D. Zoro, A. S. Rude, M. Tomasetto, <strong>J. Germany</strong>, J. Bakarji, G. Maierhofer, M. Cranmer, J. N. Kutz. <em>The Seismic Wavefield Common Task Framework</em>, in <strong>International Conference on Learning Representations</strong>, 2026. <a href="https://arxiv.org/abs/2512.19927">preprint</a>; <a href="https://openreview.net/pdf?id=u4N7Kl6gzE">proceedings</a></li>
	<li>P. M. Wyder, J. A. Goldfeder, A. Yermakov, Y. Zhao, S. Riva, J. P. Williams, D. Zoro, A. S. Rude, M. Tomasetto, <strong>J. Germany</strong>, J. Bakarji, G. Maierhofer, M. Cranmer, J. N. Kutz. <em>Common Task Framework For a Critical Evaluation of Scientific Machine Learning Algorithms</em>, in <strong>Thirty-ninth Annual Conference on Neural Information Processing Systems</strong>, 2025. <a href="https://arxiv.org/abs/2510.23166">preprint</a>; <a href="https://openreview.net/forum?id=pkFKjmUE3L">proceedings</a></li>
	<li>P. M. Wyder, J. A. Goldfeder, A. Yermakov, Y. Zhao, S. Riva, J. P. Williams, D. Zoro, A. S. Rude, M. Tomasetto, <strong>J. Germany</strong>, J. Bakarji, G. Maierhofer, M. Cranmer, J. N. Kutz. <em>Common Task Framework For a Critical Evaluation of Scientific Machine Learning Algorithms</em>, in <strong>Championing Open-source Development in ML Workshop @ ICML 2025</strong>. <a href="https://openreview.net/forum?id=licgHdwg5y">proceedings</a></li>
</ol>
$^*$For the pure math and theoretical computer science papers, we adopt the convention of the community of listing authors in alphabetical order.

# Talks
## Research Talks
- "Playing Detective in a Masquerade of Dynamics and Topology," Complexity and Network Science Cluster event at AUB, presenting on paper [9] (December 8, 2026).
- "EML Trees are Universal Approximators," virtual invited talk for ENIQ (AI student organization) at the National University of Colombia (August 7, 2026).
- "What Functions can be Represented as Compositions of Other Functions?", First Lebanese Mathematics Day at the American University of Beirut (July 25, 2026), including presenting results from our EML paper [7]. [recording](https://youtu.be/QKek7gkOwwQ)
- "Long-Time Dynamics of the Nernst-Planck-Darcy System on $\mathbb{R}^3$," First Lebanese Mathematics Day at the American University of Beirut (July 25, 2026), on our paper [4].
- "Exactly Periodic, Divergence-Free Neural Networks and Applications to PDEs," AUB Math Seminar (May 5, 2026). [abstract](https://www.aub.edu.lb/fas/math/Pages/ags.aspx), [recording](https://youtu.be/Knq42VFpE6k).
- "Building Physics-Respecting Neural Networks for Hamiltonian Systems," presented at the Scientific Forum 2025 at the Lebanese University (December 16, 2025). [recording](https://youtu.be/LMDq0ZabNIA). 
  (Note: This talk was largely informal and targeted to STEM students at the Lebanese University; I used both English and Arabic.)
## Other Talks
- "My Path in Math," Lebanese University, as part of their math club seminar (November 18, 2026).
- "Vector Calculus, with applications to Electromagnetism and Fluid Mechanics," presented at the American University of Beirut, as part of the Math Tutoring Center revision sessions (January 28, 2026).
- LaTeX Workshop, presented at the American University of Beirut, as part of an initiative by the Math Society (October 29, 2025).

# Teaching Experience
- Teaching Assistant (American University of Beirut):
	- Fall 2026:
		- Physics 222: Computational Physics (Sara Najem)
		- EECE 490: Introduction to Machine Learning (Joseph Bakarji)
		- EECE 798K: Data-Driven Modeling in Science and Engineering (Joseph Bakarji)
	- Spring 2026:
		- EECE 798K: Data-Driven Modeling in Science and Engineering (Joseph Bakarji)
	- Fall 2025:
		- EECE 490: Introduction to Machine Learning (Joseph Bakarji)
		- Physics 222: Computational Physics (Sara Najem)
- Math Tutor at AUB’s Math Tutoring Center, helping with single- and multi-variable calculus, linear algebra, ordinary differential equations, and proof-based courses (honors linear algebra and real analysis).
	- Fall 2026
	- Summer 2026
	- Spring 2026
	- Fall 2025
- High School Math Summer Camp (AUB, Math Department):
	- Facilitator and Research Assistant, Summer 2026 (helped guide students through long-form problems, on which they presented posters at the end of the camp)
	- Facilitator, Summer 2025
- Earth Sciences Camp 2026: Gave a 6 hour crash course (to 25 students) on the basics of programming in Python, a taste of scientific computing, and an introduction into linear regression (with application to water quality data).
- Administrative Assistant in the Engineering Tutoring Center at AUB during Summer 2026.
- Python Crash Course for the incoming batch of students to the Graduate Program in Computational Science and to senior-year Physics students (6 hours; August 2026)

# Education
- Currently enrolled (started Fall 2024) in a B.S in Mathematics and Physics (double major), American University of Beirut 
	- Current GPA: 4.3/4.3
- International Baccalaureate Diploma, Saint Joseph School, Cornet Chehwan, Lebanon
	- Final grade: 43/45 on IB diploma with 7/7 in high-level mathematics, physics, and chemistry
	- Graduated as Valedictorian ([Valedictorian Address](https://www.facebook.com/100001623693571/videos/pcb.8039809246083119/1533947113823415))

# Honors and Awards
- Dean's Honor List for all semesters to date (Fall 2024, Spring 2025, Fall 2025, Spring 2026) 
- Recipient of prestigious **AUB President Merit Scholarship** (1 out of 8 university-wide; full tuition coverage)
- 1590/1600 SAT Score (790 Math; 800 English)
- 2022, 2023 participant in the high-school Summer Research Experience in Physics at AUB. I worked on the following projects:
	- Analytically and computationally analyzing the precession of mercury and the bending of light 
	- Analyzing diffusion in networks
	- Using Faster RCNN-like technology to track Whirligig beetles and analyzing their behavior
- 2018, 2022, 2023 National Robotics Champion (1st Place) in national World Robotics Olympiad competition
- Ranked 7th overall out of 71 teams in 2022 international World Robotics Olympiad (Senior Category) in Dortmund, Germany and 3rd worldwide in impromptu 2nd day challenge
- 1st Place in 2023 AUB Math, Science, and Technology Fair, presenting a project in computational physics on analyzing the emergence of chaos in the double pendulum
- Secretary General (1st Place) in 2023 GC LAU MUN and Diplomacy award (2nd Place) in 2022 LAU MAL competition

# Contact Information
Email: jmg15@mail.aub.edu
