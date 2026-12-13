---
layout: research-note
title: "Learning by Teaching: Applying Learning Science to the First Five Things to Teach a Computer"
subtitle: "An Instructional Framework for Computational Thinking, Human Agency, and AI-Supported Learning"
author: Jason Kronemeyer
date: 2026-12-13
categories:
  - education
  - artificial intelligence
  - computational thinking
tags:
  - First Five
  - learning science
  - learning by teaching
  - constructionism
  - adaptive scaffolding
  - productive struggle
  - knowledge transfer
  - AI literacy
status: draft
version: "0.1"
description: "A learning-science-informed instructional framework connecting the First Five domains with scaffolding, productive struggle, active learning, knowledge transfer, and human agency."
---

*This working paper develops the First Five as a learning-science-informed instructional framework. It distinguishes established research findings from the author's original framework and the instructional and research propositions introduced here.*

## Abstract

What can humans learn by teaching a computer? The *First Five Things to Teach a Computer* framework, developed by Jason Kronemeyer from his early experiences with personal computing, approaches this question through five foundational domains: Communication, Music, Art, Mathematics, and Gaming. Rather than positioning technology primarily as an instructor, the framework places the human in the role of teacher, requiring learners to articulate intentions, construct instructions, observe outcomes, diagnose errors, and refine their understanding.

This paper examines the First Five through established learning-science principles, including adaptive scaffolding, productive struggle, active learning, and knowledge transfer. Drawing on research in constructionism, learning by teaching, computational thinking, and metacognition, it proposes an instructional architecture that connects experiential computing activities to the development of conceptual understanding, problem-solving independence, and transferable capabilities. A seven-stage learning cycle provides a practical structure for designing, facilitating, and evaluating these experiences.

The paper also considers how generative artificial intelligence changes the relationship between human learners and computational systems. It proposes a complementary role for AI as a learning coach that supports inquiry without displacing human reasoning or agency. Finally, it outlines an initial research agenda for evaluating the framework across formal, informal, and intergenerational learning environments. The central proposition is that the educational value of computing lies not merely in what technology accomplishes, but in the human capabilities developed through teaching it.

**Keywords:** Learning by teaching; computational thinking; constructionism; learning science; artificial intelligence; adaptive scaffolding; productive struggle; knowledge transfer; digital literacy; human agency.

## 1. Introduction: What Can We Learn by Teaching a Computer?

When I received my first computer for Christmas in 1983, I was not thinking about computational thinking, artificial intelligence, or the science of learning. I was trying to discover what I could make a computer do. I taught it to say "Hello World." I programmed it to play "Jingle Bells." I used BASIC to draw the Columbia Space Shuttle, inspired partly by my childhood ambition to become an astronaut. I taught it to perform simple mathematical calculations. Eventually, I created a game of Roulette.

These experiences became the foundation for what I would later articulate as *The First Five Things to Teach a Computer*: Communication, Music, Art, Mathematics, and Gaming. First published as a framework in 2024 and expanded in 2026, the First Five emerged from a simple observation: teaching a computer requires the human to develop and express an understanding of what the computer is being asked to do (Kronemeyer, 2024, 2026).

This relationship reverses a familiar assumption about educational technology. Much of the discussion surrounding computers in education asks how technology can deliver instruction, personalize learning, or improve student performance. The First Five begins with a different question: What happens when the student becomes the teacher and the computer becomes the pupil?

The distinction is more than rhetorical. A learner who teaches a computer to reproduce a melody must consider the representation of notes, their sequence, and their duration. A learner who teaches a computer to draw an image must translate a visual intention into coordinates, geometric relationships, and executable instructions. A learner who develops a game must identify rules, conditions, interactions, and consequences. In each case, the computer produces observable behavior, but the educational opportunity lies in the reasoning required to produce, interpret, and revise that behavior.

This does not mean that every interaction with a computer produces meaningful learning. A student can copy a program without understanding it, follow instructions mechanically, or accept a generated result without evaluating its correctness. The educational value depends on the cognitive work that the learner performs.

Research on active learning, instructional scaffolding, productive failure, and knowledge transfer offers a foundation for understanding how these experiences might be designed to support deeper learning. A major synthesis by the National Academies of Sciences, Engineering, and Medicine (2018) emphasizes that learning is influenced by prior knowledge, motivation, culture, context, and opportunities to apply understanding across situations.

The emergence of generative artificial intelligence makes this inquiry particularly timely. Computers can now produce language, music, images, calculations, and games with increasingly limited human instruction. Activities that once required substantial programming effort can often be completed through a conversational request.

Yet completing a task is not equivalent to understanding it.

The question for education is therefore not simply how much intellectual work computers can perform, but which intellectual capabilities humans should develop and retain as computers become more capable.

This paper examines the First Five through established learning-science principles and proposes an instructional architecture for translating those principles into practice. Its purpose is not to claim that the First Five has already been empirically validated. Rather, it seeks to articulate a research-informed model that can guide curriculum development, instructional practice, and future evaluation.

## 2. The First Five as an Experiential Learning Framework

The First Five begins with five accessible experiences that introduce learners to fundamental relationships between human intentions and computational behavior. Although the original experiences involved programming in BASIC, the underlying concepts extend beyond any particular programming language or computing platform.

Communication introduces the challenge of representing information in a form that another system can interpret. Teaching a computer to display "Hello World" may appear trivial, but it establishes an important relationship between human intention, symbolic representation, and machine behavior. As learners progress, they encounter questions involving syntax, ambiguity, context, and interpretation. These questions remain relevant when communicating with contemporary AI systems, whose conversational capabilities can obscure the importance of precise instructions and careful evaluation.

Music introduces sequences, patterns, repetition, and timing. Programming a computer to reproduce "Jingle Bells" requires a learner to decompose a familiar auditory experience into components that can be represented computationally. The melody becomes a sequence of instructions, and the computer's performance provides immediate feedback about the adequacy of that representation. The same concepts can later support understanding of algorithms, automation, signal processing, and event-driven systems.

Art introduces spatial representation and the relationship between abstract instructions and visual outcomes. Drawing the Columbia Space Shuttle through programming required translating an imagined or observed form into coordinates, lines, and geometric relationships. Contemporary learners might use visual programming, digital fabrication, or computer-aided design, but the underlying challenge remains similar: how can an idea be represented precisely enough for a computational system to construct it?

Mathematics introduces formal relationships, symbolic operations, and logical consistency. Even a simple calculation requires a computer to interpret an operation according to defined rules. More advanced activities introduce variables, functions, conditional statements, and mathematical models. Learners can investigate not only whether a calculation is correct but also whether the mathematical representation adequately describes the problem they intended to solve.

Gaming integrates many of the concepts encountered in the earlier domains. A Roulette program requires rules, states, probability, interaction, and feedback. More broadly, game development encourages learners to consider how individual components interact within a system. The resulting experience creates opportunities to explore algorithms, randomness, decision-making, and the consequences of design choices.

These domains should not be understood as five isolated subjects. Their educational potential lies partly in the relationships among them. Sequencing appears in communication, music, and gaming. Representation connects language, art, and mathematics. Feedback and iteration operate across all five. Recognizing these recurring structures may help learners develop abstractions that can be applied beyond the original activity.

The First Five therefore offers a possible pathway from concrete experiences toward increasingly general computational understanding. Its central mechanism is the requirement that learners make their intentions explicit enough for a computer to act upon them.

However, this mechanism alone does not guarantee learning. To strengthen the framework as an instructional model, it is necessary to examine the conditions under which explanation, experimentation, feedback, and revision contribute to durable understanding.

## 3. Learning-Science Foundations

### 3.1 Constructionism and learning by teaching

The First Five has a natural conceptual relationship with constructionist approaches to education, particularly the work of Seymour Papert. In *Mindstorms: Children, Computers, and Powerful Ideas* (1980), Papert explored how computers could become instruments through which learners construct personally meaningful representations of ideas. His work challenged the assumption that computers should primarily deliver instruction, emphasizing instead the possibilities created when learners use computational systems to explore and construct knowledge.

The relationship between constructionism and the First Five is important, but it should not be confused with a claim of intellectual origin. The First Five is my original framework, developed independently from my early computing experiences. Constructionism provides a theoretical tradition through which those experiences can be examined.

The connection lies in the educational significance of making ideas tangible. A learner may believe they understand a sequence, a geometric relationship, or a mathematical rule. Attempting to express that understanding in a computational form creates an opportunity to discover whether the explanation is sufficiently complete and consistent.

The computer becomes a medium for externalizing thought. When its behavior differs from the learner's expectations, that discrepancy can expose assumptions that were previously implicit. Revising the instructions may require the learner to revise their understanding.

This process also resembles learning by teaching, in which preparing to explain or instruct another party can require learners to organize and elaborate their knowledge. In the First Five, however, the computer need not possess human-like understanding. It is the learner's responsibility to construct and test the explanation that creates the educational opportunity.

The distinction becomes especially important with generative AI. A system that can respond conversationally may appear to understand the learner's intention even when the learner has not developed a precise conceptual model. Instructional design must therefore ensure that conversational fluency does not substitute for demonstrated understanding.

### 3.2 Adaptive scaffolding

Instructional scaffolding concerns the support provided to learners as they undertake tasks that may initially exceed their independent capabilities. Wood, Bruner, and Ross (1976) examined how tutors assist young children in completing complex problem-solving tasks, establishing an influential foundation for understanding contingent instructional support.

Applied to the First Five, scaffolding suggests that learners should receive assistance appropriate to their existing knowledge and the demands of the activity. A beginner attempting to program a melody may need help understanding how notes are represented. A more experienced learner may benefit from questions about timing, repetition, or program structure.

The objective is not to eliminate difficulty. It is to make the learning challenge accessible while preserving the learner's responsibility for solving it.

Adaptive scaffolding also implies that assistance should change over time. As learners demonstrate understanding, support can be reduced. An instructor might initially provide an example of a conditional statement, later offer only a hint, and eventually ask the learner to construct the necessary logic independently.

This principle is particularly relevant to AI-supported instruction because an AI learning coach can potentially adjust explanations and prompts in response to a learner's progress. However, the appropriateness of that adaptation must be evaluated rather than assumed.

### 3.3 Productive struggle

Learning frequently involves encountering uncertainty, making mistakes, and revising incomplete understanding. The challenge for educators is distinguishing difficulty that contributes to learning from difficulty that merely creates frustration.

Manu Kapur's research on productive failure provides an important perspective. In a study involving eleventh-grade science students, Kapur (2008) found that learners who initially struggled with complex, ill-structured problems could subsequently outperform comparison groups on individual transfer measures, despite producing weaker solutions during their initial collaborative work. The findings demonstrate that unsuccessful initial problem-solving can sometimes prepare learners for deeper subsequent understanding.

The First Five offers numerous opportunities for productive struggle. A melody may play with incorrect timing. A drawing may appear distorted. A calculation may produce an unexpected result. A game may behave differently from its intended rules.

These failures can become learning opportunities when learners are encouraged to investigate their causes.

The instructional response matters. Immediately supplying a corrected program may resolve the technical problem while eliminating the opportunity to examine the learner's assumptions. Conversely, withholding all assistance may leave a learner unable to make meaningful progress.

Productive struggle should therefore be deliberately supported through questions, feedback, examples, and opportunities for revision. The goal is not failure itself, but the understanding that can emerge from examining and overcoming it.

### 3.4 Active learning and retrieval

Active learning emphasizes meaningful learner participation in constructing, applying, and evaluating knowledge. In a meta-analysis of 225 studies involving undergraduate STEM education, Freeman and colleagues (2014) found that active-learning approaches improved examination performance and reduced failure rates relative to traditional lecturing. These findings provide substantial evidence for the value of active learning in the settings studied, although they do not establish the effectiveness of every activity that might be described as active.

The First Five can support active learning because its activities require learners to produce something that can be tested. Yet the distinction between activity and learning remains important. A student who follows a sequence of instructions without making decisions may be physically or technologically active without engaging in substantial conceptual reasoning.

Instructional design should therefore require learners to explain choices, predict outcomes, compare alternatives, and revise their work.

Retrieval practice provides another relevant foundation. Roediger and Karpicke (2006) demonstrated that retrieving previously studied information could improve later retention compared with additional studying, particularly when learning was assessed after a delay.

Within the First Five, retrieval can be incorporated by asking learners to reconstruct an earlier solution without step-by-step guidance, explain a concept from memory, or apply previously encountered principles to a new task.

These practices help distinguish familiarity with an example from independently accessible understanding.

### 3.5 Application and knowledge transfer

The ultimate value of learning extends beyond successful performance on the original task. Learners should ideally develop knowledge that can be applied in unfamiliar situations.

The National Research Council's *How People Learn* emphasizes that transfer depends partly on the quality of initial understanding. Memorizing procedures may support performance in familiar circumstances without enabling learners to recognize when the same principles apply elsewhere.

This distinction is central to the First Five.

A student who learns to represent musical notes as a sequence may later recognize similar structures in programming a traffic signal. A student who uses coordinates to construct an image may apply spatial reasoning to robotics or digital mapping. A student who designs game rules may recognize comparable relationships in simulations or automated decision systems.

Such transfer should not be presumed simply because two activities share an underlying concept. Learners may need explicit opportunities to compare experiences, identify common structures, and explain how a principle applies in a different context.

The First Five provides a promising environment for designing these opportunities because its domains are different enough to make transfer meaningful while sharing important computational foundations.

## 4. Integrating Learning Science with the First Five

The four learning-science principles can be applied across the five domains without requiring a single prescribed curriculum.

| Domain | Learning activity | Scaffolding | Productive struggle | Transfer opportunity |
|---|---|---|---|---|
| Communication | Build a simple conversational program | Introduce syntax and representation progressively | Diagnose ambiguous or incorrect responses | AI prompting and human-machine interfaces |
| Music | Program a familiar melody | Begin with notes, then introduce timing and patterns | Investigate incorrect sequences or rhythms | Automation and event sequencing |
| Art | Construct a digital image | Progress from shapes to coordinates and transformations | Diagnose distorted or incomplete representations | CAD, mapping, and robotics |
| Mathematics | Develop a calculation or model | Introduce operations, variables, and functions progressively | Investigate incorrect assumptions or results | Data analysis and simulation |
| Gaming | Create a rule-based game | Begin with simple interactions and add complexity | Debug inconsistent rules or unexpected behavior | Systems modeling and decision-making |

The instructional significance of these activities depends on how they are facilitated.

Consider a learner attempting to reproduce a melody. A conventional task-completion approach might provide the necessary code and ask the learner to execute it. A learning-science-informed approach would begin by asking the learner to identify the melody's structure and determine how the computer might represent it.

The learner could then construct an initial program, observe its behavior, and investigate differences between the intended and actual output. Assistance would be provided when needed, but the learner would remain responsible for interpreting the problem and making revisions.

Once the melody is reproduced successfully, the instructor could introduce a transfer challenge: use the same sequencing principles to control a series of lights or automate another timed process.

The activity would no longer be evaluated solely by whether the computer played the correct notes. It would also be evaluated by whether the learner could explain the underlying representation, diagnose errors, and apply the concept elsewhere.

This approach can be extended across the First Five. In each domain, the computer provides a responsive environment in which ideas can be expressed and tested. The instructor, whether human or AI-supported, helps ensure that the learner performs the reasoning necessary to develop understanding.

## 5. The First Five Learning Cycle

To translate these principles into a repeatable instructional process, this paper proposes a seven-stage learning cycle.

The cycle is a new instructional synthesis developed for the First Five. It is informed by established learning-science concepts but should not be presented as an independently validated model.

### Stage 1: Imagine

The learner establishes an objective.

What should the computer do? What would successful behavior look like? Why is the task meaningful?

This stage connects learning to purpose and activates relevant prior knowledge.

### Stage 2: Explain

The learner articulates what the computer must know or do to achieve the objective.

This may involve describing a sequence, identifying variables, defining rules, or explaining relationships.

The purpose is to make assumptions visible before implementation.

### Stage 3: Teach

The learner translates the explanation into instructions that a computational system can execute.

Depending on the environment, this may involve programming, visual blocks, configuration, structured data, or carefully constructed natural-language instructions.

### Stage 4: Observe

The learner examines the computer's behavior and compares it with the intended outcome.

Observation should involve more than determining whether the result appears correct. Learners should be encouraged to identify what the output reveals about the system's interpretation of their instructions.

### Stage 5: Investigate

When results differ from expectations, the learner examines possible causes.

This stage creates opportunities for productive struggle, hypothesis formation, debugging, and conceptual revision.

### Stage 6: Refine

The learner modifies the instructions, representation, or underlying assumptions and tests the revised approach.

Instructional support can be adjusted as needed, with assistance gradually reduced as understanding develops.

### Stage 7: Transfer

The learner applies the resulting understanding to another task or domain.

Transfer activities should require more than repeating the original procedure. They should encourage learners to recognize underlying principles in a new context.

The cycle is iterative rather than strictly linear. Investigation may reveal that the original objective was poorly defined. Refinement may require returning to explanation. Transfer may expose a gap in understanding that was not apparent during the initial activity.

Reflection should accompany these stages. Questions such as "What did I expect?", "Why did the result differ?", and "What do I understand now?" can help learners examine their own reasoning.

The proposed cycle is intended to make the cognitive work of learning by teaching visible to learners, educators, and researchers.

## 6. Generative AI and the Changing Relationship Between Human and Computer

The First Five originated in an era when computers generally required explicit instructions expressed through relatively constrained programming environments. Generative AI changes that relationship by enabling computers to produce sophisticated outputs from natural-language requests.

A learner can now ask an AI system to compose music, generate artwork, solve mathematical problems, or create a game. The resulting artifact may be impressive even when the learner has limited understanding of how it was produced.

This creates an educational tension. AI can reduce barriers to experimentation and make complex computational capabilities accessible to more people. At the same time, it can perform intellectual work that learners might otherwise need to undertake themselves.

The distinction between productive assistance and counterproductive cognitive offloading is therefore central to AI-supported learning.

Microsoft's June 2026 paper, *Learning by Design: Learning Science Foundation of the Study and Learn Agent*, addresses this challenge by organizing its instructional approach around adaptive scaffolding, productive struggle, active learning, and application and transfer. The paper describes an AI learning agent designed to support understanding through questions, feedback, practice, and appropriately timed assistance rather than automatically providing completed solutions (Padte et al., 2026).

This approach offers a useful contemporary reference for extending the First Five, but it does not replace the framework's original premise.

The proposed relationship involves three complementary roles.

The **human as teacher** establishes objectives, develops explanations, evaluates outputs, and remains responsible for determining whether the computer's behavior is appropriate.

The **computer as pupil** executes instructions and produces observable responses that allow the learner to test and refine understanding. The term pupil is metaphorical; it does not imply that the system learns in the same manner as a human student.

The **AI as learning coach** provides instructional support through questions, hints, explanations, and feedback. Its purpose is to strengthen the learner's capacity to reason and act independently rather than assume responsibility for completing every task.

These roles are not mutually exclusive. The same AI system may function as the computational environment being instructed and as a source of instructional feedback. Nevertheless, distinguishing the roles helps clarify where educational responsibility should remain.

An AI learning coach might respond to a student's request for a complete program by asking what the program must accomplish, which components the student already understands, and where assistance is needed. It might offer a partial example, ask the learner to predict the result, or introduce a simpler problem that reveals the underlying concept.

Such behavior should be responsive rather than rigid. There are circumstances in which direct explanations, worked examples, or completed demonstrations are educationally appropriate. The objective is not to prevent learners from receiving answers, but to ensure that assistance supports the intended learning outcome.

The First Five provides a useful setting for examining these distinctions because the learner's responsibility for directing the computer is explicit.

As computational systems become more capable, the educational challenge may increasingly involve helping learners understand how to define objectives, evaluate generated outputs, identify limitations, and exercise judgment.

The ability to produce an artifact remains valuable. The ability to understand, question, and direct the system that produced it may become even more important.

## 7. Assessing Learning and Transfer

A central challenge in evaluating the First Five is distinguishing successful task completion from demonstrated learning.

A student may produce a functioning program through independent reasoning, guided instruction, copying, or AI generation. The artifact alone does not establish which cognitive processes occurred.

Assessment should therefore examine both the result and the learner's demonstrated understanding.

This paper proposes five assessment dimensions.

**Conceptual understanding** concerns the learner's ability to explain the principles underlying a computational activity. A student should be able to describe not only what a program does, but why it behaves as it does.

**Computational reasoning** concerns the ability to translate intentions into representations, instructions, rules, or models. Evidence may include decomposition of a problem, identification of relevant variables, and explanation of design choices.

**Problem-solving independence** concerns the learner's ability to investigate unexpected outcomes and make justified revisions. Assessment should consider how much assistance is required and whether dependence on that assistance decreases over time.

**Creative application** concerns the ability to adapt concepts to new ideas, purposes, or designs. Creativity should be evaluated in relation to the learner's reasoning and decisions rather than solely the novelty or appearance of an artifact.

**Knowledge transfer** concerns the ability to apply understanding beyond the original learning activity. A learner who programs a musical sequence might be asked to apply the same principles to a timed automation task.

These dimensions can be assessed through explanations, observations, debugging exercises, reflective journals, design revisions, and unfamiliar transfer challenges.

Delayed assessments are particularly important because immediate success may reflect temporary familiarity rather than durable learning. Research on retrieval practice demonstrates that performance measured shortly after instruction can differ from retention measured later (Roediger & Karpicke, 2006).

Evaluation should also document the assistance learners receive. A learner who completes a task with extensive AI support may demonstrate a different level of independence from one who completes a comparable task with limited guidance.

The purpose is not to penalize appropriate assistance. Rather, it is to understand how support contributes to the development of capabilities that learners can subsequently demonstrate independently.

## 8. Applications Across Learning Environments

Although the First Five originated in personal computing experiences, its potential applications extend across formal and informal educational environments.

In K-12 education, the framework could support interdisciplinary STEAM activities that connect computational thinking with communication, creative expression, mathematics, and engineering. The five domains provide multiple entry points for learners with different interests and experiences.

In libraries, makerspaces, and community technology programs, the First Five could provide an accessible progression from introductory digital activities toward increasingly sophisticated computational projects. Activities could be adapted to available equipment, participant interests, and local learning objectives.

The Les Cheneaux 4-H Exploration Lab offers a prospective setting for exploring these possibilities through its first-year mission, *Mission LCE-1: Water to Space*. Communication activities could involve environmental sensors and data reporting. Music could introduce the translation of measurements into sound. Art could support digital representations of vessels or spacecraft. Mathematics could be applied to buoyancy, distance, or energy calculations. Gaming could introduce simulations involving navigation, environmental conditions, and mission decisions.

These activities could create opportunities for intergenerational mentoring, with experienced community members contributing practical knowledge while younger learners explore computational representations and digital tools.

The framework may also have relevance for lifelong digital citizenship. Adults learning to use increasingly intelligent systems face challenges involving communication, evaluation, troubleshooting, and independent judgment. The First Five could provide a structure for investigating these capabilities through meaningful activities rather than focusing exclusively on particular software applications.

These applications remain proposals. Their effectiveness, accessibility, and suitability for different populations require empirical evaluation.

The National Academies' synthesis of learning research emphasizes the importance of culture, context, motivation, and individual differences across the lifespan. These considerations should inform any adaptation of the First Five to community-based or intergenerational settings (National Academies of Sciences, Engineering, and Medicine, 2018).

## 9. A Research Agenda for the First Five

The proposed integration of the First Five with learning science establishes a foundation for empirical investigation, but theoretical alignment should not be mistaken for evidence of effectiveness.

The primary research question is:

**Does learning through teaching computers, supported by learning-science-informed scaffolding, improve conceptual understanding, problem-solving independence, and knowledge transfer?**

Several supporting questions follow.

First, which activities within the First Five are most effective at developing particular computational concepts? Communication, music, art, mathematics, and gaming may offer different opportunities for understanding representation, sequencing, abstraction, feedback, and systems behavior.

Second, how does instructional scaffolding influence learner independence? Research should examine whether appropriately adjusted assistance helps learners develop capabilities they can subsequently demonstrate without support.

Third, under what conditions does productive struggle improve understanding? Not all difficulty is educationally beneficial. Studies should examine the relationship among task complexity, prior knowledge, feedback, and learner persistence.

Fourth, how does generative AI assistance influence the relationship between task completion and learning? AI-supported activities may improve immediate performance while producing different effects on independent reasoning, retention, or transfer.

Fifth, can learners transfer computational concepts across the five domains? This question is particularly important because the framework proposes that apparently different activities share underlying computational structures.

A preliminary pilot could compare three instructional conditions: conventional instruction, First Five activities without AI coaching, and First Five activities incorporating learning-science-informed AI coaching.

Participants could complete assessments before instruction, immediately afterward, and following a retention interval. Evaluation should include conceptual explanations, independent debugging tasks, and unfamiliar transfer problems.

A well-designed study would also account for prior computing experience, age, instructional time, accessibility needs, and differences among learning environments. Where feasible, participants or groups could be randomly assigned to instructional conditions. Where random assignment is impractical, a carefully designed quasi-experimental approach could provide preliminary evidence while acknowledging its limitations.

Qualitative observations and learner interviews could complement quantitative measures by examining how participants interpret tasks, respond to errors, use assistance, and describe changes in their understanding.

An initial pilot should be treated as an opportunity to refine the instructional model and its assessment instruments rather than as a definitive test of effectiveness.

Subsequent studies could investigate longer-term retention, transfer across domains, learner motivation, and implementation in different educational settings.

## 10. Conclusion: The Human Learns by Teaching

Computers have changed dramatically since I first taught one to say "Hello World" in 1983. The systems that once required explicit programming instructions can now respond to conversational requests, generate complex artifacts, and assist with increasingly sophisticated intellectual tasks.

Yet the educational significance of those early experiences remains relevant.

Teaching a computer requires us to confront the relationship between what we intend, what we understand, what we communicate, and what actually happens. When a computer behaves differently from our expectations, we have an opportunity to investigate not only the system but also the assumptions underlying our instructions.

The First Five provides an experiential framework for exploring these relationships through communication, music, art, mathematics, and gaming. Established learning science offers principles for making the resulting experiences more deliberate and educationally meaningful. Adaptive scaffolding can help learners engage with appropriate challenges. Productive struggle can create opportunities to investigate misconceptions. Active learning can encourage the construction and revision of understanding. Knowledge transfer can connect specific activities to more general capabilities.

The proposed seven-stage learning cycle brings these principles together into an instructional process that can be applied across different technologies and learning environments.

Generative AI introduces new possibilities for extending this approach, but it also reinforces the importance of preserving human intellectual responsibility. An AI learning coach can help learners investigate problems, receive feedback, and explore alternatives. Its educational value should be assessed by the understanding and independence it helps learners develop, not merely by the quality or speed of the outputs it produces.

The framework presented here remains a research-informed proposal rather than an empirically validated instructional model. Its next stage of development should involve curriculum implementation, systematic assessment, and research into the conditions under which learning by teaching produces durable and transferable understanding.

The enduring purpose of educational technology should not be simply to make computers more capable. It should be to expand what humans are capable of understanding, creating, evaluating, and accomplishing.

**The first five things we teach a computer may ultimately matter most because of what we learn in the process of teaching them.**

## References

Freeman, S., Eddy, S. L., McDonough, M., Smith, M. K., Okoroafor, N., Jordt, H., & Wenderoth, M. P. (2014). Active learning increases student performance in science, engineering, and mathematics. *Proceedings of the National Academy of Sciences, 111*(23), 8410–8415. https://doi.org/10.1073/pnas.1319030111

Kapur, M. (2008). Productive failure. *Cognition and Instruction, 26*(3), 379–424. https://doi.org/10.1080/07370000802212669

Kronemeyer, J. (2024, August 30). The First 5 Things to Teach a Computer. *Jason Kronemeyer*. https://www.jasonkronemeyer.com/blog/2025-10-22-first-5-things-to-teach-computer.html

Kronemeyer, J. (2026, October 12). What can a student learn by teaching a computer? From the First Five to STEAM, systems thinking, and AI readiness. *Jason Kronemeyer*. https://www.jasonkronemeyer.com/education/artificial%20intelligence/steam/2026/10/12/first-5.html

National Academies of Sciences, Engineering, and Medicine. (2018). *How people learn II: Learners, contexts, and cultures.* The National Academies Press. https://doi.org/10.17226/24783

National Research Council. (2000). *How people learn: Brain, mind, experience, and school: Expanded edition.* The National Academies Press. https://nap.nationalacademies.org/skim.php?chap=51-78&record_id=9853

Padte, A., Sarkar, A., Sparvell, M., & Jabbour, M. J. (2026, June). *Learning by design: Learning science foundation of the Study and Learn Agent* (Version 1.0). Microsoft. https://cdn-dynmedia-1.microsoft.com/is/content/microsoftcorp/microsoft/bade/documents/products-and-services/en-us/education/4105800-Microsoft-Learning-by-Design-white-paper.pdf

Papert, S. (1980). *Mindstorms: Children, computers, and powerful ideas.* Basic Books.

Roediger, H. L., & Karpicke, J. D. (2006). Test-enhanced learning: Taking memory tests improves long-term retention. *Psychological Science, 17*(3), 249–255. https://doi.org/10.1111/j.1467-9280.2006.01693.x

Wood, D., Bruner, J. S., & Ross, G. (1976). The role of tutoring in problem solving. *Journal of Child Psychology and Psychiatry, 17*(2), 89–100. https://doi.org/10.1111/j.1469-7610.1976.tb00381.x
