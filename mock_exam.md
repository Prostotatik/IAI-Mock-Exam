1.
What type of uncertainty is represented when we have multiple possible interpretations of
information?
A. Vagueness
B. Epistemic uncertainty
C. Incompleteness
D. Ambiguity

2.
Which type of knowledge represents "knowing how" to do something?
A. Procedural knowledge
B. Declarative knowledge
C. Heuristic knowledge
D. Structural knowledge

3.
In first-order logic, what does the expression Vx(Student(x) -> HasID(x)) mean?
A. Some students have IDs
B. All IDs belong to students
C. If someone has an ID, they are a student
All students have IDs

4.
Which search algorithm guarantees finding the shortest path in an unweighted graph?
A. Depth-First Search (DFS)
B. Hill climbing
C. Random search
D. Breadth-First Search (BFS)

5.
In frame-based knowledge representation, what is the purpose of default values?
A. To validate user input
B. To improve computational speed
C. To establish security constraints
D. To provide assumed values when specific information is missing

6.
Which reasoning strategy would be most appropriate when you have a specific goal and
want to work backward to find supporting evidence?
A. Breadth-first search
B. Backward chaining
C. Forward chaining
D. Depth-first search

7.
In semantic networks, what do the edges (arcs) typically represent?
A. Logical operators
B. Relationships between concepts
C. Individual entities or concepts

8.
University Course Management System
You are given the following Prolog knowledge base about a university
course management system:

#Facts about students and their enrolled programs
enrolled(alice, computer_science).
enrolled(bob, mathematics) . enrolled(charlie,
computer_science) . enrolled (diana, physics) .
enrolled(eve, mathematics). enrolled(frank,
data_science) .
#Course levels
course level (computer science, undergraduate).
course_level (mathematics, undergraduate). course_level (physics,
graduate). course level(data science, graduate).
course level (artificial intelligence, graduate).
#Prerequisites for courses prerequisite (data_science,
computer_science). prerequisite (data_science, mathematics).
prerequisite(artificial intelligence, computer science) .
#Student skills has_skill(alice,
programming) . has_skill (alice,
analysis). has_skill(bob, analysis).
has_skill(bob, research) .
has_skill(charlie, programming) .
has skill(diana, research).
has_skill (diana, laboratory) .
has skill(eve, analysis). has skill(frank,
programming). has_skill (frank, analysis).
#Rules
can take (Student, Course) :-
enrolled (Student, Prereq),
prerequisite(Course, Prereq).
qualified for(Student, Level) :-
enrolled (Student, Course),
course_level (Course, Level).
Part (a): Query Results (4 marks)
State the answers to the query:
?- has_skill(X, programming).
List all values of X.
Part (b): Writing Queries (4 marks)
Write the Prolog query to find "Which students are enrolled in undergraduate courses?"
Part (c): True/False Evaluation (3 marks)
Is the following query true or false? Explain your answer.
?- prerequisite(artificial_intelligence, mathematics).
Part (d): Query Tracing (5 marks)
Trace the solutions to the query:
?- can_take(alice, Y).
Show all possible values of Y and explain how each solution is derived.
Part (e): Adding New Facts (4 marks)
You need to add new information to the knowledge base: 1. "George is enrolled in artificial
intelligence" 2. "George has research and programming skills"
Write the facts that should be added to the knowledge base.

9.
In predicate logic, the expression 3xVy knows(x,y) translates to:
A. Everyone knows everyone
B. Someone knows someone
C. There exists someone who knows everyone
D. For every person, there exists someone they know

10.
Which of the following best describes actuators in a robotic system?
A. Components that convert signals into physical motion
B. Components that sense the environment
C. Components that process information
D. Components that process information

11.
What distinguishes reinforcement learning from supervised learning?
A. Reinforcement learning only works with numerical data
B. Reinforcement learning uses labeled data, supervised learning does not
C. Reinforcement learning learns through rewards and penalties, supervised learning
uses labeled examples
Reinforcement learning is faster than supervised learning

12.
Which component of an expert system explains how conclusions were reached?
A. Knowledge Base
B. Inference Engine
C. Explanation Module
D. User Interface

13.
Which of the following applications typically does NOT use deep neural networks?
A. Image classification
B. Autonomous vehicle navigation
C. Speech recognition systems
D. Simple calculator applications

14.
What is the main difference between classification and regression in supervised learning?
A. Regression uses more training data than classification
B. Classification only works with numerical data
C. Classification predicts discrete categories, regression predicts continuous values
D. Classification is faster than regression

15.
Which of the following best describes the primary limitation of Artificial Narrow
Intelligence (ANI)?
A. ANI cannot process large amounts of data
B. ANI cannot learn from experience
C. ANI requires constant human supervision to function
D. ANI is designed to excel at one specific task but cannot transfer knowledge to
other domains

16.
What is the primary function of sensors in a robotic system?
A. To process information and make decisions
B. To process information and make decisions
C. To execute movements
D. To provide power to the system

17.
What distinguishes declarative knowledge from procedural knowledge?
A. Declarative knowledge is facts about the world, procedural knowledge is how to
do things
B. Declarative knowledge is faster to process
C. Declarative knowledge can only be represented in logic
D. Procedural knowledge requires more storage

18.
In a rule-based expert system, which component stores the current facts and data about
the problem being solved?
A. Inference Engine
B. Knowledge Base
C. Working Memory
D. Explanation Module

19.
Which of the following is an example of supervised learning?
A. A robot learning to navigate by trial and error
B. A robot learning to navigate by trial and error
C. Grouping customers based on purchasing behavior without predefined
categories
D. Predicting house prices based on historical data with known prices

20.
Which type of machine learning would be most appropriate for discovering customer
segments in a retail database?
A. Reinforcement learning
B. Supervised learning
C. Unsupervised learning
D. Semi-supervised learning

21.
In the context of Al ethics, which philosophical thought experiment questions whether
manipulating symbols equates to understanding?
A. The Turing Test
B. The Trolley Problem
C. The Chinese Room Argument
D. Schrödinger's Cat