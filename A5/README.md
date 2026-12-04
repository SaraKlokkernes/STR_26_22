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

### 2.1 <!-- Name 1 -->

#### My learning experience

**Where I started:** <!-- e.g. "I had used Revit and opened IFC files, but I had never used GitHub or looked inside an IFC file with Python." -->

**Where I ended:** <!-- e.g. "I can now use GitHub for group work, read an IFC model with IfcOpenShell, write an IDS and build a small checking tool." -->

**What I still need to learn:** <!-- e.g. "Branches and pull requests in practice, working with geometry more robustly, and BCF for sending issues back to the modeller." -->

**How I might use OpenBIM in the future:** <!-- e.g. "To check structural models automatically before design reviews, and to share scripts with colleagues on GitHub." -->

#### The process of developing the tutorial

<!-- About making the A3 GitHub tutorial: how you split the work, what was hard (e.g. keeping the video to about 3 minutes), what you learnt from teaching it. -->

- **Did the course help me define questions for my thesis?** <!-- Yes/no and why. -->
- **Would I have preferred less choice in the use cases?** <!-- e.g. "No. Choosing our own claim made it more relevant, but it took time to get started." -->
- **Was the number of tools OK?** <!-- More/less? Which would you leave out? -->

#### My future with OpenBIM

- **In my thesis:** <!-- likely / not likely, and why -->
- **In my professional life (next 10 years):** <!-- likely / not likely, and why -->

---

### 2.2 <!-- Sara -->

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

### 2.3 <!-- Name 3 -->

#### My learning experience
**Where I started:**
**Where I ended:**
**What I still need to learn:**
**How I might use OpenBIM in the future:**

#### The process of developing the tutorial
- **Did the course help me define questions for my thesis?**
- **Would I have preferred less choice in the use cases?**
- **Was the number of tools OK?**

#### My future with OpenBIM
- **In my thesis:**
- **In my professional life (next 10 years):**

---

## Use of AI

We used an AI assistant (Claude, by Anthropic) to help write the code, tests, IDS and README, to read the results, to set up GitHub, and to draft this A5 reflection. The group chose the claim, ran the tool on the model and checked the results.
