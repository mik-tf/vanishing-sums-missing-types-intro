---
title: 'Which ways of adding up to zero did a list miss? `\\[1.2ex]\large\itshape`{=latex} Introductory text to Missing types in the conjectural classification of minimal vanishing sums of roots of unity of weights 17 to 21'
description: "An introduction, without needing equations, to arrows on a clock face that add up to zero: the reader will understand what a minimal vanishing sum is, why a published list of them for weights 17 to 21 was missing some, and what an exact search found. Version 1.0.4 corrects two statements of version 1.0.3 and adds a credit."
author: "Michaël Perreault"
date: "2026-12-08"
format: "article"
toc: false
header_footer_policy: "all"
footer: "© 2026 Michaël Perreault · CC BY 4.0"
pageof: true
date_footer: "YYYY-MM-DD"
header_title: "Which ways of adding up to zero did a list miss?"
---

DOI of this text: [doi:10.5281/zenodo.24576582](https://doi.org/10.5281/zenodo.24576582)

This is an introductory text to the research paper *Missing types in the conjectural classification of minimal vanishing sums of roots of unity of weights 17 to 21* [Per26], by the same author. The paper has the proofs and the full computations. This note has the idea. No equations are needed to follow it. It makes no claim the paper does not make, and it says which claims are proved and which are only computed.

# Arrows that cancel

Draw a circle and mark on it points that are spaced evenly, like the hours on a clock face. Each point is a **root of unity**. Now draw an arrow of length one from the centre to a point. A set of such arrows pushes in several directions at once, and we can ask where the pushes add up. Put the arrows head to tail, one after the other. If the chain ends exactly where it began, the pushes have cancelled. We say the arrows form a **vanishing sum**.

Small examples are easy. Two arrows pointing in opposite directions cancel. Three arrows spaced a third of a turn apart close up into a triangle. Five arrows spaced a fifth of a turn apart close up into a pentagon.

![Three ways to cancel. Two opposite arrows, three arrows that make a triangle, five arrows that make a pentagon. The green dot is where each chain starts and ends.](figures/intro_fig1_small.png){width=95%}

Some cancellations are only two smaller ones glued together. Add an opposite pair to a triangle and the five arrows still cancel, but you could have stopped after the pair. We call a vanishing sum **minimal** when it has no such shortcut: no smaller group of its arrows already cancels by itself. The number of arrows is its **weight**. The pair, the triangle and the pentagon are minimal, of weights 2, 3 and 5.

The question is simple to ask. **What are all the minimal ways to cancel, for each weight?** Minimal vanishing sums arise in the study of cyclotomic fields, in combinatorics and in geometry, so a complete list is useful.

# A list, part proved and part guessed

Mathematicians have worked on this list for sixty years, weight after weight. Christie, Dykema and Klep [CDK] classified every minimal vanishing sum up to weight 16, by hand. Their proof does not use a computer. To keep the list short they describe a sum by its **type**, a recipe for building it. A recipe says, for example: take seven small groups of arrows, turn them by seven evenly spaced turns, and choose the groups so that all seven have the same total. Then the seven turned totals cancel, because seven evenly spaced arrows cancel. In the example of this note, six of the seven groups are pairs of arrows and the seventh group has five arrows, chosen to have the same total as a pair. That makes 17 arrows in all, six pairs and five more.

Beyond weight 16 the authors used a computer program to produce a table of types for weights 17 to 21. They say clearly that this table is **conjectural**. Their program was written by hand, it was not formally verified, and it tests whether a sum vanishes with approximate computer arithmetic (floating point), which can round. Their table has 51 types at weight 17.

The table is nevertheless used. Later papers cite the classification up to weight 20 or 21. We do not claim that anything in those papers is wrong. We say only that results which rest on the table for weights 17 to 21 may need rechecking, and that is why a precise check is worth doing.

# Two sums that are not on the list

Our paper does three things. The first is the most concrete. We found two minimal vanishing sums of weight 17 that are **not on the list**. Each is built from the 210th roots of unity, that is, a circle cut into 210 equal steps, and each uses 17 different arrows. Here is one of them.

![One of the two missing sums. Left: its 17 arrows from the centre of the circle. Right: the same arrows placed end to end. The chain closes up, so the sum is zero. Drawn from the exponent list of the paper.](figures/intro_fig2_sumA.png){width=95%}

That it cancels is not a numerical impression. The paper **proves by hand** that both sums vanish and are minimal, using one general fact from the Christie, Dykema and Klep paper and the classification of sums of weight at most 7. The same two facts have also been **checked by computer in Lean**, a program that verifies a proof line by line, over all 131 070 smaller groups of arrows. So these two sums exist, and the table has no type for them.

# Why the list must have a gap

The second result is a short argument, and it is also **proved**. It does not use the computer search at all, only the two sums above.

There is a hidden symmetry. Take any vanishing sum and multiply the angle of every arrow by the same whole number, one that shares no factor with 210 (the number of steps on the circle). The arrows move, but they still cancel, they still have no shortcut, and there are still as many of them. Mathematicians call this the Galois action. It follows that a complete list must come in families: if one sum is on it, so is every sum obtained this way.

The table fails this test. Its types that have the shape of the sums above can be grouped into four families. Three families are complete on the list. The fourth family has four members, and the table has only two of them. Each of the two missing sums belongs to a family of which the table does contain a member, so the table cannot be complete.

![The types of this shape, in their four families. Each circle is one type, and the numbers are only labels. Blue: the nine types the table holds. Red rings: the two types the table lacks, which are the types of the two sums found in this paper.](figures/intro_fig3_families.png){width=70%}

This is a good habit in general. If a list is claimed to be complete, check it against its own symmetries. It is cheap, and here it proves, without any search, that the list at weight 17 is incomplete.

# Where the gaps come from

The third result is a computation, and it is labelled **computed**. We wrote a new search from scratch. It uses only two known facts, works in exact whole-number arithmetic, imports none of the authors' code, and checks every sum it finds with a separate verifier. Run on weights 2 to 16, it reproduces the proved classification exactly. That is our test that the search is sound.

At weights 17 to 21 it finds every sum of a listed type (the recipes also give some sums that are not minimal, and the authors' own program removes them), plus extra ones. The table lists 51 types at weight 17 and gives no count of sums; expanding those 51 types into sums, a computation done in the paper, gives 8258 rotation classes, where two sums that differ only by a turn of the whole circle count as one. Our search finds 8260. Ward, Daugherty and Ryan [WDR], in an earlier record on Zenodo, had already reported 8260, and the four other totals up to weight 21, as provisional totals, by a partly different method; their record lists no types at these weights and does not compare the totals with the table. They also reported 336 minimal sums of weight 21, on the circle of 210 steps, in which one arrow is used twice, as verified examples without a proof that there are no others. Our search finds 336 sums of weight 21 with an arrow used twice; the number agrees with theirs, and we have not compared the two sets. The paper gives the same comparison with the table up to weight 21, with a count of the extra sums in each row.

![The extra sums found by our search, in numbers (on the bars) and as a share of the sums obtained by expanding the table's types, for weights 17 to 21. Values from the paper's comparison table.](figures/intro_fig4_counts.png){width=70%}

Then we read the released program to see why it loses them. In the computed result there are three causes, and one case where two of them act together.

- **One version kept, two exist.** A building block of weight 7 comes in two genuinely different versions, neither a turn nor a mirror image of the other. The program stores only one. This is the cause of the two sums above, and of 32 new types in all.
- **One way to place the pieces.** Some groups are built from two smaller cancelling pieces, and those pieces can be placed on the circle in several ways. In one example of the paper, 4 of 12 placements work. The program tries one fixed placement, which is one of those that do not work, and drops the type. This is the cause of 42 new types.
- **Half a circle only.** For groups of three arrows, the program looks only at those lying in half a circle. That loses 18 types, first seen at weight 21.
- **Both of the first two together.** Four more types at weight 21 need both fixes at once.

In total, **96 new types and 14 732 extra sums at weights 17 to 21**. The symmetry check of the previous section would find many of these, but not all: 35 of the 96 types, with 9016 of the sums, have no listed relative at all, so a symmetry check on the table would pass them. Only an exhaustive search finds them. The paper explains what a corrected program must do: never rely on a single stored version, try every placement, and look at the whole circle.

# What this note claims, and what it does not

**Proved, by hand:** the two weight 17 sums vanish and are minimal, and the table is not complete at weight 17. **Checked by computer in Lean:** the two sums vanish and are minimal. **Computed:** the counts at weights 17 to 21, the 96 new types and the three causes. The search is exact, but its completeness depends on our code being correct. We have not formally verified that code, and a second independent version would strengthen the result. So the counts are lower bounds, not a final classification.

We do not claim that the 8260 sums are all the minimal vanishing sums of weight 17. The table is proved incomplete at weight 17 only. At weights 18 to 21 a computation gives sums that are not among those of the listed types, each one checked exactly; that is computed, not proved. We do not claim that the classification up to weight 16 is wrong, since that part is proved by hand. A search on 2 December 2026 of the arXiv listing and search pages, the papers citing [CDK] on Semantic Scholar and the Zenodo record [WDR] found no note of the omission, and the paper lists the sources it could not read. If a reader shows it is already known, the paper will be corrected and credit given.

# Why it matters

A classification is a tool: others build on it. A table that is called conjectural, and used all the same, can quietly carry a gap. Here the gap is small at weight 17 and grows with weight, to about one extra sum for every thirty that the table's types give at weight 21. The result also shows a method that costs little: check a list against its own symmetries, then confirm with a search that does not share the list's code. It also shows how a program can lose answers without any error message, by keeping one version of something that has two.

# Where to go next

- The paper itself [Per26], with the proofs, the tables and the commands to rerun every computation.
- The classification we checked [CDK].
- The earlier record of Ward, Daugherty and Ryan, with the provisional totals [WDR].

# Use of AI {-}

Claude (Anthropic) was used in November and December 2026, under the author's direction, for drafting, figures and checks.

# Read the research paper {-}

```{=latex}
\raggedright
```

The full paper, with the proofs, is *Missing types in the conjectural classification of minimal vanishing sums of roots of unity of weights 17 to 21*, by Michaël Perreault.

DOI: [doi:10.5281/zenodo.24562183](https://doi.org/10.5281/zenodo.24562183)

```{=latex}
\par\ifdim\dimexpr\pagegoal-\pagetotal\relax<15\baselineskip\ifdim\pagetotal>0pt\newpage\fi\fi
```

# References {-}

[CDK] L. Christie, K. J. Dykema, I. Klep, *Classifying minimal vanishing sums of roots of unity*, arXiv:2008.11268 (v2, December 2025), [doi:10.48550/arXiv.2008.11268](https://doi.org/10.48550/arXiv.2008.11268).

[Per26] M. Perreault, *Missing types in the conjectural classification of minimal vanishing sums of roots of unity of weights 17 to 21*, 2026, Zenodo. [doi:10.5281/zenodo.24562183](https://doi.org/10.5281/zenodo.24562183).

[WDR] G. J. Ward, B. W. Daugherty, S. M. Ryan, *Minimal vanishing sums of roots of unity: counts to weight 16, restricted conductor-210 enumerations to weight 27, rational dimension up to seventeen, and bonds of $K_{p,q}$ for the minimal sums of 2pq-th roots*, Zenodo, versions 1.0 (2026-10-19) to 1.5 (2026-10-26), [doi:10.5281/zenodo.23483793](https://doi.org/10.5281/zenodo.23483793). The title of versions 1.0 to 1.2 reads "counts to weight 16, provisional counts to weight 21, and repeated-root witnesses at conductor 210". Informal record; the totals at weights 17 to 21 are stated there to be provisional.

# Correction (v1.0.4) {#correction}

This version corrects two statements of version 1.0.3 and adds a credit.

First, versions 1.0 to 1.0.3 of this text said "We do not claim the table is wrong outside weight 17". That was not correct: the same text reports sums at weights 18 to 21 that the table's types do not give. The paper's version 1.0.5 withdrew that sentence, and this text now says what is proved at weight 17 and what is computed, not proved, at weights 18 to 21.

Second, those versions said "The table's list of sums at weight 17 has 8258 rotation classes". That was not correct: Christie, Dykema and Klep [CDK] list 51 types at weight 17 and give no count of sums. The number 8258 comes from the paper [Per26]: it is the number of rotation classes obtained by expanding those 51 types into sums. The statement was made in four places: the sentence quoted here, the caption and the axis label of the last figure, and the words "every thirty listed" in the section "Why it matters". All four now say that the count comes from the table's types.

This version also adds the credit to Ward, Daugherty and Ryan [WDR] for 336 minimal sums of weight 21 in which one arrow is used twice, which they reported before us; versions 1.0.2 and 1.0.3 cited their record for the total 8260 at weight 17 only, and the paper credits them for the 336 sums from its version 1.0.5. Other changes, none of them a correction: the text now says that [WDR] also reported the four other totals up to weight 21; the sentence on earlier work names what was searched and when; the reference [WDR] gives the earlier title of the record and says that it is informal; the caption of the second figure no longer mentions a script; the Use of AI line names December; and a few phrases are made more exact or plainer. No result changes. The terms used here are explained in the sections below.

Version 1.0.3 made two wording fixes: the authors' program tests with floating point arithmetic, not decimal arithmetic, and the symmetry check proves that the weight 17 list is incomplete but does not settle the weight 17 count. No result changed.
