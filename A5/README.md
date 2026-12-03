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

<!-- TODO: replace with what your peer reviewers actually wrote. Keep only points that were really said. -->

**What reviewers liked**
- <!-- e.g. "The video was short and easy to follow, and the timestamps made it easy to jump to a topic." -->
- <!-- e.g. "The written documentation went deeper than the video and could be used as a reference." -->

**What reviewers suggested**
- <!-- e.g. "Show a live demo of a commit or pull request, not only explain it." -->
- <!-- e.g. "Use one of our own OpenBIM scripts as the example." -->

**What we changed or would change**
- <!-- e.g. "We would add a short screen recording of the full workflow: upload, commit, issue, pull request." -->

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
- **Late in Stage B**, as a quick check when the first structural grid is placed on top of the
