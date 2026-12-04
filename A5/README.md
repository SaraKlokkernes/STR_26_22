# A5 – Reflect

**Group 22 · STR (Structures) · Building 308**

This is our reflection on the course. It ties together our tutorial in A3, our tool in A4 and the feedback we got. The first part is written as a group. Each of us then wrote our own reflection.

| Assignment | What we did | Link |
|---|---|---|
| A3 | **GitHub for OpenBIM**: a beginner video tutorial with written documentation on how GitHub can help AEC students collaborate, document and share knowledge | [A3](../A3) |
| A4 | **Column Support Check**: a Python tool and IDS that find columns standing on a slab with nothing underneath | [A4](../A4new) |
| A5 | This reflection | [A5](./) |

---

## 1. Group

### 1.1 Summary of the feedback on our tutorial (A3)

**What reviewers liked**
- The video gave a clear explanation of what GitHub is.
- It showed how GitHub can be used, both for group work and in an OpenBIM context.

**What reviewers suggested**
- The tutorial was quite general. Reviewers would have liked it to go into more detail.
- It should have been more of a step-by-step tutorial that viewers could watch and follow along with. Our video worked more as an information video about GitHub than as a hands-on guide.

**What we changed or would change**
- We agree that the tutorial stayed at an overview level. We chose this because it was aimed at beginners. The written documentation goes deeper than the video, but the video itself does not show much in practice.
- If we made it again, we would add a short screen recording of a real workflow: uploading a file, making a commit, opening an issue and making a pull request. We would use one of our own OpenBIM scripts, such as the A4 tool, as the example. This would make the tutorial more detailed and more useful for OpenBIM students.

Making the tutorial was also useful for ourselves. In A4 we used GitHub the way we described it in A3: one repository, a README that explains the tool, folders for each assignment, the model kept out of GitHub, and the change history tracked through commits.

### 1.2 Did the tool address the use case we identified? (A4)

Yes, mostly. Our claim from A2 was that columns should carry their load straight down to a supporting element and not onto a slab with nothing underneath. In A2 we only checked the new glulam columns by hand. The tool now checks all 211 columns in the B308X model in one run.

The result was:

- **161 of 211 columns (76 %)** have a clear load path.
- **46 columns on the 1st floor** stand on the 160 mm slab with nothing below. Most are in rows shifted from the ground floor columns. This is a real design question for the structural engineer.
- **4 columns at the building edge** have nothing modelled below. This is probably a modelling issue.

So the tool does what we wanted: it turns "check every column by hand" into "review only the 50 flagged columns".

The tool also showed its limits. On the first run, 89 columns were flagged by mistake, because the 600 mm ground slab was typed `FLOOR` and not `BASESLAB`. This taught us that the tool is only as good as the model. That is why we added the IDS, so the model is checked before the tool is run. The tool also only checks geometry. It does not check loads, strength or punching, and it does not follow load paths through transfer beams that are not directly below the column.

### 1.3 Which stage of Advanced Building Design does the tool work in?

**Mainly Stage C (Design).** At this stage the column grid is set, but it can still be changed cheaply. A flagged column can be moved, or a beam or wall can be added below it.

It could also be used:
- **Late in Stage B**, as a quick check when the first structural grid is placed on top of the architectural model.
- **In Stage D**, as a coordination check before the model is handed over, to make sure nothing was moved by mistake.

It is less useful in Stage A, because there is usually no structural model yet.

---

## 2. Individual reflections

<!-- Each group member fills in their own section. Delete the guidance comments before handing in. -->

### 2.1 Aurelia

#### My learning experience

**Where I started:**

Before starting this course, I had very limited experience with BIM and digital tools. I had worked a little with Revit and Python before, but my knowledge was rather basic. I had almost no experience with OpenBIM, IFC files or GitHub.

**Where I ended:**

Throughout the course, I became familiar with several new tools and gained a better understanding of how OpenBIM can be used in structural engineering. I learned how information can be extracted from IFC models and used for automated model checks. I also gained experience with GitHub as a platform for collaboration and documentation.

**What I still need to learn:**

Although I have improved my skills, I still find it challenging to use some of the tools correctly and to write Python code independently. Developing our own tool in A4 was particularly challenging for me. I would therefore like to improve my programming skills and become more confident in working with IFC data and automated processes.

**How I might use OpenBIM in the future:**

I can imagine using OpenBIM for structural model checking, improving data quality and automating repetitive engineering tasks.

#### The process of developing the tutorial

- **Did the course help me define questions for my thesis?**

  My master's thesis will focus on fibre-reinforced concrete. Although my research topic is not directly related to our use case, the course has given me a better understanding of digital workflows and how engineering information can be managed and processed. This knowledge could potentially be useful when working with research data or integrating material information into digital models.

- **Would I have preferred less choice in the use cases?**

  I appreciated the freedom to choose our own use case. However, especially at the beginning of the course, I sometimes found it difficult to understand what was expected from us. Clearer assignment descriptions and practical examples would have helped me get started. On the other hand, I appreciated the opportunity to ask questions during and after the lectures, which helped clarify uncertainties.

- **Was the number of tools OK?**

  The number of tools was manageable, although learning several unfamiliar tools within a relatively short period was challenging. More time to practise with the individual tools would have helped me become more confident in using them independently.

#### My future with OpenBIM

- **In my thesis:**

  Since my master's thesis will focus on fibre-reinforced concrete, OpenBIM will probably not be its main focus. Nevertheless, there could be opportunities to apply some of the knowledge gained in this course, for example when managing material properties or working with digital structural models.

- **In my professional life (next 10 years):**

  I believe that OpenBIM and automated workflows will become increasingly important in the construction industry over the next ten years. As a future structural engineer, I expect to encounter these technologies in my professional life. They have the potential to improve collaboration between different disciplines, reduce manual work and support more efficient design and verification processes. Therefore, I consider the basic knowledge gained in this course valuable for my future career.

#### Wrap-up: My journey from A1 to A5

Looking back at the assignments, I can see a clear development in my understanding of OpenBIM. Our group shared the workload relatively evenly overall, although I contributed less to the first assignment and became more involved in the later assignments.

Developing our Column Support Check in A4 was one of the most challenging parts of the course, but it also helped me understand the potential and limitations of automated model checking. In particular, I learned that the reliability of automated checks strongly depends on the quality and classification of the information within the IFC model.

Although I still have a lot to learn, I now have a better understanding of how digital tools can support structural engineering and why engineering judgement remains important when interpreting automated results. Overall, the course has given me a useful foundation for further developing my digital skills.

---

### 2.2 Sara

#### My learning experience
**Where I started:** I had used BIM models in Revit before, but I had never looked inside an IFC file with Python, and I had never used GitHub. I rated my Python confidence as 2 out of 4, mostly because i know we could use AI.

**Where I ended:** I understand much better how an IFC model is built up, and what information a tool needs to check it. I can run our tool, read the results and judge whether they make sense, for example when we saw that 89 columns were flagged by mistake because the ground slab had the "wrong type". I can also use GitHub to organise our work. I still cannot write this kind of code on my own. In A4 we used an AI assistant to write the code and the IDS, and my role was to define the claim, run the tool and check the results.

**What I still need to learn:** Basic Python, so that I can read and change the code myself instead of relying on AI. I would also like to understand IfcOpenShell and IDS well enough to write a simple check on my own.

**How I might use OpenBIM in the future:** As a structural engineer I will probably not write tools myself, but I can be the one who knows what should be checked, uses the tools and judges the results. Working with AI showed me that this role, asking the right question and checking the answer, is still needed.

#### The process of developing the tutorial
- **Did the course help me define questions for my thesis?** Not directly. My thesis will probably focus on structural design rather than BIM, but the course showed me that the quality of the model is important if I use one in my thesis. 
- **Would I have preferred less choice in the use cases?** A mix would have been best: a few suggested use cases for groups that need a starting point, with the option to choose your own.
- **Was the number of tools OK?** Yes, the number of tools was fine. What I missed was more introduction to them. I understand that learning tools on our own is part of the course, but a short start-up guide to the different tools would have made it easier to get started without depending on AI.

#### My future with OpenBIM
- **In my thesis:** Not very likely. My thesis will probably focus on structural calculations, so I may not use OpenBIM tools directly, but I will look at IFC models more critically.
- **In my professional life (next 10 years):** Likely. More projects use IFC and openBIM requirements, and automatic model checks will probably become a normal part of structural design.

#### Wrap-up: my journey from A1 to A5

In A1 we found that the B308X model had only 2 IfcBeam elements, although the report describes a concrete beam–column structure. This showed me that a BIM model cannot be trusted without checking it. In A2 we turned a claim from the structural report into a use case and a BPMN process. In A3 we taught other students about GitHub. In A4 we built a tool that checks all 211 columns, and it flagged 50 for review. The main thing I learnt is that a tool is only as good as the model, which is why requirements like IDS matter.

---

### 2.3 [Selma]

#### My learning experience

**Where I started:**

Before this course, I had used BIM modelling tools such as Revit a lot and was very familiar with them. I also had some experience with Python, but my knowledge was quite basic. I had some experience with OpenBIM, IFC files and GitHub as well.

**Where I ended:**

During the course, I became more familiar with the tools I already knew a little. I learned how to extract information from IFC models and how to use it for different purposes, such as checking specific elements in a model. I also gained more experience with GitHub.

**What I still need to learn:**

I still find it challenging to code in Python and to understand what the different parts of the code do. Developing our tool in A4 was also challenging, as it was difficult at first to understand what we needed to do to make the tool work. I would like to develop my programming skills further and become better at extracting information from IFC files.

**How I might use OpenBIM in the future:**

I can imagine using OpenBIM to check specific components in BIM models, for example whether columns, beams and slabs have the right properties, dimensions and classifications before the model is used for structural design. In my summer job in structural engineering, I saw that structural engineers often work with models made by other disciplines, so being able to check them quickly and automatically would save time and reduce errors. I could also use OpenBIM to extract information from IFC models, such as quantities and material data, and use it in calculations or to compare design options.

#### The process of developing the tutorial

- **Did the course help me define questions for my thesis?**

  My master's thesis will be about the optimisation of data centre structures, and I believe the course can help me with it. Optimising a structure often means comparing several design options, for example different column grids, spans or slab thicknesses. With OpenBIM, information such as quantities, dimensions and materials can be extracted from IFC models and compared automatically, instead of reading each model by hand. The course also made me think about which questions a model can and cannot answer, for example whether the model contains the information I need and whether it is classified correctly. Data centres have heavy equipment loads, so checks similar to our Column Support Check, where loads must have a clear path down through the structure, could also be relevant.

- **Would I have preferred less choice in the use cases?**

  I liked that the use cases were very open and that we could decide what we wanted to do ourselves. I did sometimes find it challenging to understand what was expected of us. Examples would have helped me understand the tasks better.

- **Was the number of tools OK?**

  I think the number of tools was good. Even though figuring out the assignments was sometimes challenging, it was still manageable.

#### My future with OpenBIM

- **In my thesis:**

  There are definitely opportunities for me to use OpenBIM in my thesis. I have not yet decided exactly how I want to optimise the data centre structures, so OpenBIM could become part of the method, for example to extract quantities from IFC models and compare different design options.

- **In my professional life (next 10 years):**

  I believe OpenBIM could help me a lot at work. During my summer job as a consulting structural engineer, we received many IFC files from other engineering disciplines and architects. OpenBIM tools could make it easier to navigate these models, find the relevant components and check the information they contain.

#### Wrap-up: My journey from A1 to A5

Looking back from A1 to A5, I can see a clear development in my understanding of OpenBIM. I now understand the thought process behind a tool better: first defining a claim, then deciding what information the model needs, and finally checking the model automatically. The tasks in our group was also evenly distributed, making the workload manageable. 

---

## Use of AI

We used an AI assistant (Claude, by Anthropic) to help write the code, tests, IDS and README, to read the results, to set up GitHub, and to draft this A5 reflection. The group chose the claim, ran the tool on the model and checked the results.
