---
layout: post
title: On bad workmanship and faulty material
description: In which I think lesser of software engineers who use generative AI.
date: 2026-12-31 14:50:00 -0700
last_modified_at: 2026-12-31 14:50:00 -0700
category: Software Engineering
tags:
  - artificial intelligence
  - engineering ethics
---

One hundred and nineteen years ago, a bridge collapsed.

The [Quebec Bridge][1], spanning the St. Lawrence River between Lévis and Quebec City, collapsed
under its own weight on 29 August 1907 after four years of construction, killing 75 bridge workers
and injuring 11 more. The ensuing Royal Commission concluded that the fault laid with the designing
and approving engineers for having not properly checked the calculations when the design was
completed.

After the Royal Commission wrapped up, construction on the bridge started again, this time with a
stronger design. And nine years later, the bridge collapsed again.

On 11 September 1916, as the central span was being lifted into place, a steel bearing casting in
the erection equipment failed, and the span returned to the St. Lawrence below, killing another 13
bridge workers in its wake.

The Quebec Bridge was eventually completed a year later, and to this day remains the longest
cantilevered bridge span in the world at 549 metres. But in the aftermath of two bridge collapses
and 88 lives lost, engineer H. E. T. Haultain of the University of Toronto came to believe that a
standard of engineering ethics needed to be developed.

Convincing other members of the Engineering Institute of Canada of this, Haultain enlisted novelist
and poet Rudyard Kipling to create a ceremony for graduating engineering students, with the aim of
"directing the young engineer towards a consciousness of his profession and its significance," and
in 1922, the _[Ritual of the Calling of an Engineer][2]_ was born.

Every year since 1925, graduating engineering students undergo the Calling. In this ceremony, before
receiving the fabled [Iron Ring][3], participants recite the _Obligation of an Engineer_, which
begins with (emphasis added):

> I, [name], in the presence of these my betters and equals in my Calling, bind myself upon my
> Honour and Cold Iron that, to the best of my knowledge and power, _I will not henceforward suffer
> or pass, or be privy to the passing of, Bad Workmanship or Faulty Material in aught that concerns
> my works before mankind as an Engineer,_ or in my dealings with my own Soul before my Maker.

The Iron Ring itself is designed to be a constant reminder of the engineer's Obligation, worn on the
little finger of the engineer's dominant hand, where it rubs against the papers and blueprints as
they work. And while the Obligation's language is a bit poetic, the principle of not tolerating
substandard effort or inadequate materials in one's work is solid.

After all, the Quebec Bridge ultimately collapsed the first time because of _bad workmanship_ (by
the engineers not properly reviewing the designs before construction), and the second time because
of _faulty material_ (the failed casting in the erection equipment).

And yet, so-called software engineers are violating this principle every day by using generative
artificial intelligence in their work.

Software engineers are increasingly relying on large language models like Claude to generate larger
and larger portions of their code, whether by their own free choice or because of pressure (read:
threats) by their employers to cede control over writing code to the chatbots. Many of these
engineers, and particularly their employers, see LLMs as a [magic][4] black box that can produce
vast sums of code in a fraction of the time, increasing their productivity (or for employers,
reducing their labour costs).

But LLMs are not magic black boxes; they are bundles of code, just like anything else that runs on a
computer. At their core, they are effectively giant lookup tables: given a string of words as input,
_what is the most likely word to come after that?_ And then what’s most likely to come after _that_
word? This is repeated over and over again, until the LLM calculates that the most likely next word
is no word at all and stops. If you’ve ever played the social media game on your phone where you
type in a prompt and then repeatedly select the middle predicted word, then you have experienced
exactly what LLMs are doing; they just do it at much greater speed.

If you’ve ever played that game, however, you also know just how quickly that output devolves into
complete nonsense. This is because LLMs don't know the meaning of words or have any conceptual
understanding of how the world is structured; all they have is a set of statistical probabilities
connecting strings of text. Prompt a chatbot with “what colour is the sky,” and it will _probably_
output “the sky is blue.” But it won’t output this because it understands what the _sky_ is, or what
_blue_ is, or even what a _colour_ is. It will output “the sky is blue” because that's the phrase
that appeared most frequently after “what colour is the sky” in the training data used to build the
LLM.

The same goes for code. If you prompt Claude to generate a method to reverse a string in your
favourite (popular) programming language of choice, it will produce an output that is likely to be
correct. Not because it _understands_ what a string is, or what reversing it means, or even how a
method is structured, but because the models were trained on vast quantities of publicly available
data where the most likely thing to come after the words “method to reverse a string in Java” is a
sequence of characters corresponding to a Java method that reverses a string.

However, most new features are built because they _don’t_ already exist in publicly available code.
No engineer needs to write a method to reverse a string in Java because there already exist a dozen
or more different implementations of string-reversing methods that have been thoroughly tested and
can be invoked directly, without having to implement a new, potentially faulty version. Because of
this, when prompted to create a new feature, an LLM is highly unlikely to find that feature in its
training data, and will instead generate something that looks like _a_ feature, pressing the middle
word in the predictive text bar until it calculates that it has produced enough output.

If you're lucky, this output will be exactly what you need. If you're unlucky, this output will be
obviously not what you need. But if you're _very_ unlucky, this output will look very similar to
what you need, without actually being what you need. This is inherently _faulty material._

What LLMs are very good at, however, is producing this faulty material _at scale._ Claude can
generate code at a speed far faster than any human, even ones with fast typing speeds, can ever
possibly hope to achieve. This code then needs to be passed over to a human to review, but anyone
who has reviewed large pull requests with complex code changes knows that it can be mentally taxing.

[Reviewing code is harder than writing it][5], particularly if you're reviewing code in a part of
your codebase you haven't worked on recently, since you have to reconstruct the mental model of the
engineer who wrote the code. And if the author of that code instead handed off the code generation
to an LLM, you have to create the mental model from scratch (since LLMs do not create mental
models), and hope that it matches what the author intended.

Combine all this with the pressure to deliver, and it can be tempting to just accept what the LLM
has generated. After all, thinking is _hard,_ and the code changes are already there in the pull
request, so why not just defer to the LLM and accept the changes?

But [thinking is supposed to be hard.][6] _Thinking_ is how we learn new skills. It’s how we build
the mental models of the code that we’re creating and pushing into production. Without that critical
process, we are unable to know _when_ the LLM has produced code that superficially looks correct but
contains critical flaws, because we no longer understand the systems we’re building. We render
ourselves incapable of reviewing the calculations in the design, dooming ourselves to _bad
workmanship._

And all of that is _before_ we consider the myriad environmental, legal, and societal problems being
caused by generative AI chatbots and the tech company oligarchs that control them.

In short, the statistically probable code extruded from large language models is faulty material.
Relying on that code in any way without properly understanding or reviewing it is bad workmanship.

Do not suffer or pass generative AI outputs in aught that concerns your works as an engineer.

Upon honour and Cold Iron.

[![This post was written by a human, not by AI.](/assets/img/not-by-ai.svg)](https://notbyai.fyi)

[1]: https://en.wikipedia.org/wiki/Quebec_Bridge
[2]: https://en.wikipedia.org/wiki/Calling_of_an_Engineer
[3]: https://en.wikipedia.org/wiki/Iron_Ring
[4]: https://en.wikipedia.org/wiki/Clarke's_three_laws
[5]: https://www.jakeworth.com/posts/its-harder-to-read-code-than-write-it/
[6]: https://www.theguardian.com/commentisfree/2026/may/24/ai-tools-thinking-human-hard-coding-writing-technology
