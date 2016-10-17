# Constraint satisfaction problem

Constraint satisfaction problems (CSPs) are mathematical problems defined as a set of objects whose state must satisfy a number of constraints or limitations. CSPs represent the entities in a problem as a homogeneous collection of finite constraints over variables, which is solved by constraint satisfaction methods.CSPs are the subject of intense research in both artificial intelligence and operations research, since the regularity in their formulation provides a common basis to analyze and solve problems of many seemingly unrelated families.

# Resolution of CSP
Constraint satisfaction problems on finite domains are typically solved using a form of search. The most used techniques are variants of backtracking, constraint propagation, and local search.

Backtracking is a general algorithm for finding all (or some) solutions to some computational problems, notably constraint satisfaction problems, that incrementally builds candidates to the solutions, and abandons each partial candidate c ("backtracks") as soon as it determines that c cannot possibly be completed to a valid solution.

In constraint satisfaction, local consistency conditions are properties of constraint satisfaction problems related to the consistency of subsets of variables or constraints. They can be used to reduce the search space and make the problem easier to solve. Various kinds of local consistency conditions are leveraged, including node consistency, arc consistency, and path consistency.

In computer science, local search is a heuristic method for solving computationally hard optimization problems. Local search can be used on problems that can be formulated as finding a solution maximizing a criterion among a number of candidate solutions.

# Research teams
* IBM Research - Haifa
https://www.research.ibm.com/haifa/dept/vst/bg.shtml

# Tools
* Consistency Based CSP Solver, http://aispace.org/constraint/
* Google Optimization Tools, https://developers.google.com/optimization/cp/


# Related articles and books
*  "Constraint Satisfaction Problems: CSP Formalisms and Techniques" by Khaled Ghedira

        Contents

        1. Foundations of CSP.
        2. Consistency Reinforcement Techniques.
        3. CSP Solving Algorithms.
        4. Search Heuristics.
        5. Learning Techniques.
        6. Maximal Constraint Satisfaction Problems.
        7. Constraint Satisfaction and Optimization Problems.
        8. Distibuted Constraint Satisfaction Problems.

* "Foundations of Constraint Satisfaction" by Edward Tsang

        Description: Foundations of Constraint Satisfaction discusses the foundations of constraint satisfaction and presents algorithms for solving constraint satisfaction problems (CSPs). Most of the algorithms described in this book are explained in pseudo code, and sometimes illustrated with Prolog codes (to illustrate how the algorithms could be implemented).

* "Tractable Classes of Binary CSPs Defined by Excluded Topological Minors" by David A. Cohen‚ Martin C. Cooper‚ Peter Jeavons and Stanislav Živný

        Description: Details about Tractable Classes of Binary CSPs Defined by Excluded Topological Minors | BibTeX data for Tractable Classes of Binary CSPs Defined by Excluded Topological Minors

* "The complexity of valued constraint satisfaction" by Peter Jeavons‚ Andrei Krokhin and Stanislav Živný

        Description: Details about The complexity of valued constraint satisfaction | BibTeX data for The complexity of valued constraint satisfaction

* "Binarisation via dualisation for valued constraints" by David A. Cohen‚ Martin C. Cooper‚ Peter Jeavons and Stanislav Živný

# Multi-objective evolutionary algorithms

Multi-objective evolutionary algorithms is an area of multiple criteria decision making, that is concerned with mathematical optimization problems involving more than one objective function to be optimized simultaneously. Multi-objective optimization has been applied in many fields of science, including engineering, economics and logistics.

# Key people and research teams

* Professor Peter J. Fleming
https://www.sheffield.ac.uk/acse/staff/peter_fleming

* Evolutionary Computing and Multi-Criteria Decision Making
https://www.sheffield.ac.uk/acse/staff/peter_fleming/ecmcdm

# Tools

* MOEA Framework is a free and open source Java library for developing and experimenting with multiobjective evolutionary algorithms (MOEAs) and other general-purpose multiobjective optimization algorithms. The MOEA Framework supports genetic algorithms, differential evolution, particle swarm optimization, genetic programming, grammatical evolution, and more. A number of algorithms are provided out-of-the-box, including NSGA-II, NSGA-III, ε-MOEA, GDE3, PAES, PESA2, SPEA2, IBEA, SMS-EMOA, SMPSO, OMOPSO, CMA-ES, and MOEA/D. In addition, the MOEA Framework provides the tools necessary to rapidly design, develop, execute and statistically test optimization algorithms.
http://moeaframework.org/

* This paper describes jMetal, an object-oriented Java-based framework aimed at the development, experimentation, and study of metaheuristics for solving multi-objective optimization problems. jMetal includes a number of classic and modern state-of-the-art optimizers, a wide set of benchmark problems, and a set of well-known quality indicators to assess the performance of the algorithms. The framework also provides support to carry out full experimental studies, which can be configured and executed by using jMetal’s graphical interface. Other features include the automatic generation of statistical information of the obtained results, and taking advantage of the current availability of multi-core processors to speed-up the running time of the experiments. In this work, we include two case studies to illustrate the use of jMetal in both solving a problem with a metaheuristic and designing and performing an experimental study.
http://www.sciencedirect.com/science/article/pii/S0965997811001219

# Relevant links

* COMOGA (Constrained Optimisation by Multi-Objective Genetic Algorithms) takes a dual perspective, considering a constrained optimisation problem sometimes as a constraint satisfaction problem, and sometimes as an unconstrained
optimisation problem. These two formulations are treated simultaneously,
using a single population, by basing each selection decision on the basis of
either constraint violation or function value. A simple adaptive feedback mechanism
couples the two formulations by adjusting the relative likelihood of these
choices. Unlike penalty function approaches, COMOGA dynamically adapts the
emphasis placed on constraint satisfaction and objective function value as the optimisation
proceeds, usually yielding final populations which are both feasible and
highly fit.
http://stochasticsolutions.com/pdf/comoga97.pdf

# Genetic algorithms

In computer science and operations research, a genetic algorithm (GA) is a metaheuristic inspired by the process of natural selection that belongs to the larger class of evolutionary algorithms (EA). Genetic algorithms are commonly used to generate high-quality solutions to optimization and search problems by relying on bio-inspired operators such as mutation, crossover and selection. They have been successfully applied to a wide range of real-world problems of significant complexity. This paper is intended as an introduction to GAs aimed at immunologists and mathematicians interested in immunology. We describe how to construct a GA and the main strands of GA theory before speculatively identifying possible applications of GAs to the study of immunology. An illustrative example of using a GA for a medical optimal control problem is provided. The paper also includes a brief account of the related area of artificial immune systems.

# Key people and research teams

* Genetic Algorithms Research and Applications Group (GARAGe)
http://garage.cse.msu.edu/

* John McCall, David E. Goldberg, Melanie Mitchell, Poli, Langdon, McPhee and Irfan Younas

# Related articles and books

* "Genetic algorithms for modelling and optimisation" by John McCall
http://ac.els-cdn.com/S0377042705000774/1-s2.0-S0377042705000774-main.pdf?_tid=392ea516-947e-11e6-8e7d-00000aab0f26&acdnat=1476718232_fb83f0ce7a3a5ed1b3e4353d6c910db0

* "Genetic Algorithms in Search, Optimization, and Machine Learning" by David E. Goldberg
https://www.amazon.com/dp/0201157675/?tag=stackoverfl08-20

* "An Introduction to Genetic Algorithms" by Melanie Mitchell
https://www.amazon.com/dp/0262631857/?tag=stackoverfl08-20

* "A Field Guide to Genetic Programming" by Poli, Langdon, McPhee
https://www.amazon.com/dp/1409200736/?tag=stackoverfl08-20

 * "Using Genetic Algorithms for Large Scale Optimizationof Assignment, Planning and Rescheduling Problems" by Irfan Younas
http://www.diva-portal.org/smash/get/diva2:708381/FULLTEXT01.pdf

# Useful links

* http://www.theprojectspot.com/tutorial-post/creating-a-genetic-algorithm-for-beginners/3
* http://improve.dk/implementing-a-simple-genetic-algorithm/