Science seems like an entirely rational process from the outside, but it is full of many decisions that seem to have no best answer in the moment. Questions like "what makes a good figure" or "when should I do X" are highly dependent on your project and your own scientific style. I've summarized my views on common questions like these here; you may disagree, but if nothing else, they may be useful as starting points!

# How should a project go, generally speaking?

By default, a nice model for empirical projects looks something like this:

1. Start with a hypothesis or interest in an area. Do a literature review on that topic
2. Propose a project that will advance our understanding of that topic, usually via providing supporting or contradictory evidence for some hypothesis
3. Devise some experiment, run the experiment, and present the results in meetings
4. Repeat (3) until you have enough evidence to write a paper
5. Write the manuscript and submit

I actually like to write the manuscript right after step (2). See "When should I start writing the paper?" below.

For (5), please, please do not leave this until the last minute! Writing well takes a lot of time. Ideally, you should give a complete rough draft containing all results and sections at least one week before a big deadline. Any later than this and it's hard to say whether there will be enough time to present ideas well or fill in any emergency gaps in the story/results.

# How do I design a good experiment? When should I run an experiment?

Michael C. Frank has a wonderful online book about this called [Experimentology](https://experimentology.io). It's very short and accessible, and I highly recommend reading the whole thing. It was written for psychologists, but the principles are general enough that they apply equally well to our lab.

I first recommend learning the bare minimum about causal inference, like what a causal graph is, what the nodes and connections between them mean, and counterfactuals. Even if your work is not explicitly causal, these concepts are very illuminating: they help us think about the purpose of an experiment, and can help clarify what conclusions an experiment can or cannot support. Then, read the chapters under Foundations, Planning, and Execution. (Frankly (no pun intended), every chapter is great; just read the whole thing!)

I tell students that if you're more than 70% sure something would lead to interesting results and it wouldn't take more than half an hour to set up the code, you should go ahead and run it. There really is no better way to learn than by doing. All of the abstract math and seemingly arbitrary design choices you see in papers will start to make a lot more sense as you write the ideas out in code.

# When should I start writing the paper?

You should start writing the paper even before you have run the first experiment. This may seem counterintuitive, but outlining your project ahead of time can be a very efficient use of your time and energy.
* Writing the motivation helps you figure out whether the project is worth doing in the first place.
* Writing an outline of all of the experiments and methods forces you to clarify your ideas to yourself. This can help you figure out whether your intuitions are solid or whether the idea was more of a nice dream that may not be operationalizable or tractable. It also helps you figure out whether your planned experiments convey the story you want to tell effectively, or whether there are gaps that need filling.
* Putting in idealized sketches of the results helps you figure out whether the kinds of measurements you hope to take will actually help make the point you're trying to make _before_ you spend the time setting up the analysis.

When outlining, I like to put fake idealized figures into a paper before any experiments have been run. This lets me know whether, even if I were to get the best possible results, I would actually be able to write a good paper on that topic.

# How do I come up with ideas?

This depends on what you're working on. After having gone through the full experiments/writing/submission/rebuttals/acceptance/revisions pipeline once, many students find that follow-up ideas are easy to come by. Others struggle with coming up with a well-scoped idea. This is totally fine and expected, especially in your first 3 or so years working in the lab.

The solution is mainly reading and experience. With enough exposure, you'll find that questions will naturally pop into your mind. Not all of these are worth the precious time and resources they would need to be tested, but some certainly are. Generally, try to optimize for three things: (i) _how interesting or impactful it will be to your community_, (ii) _how interesting it is to you_, and (iii) _how feasible and simple it is_, roughly in that order. (i) is important because you want to do good work. (ii) is important because research is difficult, uncertain, and often frustrating, and you will need the morale from your intrinsic interest in the topic to keep pushing when things remain tough for a long stretch.

I think (iii) is pretty straightforward, but you shouldn't worry too much about it: one of the greatest benefits of academia is our ability to pursue ambitious long-term projects, and we should take advantage of this to the greatest reasonable extent. Moreover, an idea that might seem infeasible or too complex at first can often be approached with surprisingly simple methods if one thinks carefully enough about how to frame it. (This is where mathematical maturity can be most useful.)

# What should I read?

Read deeply and broadly.

As for depth: Once you've found your niche, do your best to read influential papers related to your current project topic. (These will not always be the latest papers.) Even in the current fast-moving interpretability/NLP research landscape, there will not usually be a ton of these for your current project topic, but there will certainly be some that come out between when you start and when you end your project. Whether you should read a recent paper depends on how impactful it is likely to be and how strong its science is; these may be hard to assess when you're starting out, but you'll get better at telling the difference with experience.

As for breadth: do not restrict yourself to the latest work in your niche! Read broadly. Find an academic topic you love reading about just because it's interesting to you, even if it seems like it has nothing to do with your research at first. As you gain more experience, you will realize that even disparate ideas are often connectable in fascinating ways, especially when the ideas have shown some staying power. Seek out some classic papers from before the year 2020 (ideally from before 2000 if you can). Learn about the provenance of the problems you're working on and their current top solutions. Maybe also look into solutions that used to be popular, and why they've fallen out of favor.

# How much should I read?

I don't think there's any one answer. For a given project, you should at least be aware of how the state-of-the-art baseline works, a few studies that use similar methods and/or metrics and/or datasets as you, and a coarse-grained history of the task you're trying to solve. More interdisciplinary projects might also require some reading about how different fields have approached similar problems.

I do believe there is such a thing as reading too much, but it's hard to do. Symptoms of this include an inability to think outside of the boxes drawn by papers you've read, or using reading as procrastination on writing or experimentation.

# LLM Usage Recommendations

As of June 2026, LLM quality is changing rapidly. As such, their role in the scientific and writing pipelines is also likely to change not long after this is written. As of now, here are some opinions about the place of LLMs in our work.

You should use LLMs to help you understand the structure of a codebase, or for help in structuring your reading. It's been found that LLMs can actually improve efficiency when you use them to understand a problem or codebase before you start modifying things.

However, you should not blindly deploy LLMs to generate code or solutions to problems if you cannot verify the solutions. It's been found that using LLMs in this way can increase the overall amount of time it takes for users to accomplish a task. In my experience, this is because they generate extremely verbose solutions to simple problems, which makes it harder to make further changes later. This creates a cycle of LLM dependence that can be hard to break.

You *definitely should not* delegate most of your writing to LLMs. As of June 2026, it is still generally obvious when something was mostly or entirely LLM-written, and these outputs are not pleasant for humans to read; this will frustrate reviewers, me, and also future you. Some people like to use LLMs for stylistic touch-ups, but my experience is that they often significantly affect the meaning of a passage in ways that may be hard to detect at first. They also tend to negatively affect the clarity of the writing in favor of using stylistic templates that look nice, but don't convey much content. Also, they love to make up fake references, even when you give them a list of references they're allowed to use.