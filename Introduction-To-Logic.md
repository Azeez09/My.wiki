#Logical
## Deduction
What distinguishes a correct pattern from one that is incorrect is that it must _always_ lead to correct cnclusions, i.e. they mst be correct so long as the premises on which they are based are correct. This is the defining criterion for what we call `deduction`.

It is noteworthy that there are patterns of reasoning that are sometimes useful but not satisfy this strict criterion. There is inductive reasoning, abductive reasoning, reasoning by analogy and so forth.


## Induction
``````Induction`````` is reasoning from the particular to general. The example shown below illustrate this.

If we see enough cases in which something is true and we never see casein which it is false, we tend to conclude that it is always true.

**Example**

_I have seen 1000 black ravens._

_I have never seen a raven that is not black._

_Therefore, every raven is black._

## Abduction
``````Abduction`````` is reasoning from the effects to possible causes. Many things can cause an observed result.
We often tend to infer a cause even when our enumeration of possible causes is incomplete.

**Example**

_If there is no fuel, the car will not start._

_If there is no spark, the car will not start._

_There is spark._

_The car will not start._

_Therefore, there is no fuel._

What if the car is in a vacuum chamber?

## Analogy

Reasoning by `Analogy` is reasoning in which we infer a conclusion based on similarity of two situations, as in the following example.

**Example**

_The flow in a pipe is proportional to its diameter._

_Wires are like pipes._

_Therefore, the current in a wire is proportional to diameter._

>**Note:**  Of all types of reasoning, deduction is the only one guarantees its conclusions in all cases, it produces only those conclusions that are logically entailed by one's premises. For this reason, in what follows, we concentrate entirely on deduction and leave these other forms of reasoning to others.
 
#Formalization
So far, we have illustrated everything with sentences in English. While natural language works well in many circumstances, it is not without its problems. Natural language sentences can be complex; they can be ambiguous; and failing to understand the meaning of a sentence can lead to errors in reasoning.

Even very simple sentences can be troublesome. Here we see two grammatically legal sentences. They are the same in all but the last word, but their structure is entirely different. In the first, the main verb is _blossoms_, while in the second _blossoms_ is a noun and the main verb is _sank_.

_The cherry blossoms in the Spring._

_The cherry blossoms in the Spring sank._


As an illustration of errors that arise in reasoning with sentences in natural language, consider the following examples. In the first, we use the transitivity of the better relation to derive a conclusion about the relative quality of champagne and soda from the relative quality of champagne and beer and the relative quality or beer and soda. So far so good.

_Champagne is better than beer._

_Beer is better than soda._

_Therefore, champagne is better than soda._


Now, consider what happens when we apply the same transitivity rule in the case illustrated below. The form of the argument is the same as before, but the conclusion is somewhat less believable. The problem in this case is that the use of nothing here is syntactically similar to the use of beer in the preceding example, but in English it means something entirely different.

_Bad sex is better than nothing._

_Nothing is better than good sex._

_Therefore, bad sex is better than good sex._



Logic eliminates these difficulties through the use of a formal language for encoding information. Given the syntax and semantics of the formal language, we can give a precise definition for the notion of logical conclusion. Moreover, we can establish precise reasoning rules that produce all and only logical conclusions.


Now, consider the following logic problem.

_If Mary loves Pat, then Mary loves Quincy. If it is Monday and raining, then Mary loves Pat or Quincy. If it is Monday and raining, does Mary love Quincy?_

As with the algebra problem, the first step is formalization. Let _p_ represent the possibility that Mary loves Pat; let _q_ represent the possibility that Mary loves Quincy; let _m_ represent the possibility that it is Monday; and let _r_ represent the possibility that it is raining.

With these abbreviations, we can represent the essential information of this problem with the following logical sentences. The first says that _p implies q_, i.e. if Mary loves Pat, then Mary loves Quincy. The second says that _m and r implies p or q_, i.e. if it is Monday and raining, then Mary loves Pat or Mary loves Quincy.

p => q
m ^ r => p V q


#Automation
The existence of a formal language for representing information an the existence of a corresponding set of mechanical manipulation rules together have an important consequence, viz. the possibility of _automated reasoning_ using digital computers.

The idea is simple. We use our formal representation to encode the premises of a problem as data structures in a computer, and we program the computer to apply our mechanical rules in a systematic way. The rules are applied until the desired conclusion is attained or until it is determined that the desired conclusion cannot be attained. (Unfortunately, in some cases, this determination cannot be made; and the procedure never halts. Nevertheless, as discussed in later lessons, the idea is basically sound.)


Although the prospect of automated reasoning has achieved practical realization only in the last few decades, it is interesting to note that the concept itself is not new. In fact, the idea of building machines capable of logical reasoning has a long tradition.

One of the first individuals to give voice to this idea was Leibnitz. He conceived of "a universal algebra by which all knowledge, including moral and metaphysical truths, can some day be brought within a single deductive system". Having already perfected a mechanical calculator for arithmetic, he argued that, with this universal algebra, it would be possible to build a machine capable of rendering the consequences of such a system mechanically.

Boole gave substance to this dream in the 1800s with the invention of Boolean algebra and with the creation of a machine capable of computing accordingly.

The early twentieth century brought additional advances in Logic, notably the invention of the predicate calculus by Russell and Whitehead and the proof of the corresponding completeness and incompleteness theorems by Godel in the 1930s.

The advent of the digital computer in the 1940s gave increased attention to the prospects for automated reasoning. Research in artificial intelligence led to the development of efficient algorithms for logical reasoning, highlighted by Robinson's invention of resolution theorem proving in the 1960s.

Today, the prospect of automated reasoning has moved from the realm of possibility to that of practicality, with the creation of _logic technology_ in the form of automated reasoning systems, such as Vampire, Prover9, the Prolog Technology Theorem Prover, Epilog, and others.

The emergence of this technology has led to the application of logic technology in a wide variety of areas.

_Mathematics._ Automated reasoning programs can be used to check proofs and, in some cases, to produce proofs or portions of proofs.

_Engineering._ Engineers can use the language of Logic to write specifications for their products and to encode their designs. Automated reasoning tools can be used to simulate designs and in some cases validate that these designs meet their specification. Such tools can also be used to diagnose failures and to develop testing programs.

_Database Systems._ By conceptualizing database tables as sets of simple sentences, it is possible to use Logic in support of database systems. For example, the language of Logic can be used to define virtual views of data in terms of explicitly stored tables, and it can be used to encode constraints on databases. Automated reasoning techniques can be used to compute new tables, to detect problems, and to optimize queries.

_Data Integration._ The language of Logic can be used to relate the vocabulary and structure of disparate data sources, and automated reasoning techniques can be used to integrate the data in these sources.

_Logical Spreadsheets._ Logical spreadsheets generalize traditional spreadsheets to include logical constraints as well as traditional arithmetic formulas. Examples of such constraints abound. For example, in scheduling applications, we might have timing constraints or restrictions on who can reserve which rooms. In the domain of travel reservations, we might have constraints on adults and infants. In academic program sheets, we might have constraints on how many courses of varying types that students must take.

_Law and Business._ The language of Logic can be used to encode regulations and business rules, and automated reasoning techniques can be used to analyze such regulations for inconsistency and overlap.

#Study of Logic
Although Logic is a single field of study, there is more than one logic in this field.here, we look at three different types of logic, each more sophisticated than the one before.


_Propositional Logic_ is the logic of propositions. Symbols in the language represent "conditions" in the world, and complex sentences in the language express interrelationships among these conditions. The primary operators are Boolean connectives, such as _and, or, and not_.

_Relational Logic_ expands upon Propositional Logic by providing a means for explicitly talking about individual objects and their interrelationships (not just monolithic conditions). In order to do so, we expand our language to include object constants and relation constants, variables and quantifiers.

_Herbrand Logic_ takes us one step further by providing a means for describing worlds with infinitely many objects. The resulting logic is much more powerful than Propositional Logic and Relational Logic. Unfortunately, as we shall see, many of the nice computational properties of the first two logics are lost as a result.
