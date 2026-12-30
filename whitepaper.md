---
title: verkodo
subtitle: Truth code – mathematics and law written formally, checked by machine
version: 0.9
status: Draft
---

> [!NOTE]
> Written anew on 2026-12-30 after the whitepaper rule of falkoss/starterpack (docs/practices.md, "The whitepaper"): why
> and where to, not how far. The former version (0.7) is in this repository's history; how verkodo works, the comparison
> in detail and the plan are now in the main repository (`docs/design.md`, `docs/roadmap.md`). Notes like this one and the
> section "Open points" stay in the Markdown only – the PDF leaves them out. Statements that are not verified yet are
> marked **OPEN**.

*This paper says why verkodo exists and what it wants to become. What it can do today is in the
[main repository](https://github.com/verkodo/verkodo).*

## 1. The problem

There are sentences on which a great deal depends. "Whoever earns less than this amount pays no tax." "The benefit is granted
until the child turns eighteen." "A sequence that converges has exactly one limit." Such sentences are not opinions. They
are precise, or at least want to be: from certain conditions follows a certain result.

And yet we write them down the way we write a letter – in prose, for people who read attentively. That has two consequences,
one in law and one in mathematics.

**The law is written as text and run as a program that nobody can read.** Whether someone receives a family benefit,
and how much, is hardly ever worked out by a person any more. A program does it. Somebody once translated the statute
into that program. The translation is not part of the law, and those it concerns seldom get to see it. If it is wrong,
they learn of it in their letterbox. How easily such a mistake stays hidden, researchers saw with the French family
benefits. They wrote the rules down in a programming language made for law and compared the results with the state's
simulator: no difference. Only when they read the simulator's source code did they find that it overlooked a rule for
families with one child in the overseas territories. It has since been corrected. They could find it only because the
source code was open [1]. The same paper tells of the pay of the French military with its 174 different bonuses. Three
attempts to renew the system failed, and it had to be scrapped. Spouses of soldiers received a paycheck of three
cents, or learned years later that they owed the state enormous sums [1].

**Mathematics is written twice and checked once, if at all.** A textbook is read by many and checked by nobody but its
readers. A formal library is checked by a machine down to the last step and read by few. The two describe the same thing
and do not know of each other. Books add a difficulty of their own: they define the same term in different ways. Convergence
is explained with *ε* and *N* in the first semester, with neighbourhoods or filters later. That all of this means the same
is left to the reader to notice.

Behind both lies one gap. **The text that people read and the form that a machine can check are two separate things, and
between them stands only trust.** Whoever changes one has to remember the other. And whoever does not understand a word looks
it up somewhere else and hopes that the same thing is meant there.

## 2. How it came to this

The wish to close that gap is more than three hundred years old. Gottfried Wilhelm Leibniz, a lawyer by training and a
mathematician by passion, dreamed of a language in which every thought could be written so clearly that a dispute would be
settled like a sum: two philosophers would take up their pens and say to each other, *calculemus* – let us calculate [2].

It took until the computer for the dream to become work, and then it split in two.

**In mathematics** the Dutch mathematician Nicolaas de Bruijn began around 1967 with *Automath*, a language in which a computer
could check proofs. A whole textbook was translated into it, Landau's *Grundlagen der Analysis*, on machines that had
hardly any power to spare for it [3]. In 1994 the *QED manifesto* called for a common library of all important mathematical
knowledge, checked by machine and free for everyone. It named the obstacles, too, and thought the social ones harder than
the technical ones: such work earns little recognition [4]. For a long time that seemed to be the last word. Then came
Lean and its library Mathlib, on which hundreds of people work together. At the end of 2026 it holds more than 300,000
theorems and 147,000 definitions [5].

**In law** the idea is just as old. As early as 1956 it was proposed to use symbolic logic to clear statutes of ambiguity, and
in 1986 a group with Robert Kowalski wrote the British Nationality Act as a logic program [1]. In large organisations the
approach never took hold. Translating law is hard, and lawyers and programmers lived in two worlds [1].

**Why now?** Because three things have changed. There is enough formal mathematics to build on. Machines have begun to
write mathematics themselves. In November 2026 a proof of the Riemann hypothesis was published, open since 1859,
developed with an AI and written in Lean: some 17 million lines, without a full account in prose. The organisations
behind Lean and its library certified it a day later [6]. A complete written version followed within days. It runs to
about 700 pages and, in its author's words, stands "without reference to any part of the Lean formalization" [7]. The
proof that is checked and the text that people read: once more they are two separate things. When texts can be
produced without effort, it matters less who wrote a sentence and more whether it holds. And governments are asking
for rules that machines can read. The OECD describes *Rules as Code*, a version of rules for machines beside the text
for people [8]; in Germany a "Digitalcheck" asks of every federal regulation whether it can be carried out digitally
[9].

## 3. What there is today

**Lean and Mathlib** are the foundation without which this paper would not have been written. Lean checks every step of a
proof with a small core that one has to trust [10]. But it is a language for those who have learned it. A student in the first
semester who opens Mathlib finds convergence in its most general form. That is right for a library and hard on a beginner.

**Between text and proof** there are good bridges. *Lean Blueprint* sets the plan of a formalisation as an ordinary
mathematical text and shows for every theorem whether Lean has already checked it [11]. *Verso*, by the makers of Lean, sets
books and websites in which Lean code explains itself when the pointer rests on it [12]. In both, people write the prose
beside the formal code. If the two drift apart, it is again a person who has to notice.

***Mizar***, begun in Poland around 1973, came closest to the thought of this paper. The articles of its journal are
checked by machine and then translated automatically into English prose, each with a link to its formal source [13].
It shows that text can be made from proof. What it makes are papers for specialists, one after the other, not
explanations for somebody who does not know a word.

***MMT*** has shown how knowledge can be ordered without settling on one logic: as a net of small theories that can be translated
into one another, made for large collections [14]. verkodo owes it the thought that two definitions are not rivals but two places with
a road between them.

**In law,** *Catala* has come furthest in bringing the two worlds together. Lawyer and programmer sit over the same document,
the statute on one side and its code on the other, article by article; its core steps of translation are proved
correct [1, 15]. *OpenFisca* is used by administrations and parliaments to calculate taxes and benefits and to
see beforehand what a reform would do [16]. Both answer the question "what results from this rule?". Neither sets out to put the law
and the mathematics it calculates with into one body of knowledge, or to generate the explanation for the reader from
the rule itself.

**And most people simply ask a chatbot.** It starts from the reader like nothing before it: it explains every word,
patiently, at any hour. Only, nobody can tell from the answer whether it is right. It has what the projects above
lack, and lacks what they have.

Each of these has solved a piece. None that we know of does both: start from the reader, from someone who has a
sentence in front of them and wants to know what each word means, whether it holds, and what follows from it for them,
and answer with something that has been checked.

## 4. The idea

**Write it down once, so exactly that a machine can check it, and let everything else follow from that:** the text, the
lecture, the commentary, the calculation, the explanation of every single word.

It sounds like a loss, as if formulas were to take the place of language. The opposite is meant. Today one has to choose
between a text that is readable and one that can be checked. If the text is made from the checked form, the choice falls away.

Five thoughts carry it:

- **One term may have several definitions, with a bridge between them.** The bridge is a proof that both mean the same. Whoever
  learns with *ε* and *N* may use a theorem written for filters, because the machine carries it across the bridge. Nobody has to
  decide which definition is the right one.
- **A lecture is a path.** Knowledge itself has no order from front to back; learning does. A course, a guide or a commentary is
  a route through the same knowledge, and the machine sees to it that nothing is used before it has been explained.
- **Every word knows where it comes from.** If a text is made from the formal source, each term in it leads back to its definition.
  No editor sets the link, and none can go stale.
- **Law is not mathematics.** A rule of law has exceptions, a date from which it applies, and words that no machine can
  decide: "appropriate", "for good cause", "expected". Law therefore gets a language of its own, with rules and exceptions, and
  where a person has to judge, it says so openly instead of pretending to calculate.
- **What is open is said to be open.** A proof that is missing, a reading that is disputed, a source nobody has checked: it
  is marked, in the source and on every page made from it. A gap one can see is worth more than a certainty one has to believe.

Who is to write all this? For a long time that was the end of every such plan. It no longer has to be. A machine may
draft a proof or a rule, as long as another one checks it and a person judges whether it says what was meant. Where a
draft comes from does not matter then. What matters is that nobody has to take it on trust.

Two things grow from this, and they are kept apart. verkodo is the language and the tools that read, check and publish
it. What is written in it, the mathematics and the law themselves, is gathered in
[sciaro](https://github.com/verkodo/sciaro), Esperanto for a body of knowledge. Whoever knows a field can contribute
there without working on the program, and whoever wants to can build a collection of their own.

One thing the machine cannot do. It checks whether a proof is right and whether a rule has the properties somebody claims for it.
It does not check whether the rule was understood rightly in the first place. **Whether the formal version says what the
law says, only people can judge.** That is why each rule stands beside the sentence it comes from, so that they can.

## 5. The vision

A student does not understand the word *compact*. They rest a finger on it and see the definition, in it the word
*cover*, under that again its definition, down to the ground. They change to another definition and see the proof that
it says the same. The book is the one their lecturer put together, a path of forty steps through a body of knowledge
on which thousands are at work.

A lecturer changes a definition in the second week. Within a minute they know which of the later proofs no longer hold.

A machine finds a proof too long for anyone to read. It does not end up as a certificate and a riddle. It opens like a
map: the few great steps first, and under each of them the smaller ones, as deep as somebody wants to go. Whoever
doubts one step can follow just that one, down to the ground.

A woman opens a small business and wants to know whether she has to charge VAT. She does not get a sum out of a black box. She gets an answer with
its reason: this limit, from this sentence of the law, in the version that applies since this day. And she sees the one
point that she has to assess herself.

A tax office, a tax adviser and a court look at the same rule. When they disagree, they disagree about the law and not about
which program calculates correctly.

A ministry drafts a reform. Before anybody votes on it, it is clear which cases change, whether somebody falls into a gap between two
paragraphs, and whether the exemption that was promised to all really reaches all. Parliament passes a text, and beside it
the form in which it is carried out, public like the law itself.

And a machine that writes texts, as so many do by now, no longer only sounds convincing. It can be held to what has been checked.

At the end stands a body of knowledge that belongs to nobody and that anyone may extend: first the beginnings of mathematics and a
piece of German law, later more fields, European law and other countries, in every language that someone lends it. An encyclopaedia,
one might say, but one in which it can be **checked** what is right, instead of only being looked up who said it.

That is a long way, and it will never be finished. It need not be. Every proven theorem and every statute written down
exactly is of use on its own.

## 6. Why free and open

A law has to be public; otherwise it binds nobody. That has long been undisputed for its text. For the program that carries it
out, and by now decides just as much, it ought to hold no less. The error in the French benefits could be found because the code lay
open.

For mathematics it is no different. A proof that nobody may look at is none. This holds for the proof as well as for the tool
that says it is correct.

It matters all the more now that machines write proofs. The strongest of them belong to a few companies. What they
find can still belong to everyone, if it is written down in a form that anyone can check with free tools, and kept in
a place that no single company owns.

verkodo is therefore free software. It is published by [falkOSS](https://falkoss.org), which is being founded to work
for the common good and measures itself against its [manifesto](https://github.com/falkoss/manifesto). It is under
AGPL-3.0-or-later, so that improvements stay free even when someone offers it as a service. One edition, everything
included, no telemetry: what somebody is reading up on, a disease, a divorce, a debt, is nobody else's concern. The
knowledge written in it is to be free as well, under CC BY 4.0, so that textbooks, authorities and other programs can
use it.

## 7. The name

```
vero   truth
kodo   code
       → verkodo
```

*verkodo* joins two Esperanto words: *vero*, truth, and *kodo*, code – a system of signs, and the text of a program.
Put together they make a truth code: knowledge written down so that a machine can check that it holds. The name does
not promise that the machine knows the truth. It promises that anyone can see what a statement rests on. Both words
are in the Reta Vortaro, one of the standard dictionaries [17]; the compound is new. Said ver-KO-do, stressed on the
second-to-last syllable like every Esperanto word.

The mark is made of two signs, ⊨ and ∎. The first is the double turnstile of logic and says: is true. That is the
*vero*. The second is the tombstone that stands at the end of a proof. The two bars of the first cut into the second
as notches: the truth is carried into the proof.

## Sources

Web pages retrieved on 2026-12-30 unless noted otherwise.

[1] D. Merigoux, N. Chataing, J. Protzenko, *Catala: A Programming Language for the Law*, 2021; introduction, the section on the French
family benefits, and related work (on Allen 1956 and Sergot et al. 1986). <https://arxiv.org/abs/2103.03198>

[2] Leibniz, quoted with the original and its places in C. Benzmüller, *Universal Reasoning, Rational Argumentation and
Human-Machine Interaction*, 2017. <https://arxiv.org/abs/1703.09620>. On his doctorate in law: Stanford Encyclopedia of
Philosophy, *Gottfried Wilhelm Leibniz*. <https://plato.stanford.edu/entries/leibniz/>

[3] Automath Archive, *About Automath*. <https://automath.win.tue.nl/aboutautomath.htm>

[4] *The QED Manifesto*, 1994. <https://www.cs.ru.nl/~freek/qed/qed.html>

[5] Mathlib, statistics (301,936 theorems, 147,274 definitions, 772 contributors). <https://mathlib.org/mathlib_stats.html>

[6] C. Moskowitz, *The AI Riemann hypothesis proof is true, independent mathematicians confirm*, Scientific American,
November 2026; with the joint statement of the Lean FRO and the Mathlib Initiative of 21 November.
<https://www.scientificamerican.com/article/the-ai-riemann-hypothesis-proof-is-almost-certainly-true-independent-mathematicians-attest/>

[7] B. Liu, *On a complete written proof of the Generalized Riemann Hypothesis for Dirichlet L-Functions*, 2026.
<https://arxiv.org/abs/2611.38136>

[8] OECD Observatory of Public Sector Innovation, *Cracking the Code: Rulemaking for humans and machines*, 2020.
<https://oecd-opsi.org/publications/cracking-the-code/>

[9] Digitalcheck of the German federal government. <https://digitalcheck.gov.de/>

[10] Lean, *About*. <https://lean-lang.org/about/>

[11] P. Massot, *leanblueprint*. <https://github.com/PatrickMassot/leanblueprint>

[12] *Verso*, Lean's authoring tool. <https://github.com/leanprover/verso>

[13] *Formalized Mathematics*, the journal of the Mizar project, on its way of publishing.
<https://sciendo.com/journal/FORMA>. On its beginnings: *Mizar Project*. <https://mizar.uwb.edu.pl/project/>

[14] F. Rabe, M. Kohlhase, *A Scalable Module System*, 2011. <https://arxiv.org/abs/1105.0548>

[15] *Catala*, README. <https://github.com/CatalaLang/catala>

[16] *OpenFisca*. <https://openfisca.org/en/>

[17] Reta Vortaro, articles *ver/o* and *kod/o*. <https://www.reta-vortaro.de/revo/art/ver.html>,
<https://www.reta-vortaro.de/revo/art/kod.html>

---

## Open points

- OPEN: the compound *verkodo* confirmed by the PIV or an Esperanto speaker (section 7).
- OPEN: governance – how decisions are made and who maintains verkodo; after the decision of falkOSS's shareholders.
- OPEN: "none that we know of does both" (section 3) rests on the projects named here, not on a complete search.
- OPEN: AMBOSS and nLab, compared in version 0.7, are left out: their pages could not be read on 2026-12-30. The older
  comparison is in the main repository (`docs/design.md`).
- OPEN: the Act of 1986 and Allen's article of 1956 are cited after [1], not from the originals.
- OPEN: the proof of the Riemann hypothesis (section 2) is recent and not yet published in a journal; read the sources
  again before every new version. That Mizar's articles are for specialists is our own judgement.
- OPEN: that the strongest machines for writing proofs belong to a few companies (section 6) has no source yet.
