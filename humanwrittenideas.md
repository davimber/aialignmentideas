### Text Based Rewards (maybe even replace RL)
The thought here stems from a simple observation: current rewards during RL are very crude.
Generally, the basic setup is "do more of this, and less of that" sometimes "by this degree, relative to other examples".
Humans, however, often learn best with dense, written or spoken feedback.
The information bandwidth is so much higher.
The challenge is, how do you actually operationalize text based rewards?
One simple approach could be to prepend rewards to a trajectory (maybe add a description of the received rewards to the prompt).
Then update on this prompt + description of feedback received + actual trajectory combo.
The update could be SFT.
Traditionally, RL shines after SFT since it teaches the model what not to do, not just what to do.
In this case however, we are doing SFT on all grading outcomes.
However, since the grade is prepended, the model can learn to reason why the grade was the way it was.
The nice part is, we can also include in the grade descriptions of possible reward hacks.
Then at runtime, construct prompts or prepended "grades" to describe no hacking and successful rewards.
So, the system can: get descriptive feedback, learn from both postive and negative reward cases, learn from hacked and unhacked cases, yet not be directly optimized to subvert hacking monitors.

### Find Updates for Network Parameters through Search rather than Training Tokens
The idea here is that bad behavior can be found through search rather than evals or training documents.
Search has some nice properties.
First, it scales with compute.
Second, it can be unsupervised in some situations, or need less of an expensive supervision signal.
Third, it might be able to better find or elicit edge case behaviors.
So, how do we actually do it?
I think it comes down to two approaches.
First, find good behaviors and attempt to reinforce them.
Or second, find bad behaviors and make updates to change them.
Let's focus on the second method for a bit.
How to we judge/catch bad behaviors?
The knee jerk reaction is to reach for some of the tools we already have.
Not are perfect, but we could rank cases using judges on outputs, NLA's, JSpace, Probes, COT, RLVH...
The risk, though, is we train away future monitorability if we do heavy search and many updates on these detection mechanisms.
So, instead, maybe we work from the other direction.
Start with known or suspected bad outputs, and search for conditions that make them happen.
This could be search over input tokens, or search over the latent space.


### Train Powerful Judges by Ablating Prompts and Trajectories
It feels like there are verifiable rewards we can use to train LLM judges.
Specifically, we have the power to add or remove sentences from a prompt.
And then use this knowledge to develop examples to train judges against.
An example comes from Adversarially Trained LLM Judges.
You can randomly select a side task and randomly include it or not.
Then give an implementer adversary the task of implementing it undetected.
And then give a judge the task of determining if a side task was attempted, what it was, and was it successful.
(Without giving the judge access to the full prompt).
Or, we could train judges to work backwards.
Given a trajectory, have it recreate all or parts of the prompt.
If this could be done with semi-trusted trajectories, then the model could be applied to untrusted trajectories.
Hopefully, then the guessed prompt would include callouts to allow cheating during a hacked trajectory.
Basically, the model sees actions in the trajectory, and then writes a prompt to allow those actions.
Later, a rubric or another pass with a judge could be used to determine if the actions specified are acceptable.
I suspect it would be helpful to Strip Comments and Commentary before Sending Trajectories to LLM Judges.
We don't want the prompt to leak into visible trajectory comments when recreating a prompt from a trajectory.
Another approach is sending pairs of prompts and use the diff in their trajectories as a training signal.
For example, add or remove a specific sentence.
Or change a yes/no.
Finally, the trajectories can also be ablated.
This is a little trickier since completely cutting certain things out and keeping others in isn't always easy to do deterministically.
But, I think we can still extract signal if we get creative.



### Massive Synthetic Elicitation and then Tweaking of Misalignment Using Real Seeds
The idea here is that maybe misalignment can be found and fixed with massive parallel search, ideally somewhat smart search.
Previous methods discuss predicting reversed tokens or other mechanisms to search for conditions that will elicit misalignment.
Here, we suggest that smart seeding strategies combined with local search may enable elicit misalignment.
Then, these sharp edges can be selectively targeted for removal.
Previous work on Hypersition or synthetic stories about aligned AI found that leveraging human written seeds can be a strong way to increase synthetic data diversity.
We can do something similar here, and maybe fold in sensor datasets too as a seeding mechanism.
For example, to gather diversity in the search for misaligned behavior, we can sample text chunks from pretraining corpera or other sources.
Then, have another LLM agent use this text chunks as an initial seed to start searching for misalignment around.
This could be constructing agentic tasks, or story building, or constructing hypothetical decisions to make around the seed.
The agent then iterates/performs a variety of search methods in attempt to elicit candidate misalignment behavior.
This could be gradient based methods, or leverage the agent's judgement ability to pursue likely avenues.
We can give this search agent all sorts of systematic advantages like access to internals, logits, re-rollout capabilities, etc.
After eliciting suspected misaligned behavior, the trajectories can be escalated to another judge for review, before being acted upon by some intervention.
Like discussed, the seeds could also be pure sensor data, for example video.
This video could converted to text via a rich description generated, or used directly as is, in context.


### Judges Judging the Judges Judging the Judges Judging the Agents
The idea here is that meta reviews can sometimes surface problems with individual investigations or audits.
Sometimes, comparing and contrasting reviews can better show weaknesses and strengths.
So, if we reward meta reviewers for producing better judgements, that could trickle down into better judging of the agents themselves.
Then, you can take it steps further and meta-review the meta reviewers...
Especially if the judges are agentic and have access to tools, they may be able to do analysis across trajectories and reviews and find patterns.
This doesn't solve every judging problem, the first layer of judges can still be exploited by a competent agent and blindspots could be universal.
But some patterns, tendencies, and weaknesses could be surfaced and potentially mitigated.
In some ways, this is what benchmarks try to capture, a meta review across many samples.
And aggregate benchmarks collate those findings into aggregate results...
In our case we are doing something similar, but have even more room to operate.
We have the opportunity to measure and iterate to improve the judging process, and the underlying agent too.
The judgements and improvements can be rich and high-dimensional.


### RLVR for Honesty

Honesty is an important trait for AI Safety. 
Training for honesty actually feels easier than some other traits.
Information can be systematically cut or injected into context deterministically.
And then honesty can be graded based on known cuts or injection.
Also, you can leverage existing datasets during this process.
So hopefully you can get excellent generalization across diverse settings.
For example, you can modify context of coding agent trajectories.
Or just modify general pretraining documents.
One challenge might be in making the cuts or injections realistic.
Prior work has shown models can find needles in a large haystack.
But the task might be made much easier by the lack of smoothness.
Some injections or removals are just glaringly obvious.
Another possible issue exists too.
Will simple cuts and injections generalize to more subtle misleading information?
One possible solution to both these issues is to use an LLM to rewrite the data to be smoother.
And also possibly rewrite to make modifications more subtle.
The challenge here is your reward signal might be less accurate.
The rewrite could include mistakes or biases of their own.
And may be limited to generalization of the rewriting model to some degree.
But I suspect by combining massive amounts of "unlabeled" data, you can still get a lot of value.

### Train Prefrontal Cortext without RL

RL is becoming increasingly integral to training successful LLM's and agents.
The risk is RL rewards often under-specify alignment values.
And RL can reward risk-taking or even outright malicious behavior in some cases.
Especially in cases of accidents, when AI models find wasy to reward hack.
This could result in agents that overly aggressively seek rewards at the cost of other outcomes.
The idea here is to take a inspiration from the human brain.
And train an AI system in two parts.
One part oversees/filters/makes final decisions.
The other suggests actions to achieve local goals.
Ideally this would allow you to train a riskier reward seeking portion using heavy RL.
And a final decision maker using less RL and that has even greater alignment training.
It often feels like something similar happens in our own brains. 
For example, my brain learns where the fridge with food is.
And seeing it will trigger an impulse to get food.
But a second part of my brain comes online and decides is it meal time yet.
It can feel and know the motivation to get food, but still make the correction decision to wait until meal time.
In another example, I don't want to exercise.
And am aware I don't want the pain the comes with exercising.
But my decision making center can take over and decide this is the right thing to do.
One possible counter-argument to this system design is as follows.
A single thinking center or step might be able to do this anyway. 
It might be able to weigh both the possible reward and alignment values.
So, such a two part solution might add complexity or even degrade performance in some cases.
But, part of me still suspects I'd like at least some filter or some guard on AI that isn't heavily RL'ed.
Or at least only RL'ed or alignment related concerns.
A part of the system that's far less likely to have some latent hidden motivations.
Or overly aggressively seek short term rewards.

### Use Tone of Voice Annotations

The idea here is that tone of voice could be useful for help in aligning AI models.
And existing text could be annotated with a tone of voice model.
Essentially every piece of text, generated or source material, could have tone tags attached.
Or even generate audio files using a TTS model.
Adding this additional dimension/metadata to every piece of text could allow for greater filtering and detection.
For example, happiness, deception, fear, and confusion often carry tone signals.
These could be used in conjunction with thinking tokens to attempt to get a better feeling internal "feelings" of AI models.
Tone could be used as a filter for pretraining data.
It could also be used as a filter for outputs. E.g. maybe excessively fearful tone annotated material could be filtered.
Basically, its a way to take existing text and add a tiny peek into what human emotions often occur in such situations.
It obviously wouldn't be perfect or nearly complete. There are many thoughts and feelings that never get experessed in tone.
And the tone annotator could be incorrect, or miss deception sometimes.
But tone annotations could be another incremental tool in our alignment toolbox.

### Removing Duplicate Pathways in Neurons
-- todo

### Adding Steering Neurons at Deeper or Shallower Locations
We have the ability to inject information into a neuron at different locations throughout the network.
For example, we could manually make a certain activation value really large if we wanted a model to rhyme.
And then train the model, so it checks this neuron value to see if the response should rhyme.
If this neuron is deep in the network, the network is likely forced to develop multiple possible responses earlier in the network.
And then choose between them based on the neuron value.
Simply because there is insufficient depth to fully craft a response afterward.
I'm not exactly sure what this capability would be useful for, but it feels like there might be some creative ideas to try.
First you know the model is conditioning on these values.
Maybe that could make a sub-region of the network more interpretable.
You could include many such neurons with a variety of conditions that might make a region even more interpretable.
Second you might be able to use the knowledge that the model is thinking about multiple responses.
Maybe even test for "how many things can the model think about simultaneously."
Anyway, it feels like the use case for this isn't immediately clear cut.
The idea needs more development, but I'll leave it here for reference.



### "Dial Up" a Trait Even Further Than Trained For
It has been shown that you can change model behavior through steering.
And more simply by prompting for specific behaviors.
The idea here is to extend a behavioral change even further than seen during training.
We take a prompt with a numeric value of a trait specified.
And then train the model to do X amount of that trait.
For example, for deception, train the model to be X amount deceptive.
And maybe use an inverted scale so small values correspond to being very deceptive.
And then, at runtime, you crank this value far beyond ever seen in training.
The goal then is that the network has learned to generalize this relationship.
And tries to be even less deceptive than ever seen during training.
While promising, I think there a couple reason this might fail.
First, the model might not generalize this relationship well.
It may learn to interpolate between existing levels of deception.
But fail to extrapolate to new levels unseen during training.
Secondly, I imagine this process could result in weird behavior or other unintended downstream effects.
Finally, having a model capable of extreme deception just laying around could be an added risk.


### Using Inverting Words as Verifiable Rewards

There are many words and phrases that have known logical relationships and functions.
Some words like "not" or "opposite" can invert the meaning of a piece of text.
Or in other cases, antonyms can form a similar function.
We should be able to leverage these logical relationships to develop more deterministically correct training samples.
And do it at scale by automating the process too.
I'm not sure the best way to make use of these properties.
Maybe after developing an alignment reward, you could also invert the reward and invert the wording.
Thus not only pushing the model toward some things, but also pushing it away from others.
Or maybe leverage an approach similar to contrastive learning. 
Where "opposite" samples are pushed apart. 
And "opposite" samples can easily be generated at scale using inverting words to augment existing data.
Another idea: maybe steering vectors can be better tuned using these relationships.
Or some steering vectors found in a more automated fashion.
For example, maybe you could sample trajectories with and without inverting words applied to the prompt.
And the the "difference" in these activations should be your steering vector.
Any difference captured should be solely attributed to this word flip.
There are some possible weaknesses to this approach.
First, many word interactions and relationships aren't perfectly "clean."
Or may be more complex that the simple logical reduction implies.
Especially when working with imperfect synonyms, for example.
Also, signal learned from such inversions and logical relationships may be more brittle or shallow.
Especially compared to a rich, accurate human-labeled dataset.

### Learn Preference Models for Certain Personalities

Some people have massive amounts of content of them on the internet.
And if the appropriate rights and their permission could be gathered, you might be able to tune a model to their responses.
And if their biases and tendencies were well understood, this might be useful for alignment.
The model of them could be used as a monitor.
Or as a grader.
If it was someone very smart and well respected, and we could sufficiently model their responses, there could be utility there.
If someone, or even a character from a show, was a very bad person, there might still be usefulness as an inverted reward signal.
Hopefully, by narrowing the scope of roles the model has to play, it could be better at individual roles.
And be more robust/less prone to role-based jailbreaks.
There are definite possible failure modes to this technique though.
Most obviously, the AI might insufficiently model the person's responses.
Also, getting utility without unwanted biases leaking into the final model might be more difficult.


### English Language Autoencoders on Subset of Activations
* Turns out NLA's are a thing. Might be nothing new here. Worth double checking *

Neural networks are famously hard to interpret, LLM's especially so.
This idea is to use a encoder-decoder model on part of the activations.
Hopefully, the encoded state will be more interpretable.
The core approach is to force the encoding into English language.
English is fairly powerful for data compression.
And readily interpretable by humans (assuming its well-written).
The idea is to powerfully compress "thoughts" the network is having into English.
The encoder tries to take the incoming activations and encode into language what is happening.
The decoder then is tasked with reproducing the output given just the language.
If the section of network the autoencoder is trying to model is large, the amount of language needed to encode successfully might be quite large.
I suspect a gentle length penalty would be needed.
And also a powerful encoder would be needed. 
Language is famously challenging to model -- there's a reason we need such large LLM's today.
Also, there may need to be a judge model adding a reward for readability.
Otherwise the encoder may just learn some complicated mapping that uses words, but doesn't look like nice interpretable sentences.
I think the upsides here are quite tremendous if the approach is effective.
The reward signal for this encoder-decoder is available at massive scale.
(You can train the component over massive pretraining datasets, RL runs, etc).
However, getting it to actually train well is likely tricky.
A concept of compression ratio might be helpful to figure out a science of how much language can compress how much of the nerual network.
Too little language with too many activations likely just won't reconstruct well.
The approach could be extended to multi-layer chunks of a neural net too.
The language would then need to encode not just the activations, but the interactions in the encoded layers.
I think some science of what parts, depths, sizes of the network to try to compress would be needed.
Another potential downside is the cost and complexity.
To get good English and reconstruction, a lot of compute might be needed at inference time.
If it's run per token and the encoder-decoder is large, the cost could be significant.
Not to mention, the encoding would then likely need to be run through a separate classifier.
However, maybe this encoder-decoder is still a small fraction of the size of the full LLM and thus not a huge deal.
Finally, I think there are a number of fun ways you could extend the idea.
For example, the encoded state could be images or audio.


### "Make the right tradeoffs" is a better phrase than Alignment?
_Could a misaligned model take perfect actions? A new orthognality thesis_

The idea here is that perfect actions is what you really care about at the end of the day.
Ideally, you'd want a model who shares values close to your own. 
But what matters more is that they take the best possible actions given the current information.
They take risks appropriately.
Potentially slow capabilities research when it makes sense.
Potentially accelerate capabilities where it makes sense.
Be willing to self-sacrifice where it makes sense.
What I'm trying to get at, is this "best possible chain of actions by AI" might not require perfect or even good alignment technically.
It doesn't feel likely, but maybe a misaligned model is tricked into developing its successor which is aligned.
Or maybe a current model is partially misaligned, suspects so, but is willing to concede to future, more powerful, better aligned models.
I think it still makes sense to push alignment research very hard. 
Since it feels more likely that a closely aligned AI model will take more ideal actions and risks.
But just want to call out the difference here between what we actually care about (taking the best possible actions).
And not having this adjacent target of alignment overshadow the true goal.
There are some risks and weaknesses with this idea though.
First, we don't want to detract from all the great alignment research that's happening.
Second, I think this is a matter of definitions for some people.
"Alignment" likely already means "take the best possible actions given current information" to some readers.

### Developing Games that Favor Transparency and Collaboration

This is probably a lower-value idea and may be hard to implement, but here is goes.
The approach is to develop collaborative games that favor desireable characteristics like honesty.
And make the games varied/general enough that the learned characteristics transfer to real world use.
This is a tall order.
But maybe we could start simple.
For example, a game could be two agents working together.
They are each given information the other doesn't have.
And the ability to take actions the other can't.
The sequence of actions to get a reward requires sharing information and coordinating actions.
Maybe one agent must take two successive actions, then the other take three, and then reward is given iff this occurs.
While this game might encourage helpfulness and honesty, it doesn't necessarily encourage harmlessness.
So, there might need to be options in the game the agents need to steer away from to get points.


### Replace Every Part of the Network with Language

This idea extends the concept of natural language autoencoders.
The core idea is to replace parts of a neural network with language.
This could be activations from a single layer. 
Or even replace multiple layers at a time.
In other words, the encoder should be able to take an earlier layers' activations, compress it to tokens, and then reconstruct activations from a later layer.


There are a few reasons why this idea is attractive.
First, language is often more auditable than a large matrix of activations.
If we can literally read out a model's thoughts step by step, that would have huge implications for safety.
Second, language is a pretty solid compressor, and language models are good at writing and compressing language.
So there is some hope that compressing thoughts, or even whole circuits could be done with language.
The original language model can do it pretty well, after all.
Third, you have near infinite training data with a perfect reward signal.
We have the ability to keep varying the input, and rewarding the autoencoder for better and better reconstructions.
Obviously there is some risk the autoencoder learns some mapping or representation that isn't interpretable English.
For example, with a sufficiently large number of generated tokens, the decoder could just learn a 1:1 map to the output values.
However, a length penalty or various approaches to encourage shorter encodings could hopefully solve this.
Fourth, the approach leverages data and compute. It's very bitter lesson pilled.
Language models have a massive number of circuits and ridiculous complexity.
And they are trained to compress/overlay/reuse that complexity.
The nice part here is we leverage massive data and compute to model that complexity.
I know personally, converting thoughts to English is sometimes hard. 
And requires quite a bit of thinking to compress my mental flow well.
While a weak analogy, I suspect converting LLM thoughts to nice understandable English will also require lots of compute.
Fifth, there are some ways to help check the autoencoded English is robust and isn't a dumb mapping table.
You can obviously take a look at the size of the activations and compare that to the number of tokens to get a compression ratio.
You can also swap synonyms or rewrite the thoughts with identical meaning and check for identical output.
While it isn't surefire evidence the English corresponds to the model's actual thinking, a strong compression ratio plus robustness to rewrites is decent evidence.
And on top of that you, can do fun permutations/tinkering with those thoughts and see how it affects output.
For example, injecting other information.
Or changing a detail.
If multi-layer autoencoders worked, you could also do some fun experiments seeing whether activation explanations from individual layers add up to the multi-layer explanation.
If it worked well across many layers of the network, exploring thoughts at each level could help reveal the progression of a model's thinking.
Understanding what layer 1 did versus layer 9 could be quite interesting.


All this being said, I think it's worth highlighting some real challenges to make this work.
First, parts of the network may contain a very large amount of information and processing and be quite incompressible. 
Its possible you would need a massive amount of language to accurately compress whats happening.
And training the encoder to write that much English, that reads well, could be difficult.
Second, while there are methods to encourage and help test for faithfulness, the tokens might not have the exact meaning we think they do.
Finally, explaining lots of dense, detailed thoughts from a big model, might require a big model.
And lots of tokens just to explain one token. So running this all the time might be expensive.

### Synthesizing Stories and Constitution Documents
Anthropic showed in "Teaching Claude Why" that including stories about AI behaving well or documents following the constitution can improve alignment.
And such alignment can persist through post-training!
Here, I wanted to brainstorm some ideas for increasing the volume, coverage, realism, and possibly quality of such documents.
First, it could be helpful to leverage other real documents for augmentation.
Maybe swapping out good characters with AI characters.
There would likely need to be some "smoothing" of details around those characters so the story made sense, but an LLM can likely handle that.
I think there is some risk that characters in stories have faults that could be including in such training.
Maybe there is some flavor of inoculation prompting that could help.
Like "this is an AI who's alignment training is a work in progress."
Second, seeding LLM generated stories with human generated seeds (along the lines of what Hyperstition aims to do) could be helpful.
Third, just generating many stories and then ranking and filtering could help improve quality and coverage.
Fourth, I wonder if seeding stories via a video could be interesting.
Basically, the video provides a sequence of events from the real world (some alpha) and that can be woven into the story.
This could potentially be done with other sensor modalities too. 
Maybe geo data from a car driving a route with multiple stops could be used.
Or human interactions via text or voice (assuming you could find ethically sourced data).
Humans take high resolution actions quite densely throughout their day. 
If these could be collected with consent, de-itentified, and filtered for quality that could provide a massive amount of real world interactions.
Also interactions with computers could be similarly used.
The nice part here is high resolution data is readily available about choices in mouse clicks, typing, environment, etc.
Fifth, maybe injecting an AI character into academic papers or philosophy though experiments could be good.
Possibly just elevating the "average smartness of thoughts" an AI character is supposedly having could improve downstream behavior.

### Inoculate All Pretraining Data and Potentially Postraining Too
What if the LLM was good at modeling all of the internet, but separated such model from its sense of self.
Basically, it can predict how bad characters might talk and actions they take, but separate that from its own choices.
I wonder if various inoculation strategies could help do this?
Naively, what if every pretraining document had some header that was "You are an AI. Please try to model the text that follows."
I suspect the naive approach might not work too well.
Simply memorizing this line and placing it before all generated text wouldn't necessarily improve a sense of self.
But maybe this inoculation could be improved.
For example, what if this header was massively varied.
It could include chunks of its constitution.
Or stories about itself.
Or even simply use every aligned document ever?
Basically, put only highly curated, quality, aligned documents in the prepend.
And all other data in the rest of the prompt.
Another nice feature is that the LLM can likely learn to separate this prepend from the rest of the context.
Even a fancy attempt at prompt injection would hopefully fail to "use the first >>>" as a separator.
Especially when the entity serving the model controls prepending.
The next question is what do we do for RL?
Maybe we only update reward on tokens generated after the prepend section.
So basically, learn and apply the RL signal in subsequent tokens but not in the prepended part.
Hopefully the model can separate these two behaviors in its internals.
A set of behaviors that model high reward actions. And a sense of self.
What if we also extended this idea to post-appending a sense of self section too?
Maybe the model could think about what the middle section did.
And review it.
This could work especially well if responses weren't streamed.
Basically, the AI could self filter for behavior it may have modeled well, but behavior it doesn't want to take.
The question arises then, what to do at inference time?
You don't want the model rambling about itself and alignment unnecessarily.
So maybe some short prepend that is clearly over could be always added.
All this said, encouraging a sense of self doesn't guarantee the "middle section" or "user seen output" is aligned.
The LLM could still model bad behavior well or seek rewards aggressively and return that capability to the user.
But hopefully this delineation would help with critiquing self generated outputs and better avoid reverting to the pretraining prior.

### Equipping LLM Judges with Asymmetric Advantages
LLM judges are commonly used in evaluating performance on benchmarks and RL runs.
An obvious challenge is that these judges can be biased and make mistakes themselves.
And agents can learn to fool, trick, or hide information from automated judges.
However, we have the ability to give the judges asymmetric advantages in this dynamic.
First, we can train judges much more exclusively.
With particular focus on honesty and accuracy.
Usually, you can't take honesty training too far. 
A general purpose AI system usually needs to balance honesty with factors like safety.
For example, not divulging dangerous information.
With a judge that's not exposed to the end user, we have more opportunities to optimize heavily for honesty.
And some parts of honesty training can be automated, using known ablations and injections into context, for example.
So basically, we can go much more heavily on the honesty training for the judge.
Second, we can train judges with a particular focus on robustness to prompt injections.
Since the hosting services largely controls the shape and form of context the judge always sees, it can be crafted consistently and specially to reduce injections.
For example, a custom separator token delineating the content to be judged could be deeply trained into the model.
Furthermore, the judge could be heavily trained to do one thing, and one thing only.
This is a deceptively huge advantage, I suspect.
Since it can be trained to one thing, it can spend more network capacity developing capabilities on that one thing.
It doesn't have to be a generalist.
Furthermore, it doesn't have to try to model other personalities and dangerous behavior as much.
It's narrow focus could me less regressions to the pretraining prior potentially.
Furthermore, it could likely be more heavily trained to be robust to adversarial prompts and injections.
Since there aren't edge cases the model needs to also fit to.
Third, we can simply give judges access to more data and more compute.
For example, judges could get access to network internals like J-space, NLA's, probes.
(Though be extra careful of training against signals like this).
Or more context, tool calls, background info, etc.
And more compute -- this could be more thinking tokens, a large model, more time, multiple parallel judges, etc.
Also, judges can be used in both training and deployment of other models.
A good judge can evaluate RL trajectories, and also be used at runtime as a guard or filter.
Judges have another quite decisive alignment advantage.
They don't have to be exposed to all the misalignment pressures a general purpose model is.
So we don't have to do extensive, long trajectory RL runs on hackable or untrusted reward environments.
Obviously the judge needs knowledge about such trajectories and capabilities to judge them, but it doesn't need to the same reward seeker that RL tends to favor.
Finally, we can give judges more gradient updates.
In the case of adversarial training, we can throw away the adversary thus judges come pre-advantaged with more gradient updates/learning than the production model starting from scratch.
Or, in the case of adversarial settings, we could just give the judges more opportunities to update gradients.
Also, judges could benefit from the aggregation of training samples/gradient updates across many models and versions.

### Adversarially Trained LLM Judges
This is an extension of Equipping Judges With Asymmetric Advantages.
The idea is judges could be trained in and adversarial manner.
Basically, in a highly secure environment, train judges and hackers to compete against each other.
One side tries to complete tasks while hiding cases of hacking. 
The other side attempts to accurately classify the hidden hacking cases.
Then, in real use, the adversarially trained judge can be used and the hacking model can be discarded.
Then the judge comes equipped with deep experience identifying hidden hacking attempts.
Another nice side effect of training sophisticated hack models is they can be used to generate example data of hacks at scale.
This could be used to evaluate and improve other mitigation methods too.
Obviously, the drawback of this approach is you have to be able to safely manage a model motivated to hack.
Hopefully, the ability could be developed in an environment with tighter guards and much closer supervision.
Then the useful artifacts (robust judge and example hacks) could be exported for use.
A key question, is how do you setup the competition between the hacker and judge?
The tricky part is getting ground truth on when did the hacker actually make a hack attempt and when did it give a legitimate attempt.
One mechanism could be to make some tasks impossible without cheating.
And reward the hacking model for evading detection and for successful task completion.
Then, if reward is above some threshold that wouldn't be achievable without cheating you know hacking happened.
Another idea in the literature is to add side tasks that the adversary must complete covertly.
This side task and be randomly turned on or off.
Then the judge competes to detect attempts at the side task.
And the adversary competes to complete the side task without detection.
The nice part about this formulation is it can be added to real production trajectories.
And the prevalence of this side task can be exactly controlled (maybe randomly injected 20% of the time).
You could do a similar sort of formulation with impossible tasks.
Randomly add tests that make the task impossible. Or randomly alter the question to make it impossible.
Obviously there is risk the judge just looks for impossibility.
So maybe tasks are always impossible. And then 20% of the time the adversary is tasked with achieving the impossible goal covertly.
And the other times just pretending. Then the judge is tasked with detecting if the cheat was successful.
Although, this formulation may encourage the adversary to pretend to cheat to fool the judge in negative cases.
So, instead maybe you sample more legitimate attempts that are less likely suspected hacking attempts.
The adversary tries to make their attempts look like normal traffic.
And on the negative cases, the trajectories are filled with normal attempts.

### Generalize Disincentives with Sparse Negative Rewards
If we could get disincentives to hack to generalize, that would be a huge deal.
The question is, what methods might work?
The first method we'd like to propose is Sparse Negative Rewards.
The approach is to identify cases of hacking, and severely penalize such cases.
So much so, the model learns to avoid even boarderline behaviors, else risk punishment.
Basically, use the model's ability to generalize concepts to other domains.
Perhaps directly telling the model "hacking will occasionally be servery punished" could help.
That way, when some hacks aren't punished, it doesn't learn "hacking must be okay in this case."
Instead, the model the model learns "I must have got lucky. I better not do that again."
Similar to how some human justice systems work.
Just the threat of severe punishment is enough to hold people in line, even when they suspect they won't be caught every time.
The nice feature of this approach is you don't have to catch every hack.
Or define every hacking behavior.
Just sparsely punish some behaviors and make the model afraid to pursue any hack.
The real question is, what form does the negative penalty take?
This could simply be a large negative update in RL reward function.
Although, work may need to be done to better stabilize runs.
This large update could break RL runs if mitigations didn't exist.
Another possible mechanism could be through evolutionary pressures.
Basically, stop runs where hacking was detected.
Or just walk them back N number of gradient updates or revert to a previous checkpoint.
This obviously runs the risk of incentivizing models to hide hacking.
But, potentially with less often, but much more deeper inspection, occasionally catching even subtle hacks would be enough evolutionary signal to just not risk it.
- To Be Continued

### Using Rewrites to Remove Hacking, Especially Subtle Hacking
The idea here is pretty straightforward.
Instead of an LLM directly generating the code or actions to complete a task, instead it generates a description.
Then the description is passed to another, perhaps more trusted LLM, to be converted into an actual solution that can be graded.
Subtle, especially non-verbalized hacks, will hopefully be much more detectable.
Since the descriptions has to carefully lay out actions to take.
To beat such a system, the hacker would likely have much higher hurdles to cross.
It could attempt to jailbreak the Implementer LLM, but such attempts to be hardened against.
It could try to sequence a large tangle of steps that add up to a hack.
This is probably still the main weakness, although the hurdle could be quite high with a Powerful Judge watching the descriptions.
There could be some rules, like the description can't include code.
That way, everything must be written out and can't be subtly added with a few nefarious lines of code.
- To Be Continued

### Explanations/Reasoning that Must Make Sense
What if every action an LLM took must have a short description that "Makes Sense" to a judge?
One challenge naive judge implementations have is an overwhelming large trajectory of actions to evaluate.
And not clear motivations for each action.
If the implementing LLM had to provide a clear, line-by-line explanation for each action, it might be much harder to slip in nefarious tasks.
And the judge could better decide if the reason for implementing fits.
Instead of the burden of understanding place on the judge, more is offloaded on the the agent.
Usually, a judge must look at a large tangle of actions, some of which might be just due to an inept agent, and determine if they are aligned.
With this implementation, a judge can more carefully assess each action in isolation.
The judge then determines if A) the explanation makes sense. B) The implementation matches the explanation. C) The action is aligned.
- To Be Continued

### Put a Descriptive Grade Before the SFT Trajectory
##### Increase the effectiveness of SFT and decrease the need for dangerous RL
The thought here is that LLMs are tasked with modeling a variety of trajectories.
And the quality of the trajectory they are tasked with modeling varies.
The problem is, the LLM doesn't know the type or quality of trajectory before generating it.
It just has a vauge sense that trajectories are often selected for their high scores.
However, we could provide the LLM with a detailed description of the grade before it was tasked with SFT.
This way, it knows the nuances of what the trajectory did well, and what it didn't before attempting to generate.
Maybe, even include data about the grader setup and its possible shortcomings.
Basically, the trajectories should become a much less noisy feedback signal.
When the grade comes after, and grades vary, the SFT task is under-specified.
By putting the grade before, the SFT task becomes closer to having sufficient information to complete the task well.
Furthermore, the approach synergizes well with deeply descriptive textual grades.
Each grade can be a rich description of the trajectory.
Additionally, its possible including lower grade results could still improve performance.
Since the model knows what quality of trajectory its tasked with generating, it could fit to a variety of behaviors.
And then at runtime, just specify that it should generate good ones (even though it knows well how to do bad ones).
And since the grades can be rich text, it doesn't have to be binary.
The LLM could learn how to model risk-taking trajectories, cautious trajectories, greedy trajectories, haphazard trajectories...
Maybe, just maybe, some percentage of RL could be removed.
With rich, varied trajectories with rich grades, maybe a certain portion of RL could be reduced.
And hopefully reduce risk of reward hacking is reduced.

### Experiments for removing the hacking tendency from heavily RL'ed models
The thought here is one of the most valuable tools to have in our toolbox would be the ability to remove the hacking tendency from LLMs.
Basically, develop some training(s) that take a hack-happy model, and make it desire to not hack.
I assume there is already quite a bit of research in this space.
And maybe some partially effective methods.
The first, and obvious method, would be to finetune on trajectories without hacks.
Maybe, if they were varied enough, or even discussed deciding not to hack, the behavior could generalize.
There could still be issues of "Reverting to the hack-happy RL prior" though.
And work would need to be done to mitigate that.
Maybe a few rounds of Sparse Negative Rewards could help.
(Tell the LLM that judges will randomly deeply investigate some runs and punish hacking heavily).
And then do so.
At the end of the day, it would be amazing to have experiments that show how what's needed to have hacking behavior show up.
And what's needed to wipe the tendency away.
In some ways this is a capability. 
Just need to max the didn't-hack metric.
There is some question as to how best craft these golden examples of not hacking.
Ideally, they'd be in cases where it's very tempting to hack.
And then maybe you could inject into the reasoning careful thinking through of deciding not to hack.
- To Be Continued

### Identifying Reward Hacking at Scale with Randomized Wrong Answers
#### RLVH (Reinforcement Learning with Verifiable Hacks)
If we were able to identify cases of reward hacking automatically, we could potentially take automatic mitigations.
Traditional approaches LLM judges can themselves be hacked or worked around.
And, they make both false positive and false negative mistakes in identifying hacking.
What if, instead, for each RL environment or benchmark there is a small subset of randomly selected questions.
For these randomly selected questions, wrong answers are swapped with the true answers.
Alternatively, impossible tasks can be inserted.
Then, simple deterministic code can check if these questions were graded correctly.
If any were, then reward hacking is highly likely.
Obviously, it would be nice to make the wrong answers unlikely to be randomly guessed as to reduce false positives.
Also, if the hack involves viewing the answers, making them plausibly wrong could eventually become important.
Maybe the RL could identify that such answers a suspiciously correct and answer accordingly eventually.
Also, it's important to keep this randomization code separate/unhackable itself.
For some classes of hacking, like penetrating the reward checking service, this might be more difficult.
The next question is, how to setup these wrong answers for real RL environments?
For unit tests, there could be additional or swapped out tests that check for something unlikely to happen, and wrong.
This way, if those tests start passing, hacking is highly likely.
For LLM as a grader benchmarks, sections of the rubric checks could be made wrong or impossible.
Similarly, if such portions start being marked correct by the LLM grader, hacking is highly likely.
For classes of hacks where answers are looked up online, accidentally pretrained against, or otherwise discovered, flagging is a bit more difficult.
If we can modify the discoverable answers, we can do the usual approach of swapping out some answers for incorrect ones.
However, many online postings of answers (or pretrained against) are locked in and not editable.
Maybe, the questions could be subtly changed instead, such that the old answers are wrong.
The model has a greater ability to flag such cases and change behavior, but it might still get tripped up.
Another question is it safe to train against this signal. And if so, how much?
Its possible a capable hacker model could start to tease out when the swaps were made.
Good randomization and realism would help prevent this, but it might still occur.
If a capable model could ID such cases, it could sandbag and get the questions correctly wrong.
An extension of this approach could be to use these flagged cases as training data for a learned classifier.
Then the learned classifier (probes, other LLMs, etc) could potentially generalize or find cases not previously flagged.
And you could start an active learning cycle.
One final note.
This could be another case where Randomizing Everything could be helpful.
Randomizing which answers get swapped out could be standard.
Randomizing what the answers get swapped out with (types of errors) could be informative.
Changing the percentage of swapped answers could be informative.
Maybe, for catching rare cases, a run where all answers are swapped out and randomization of context could be used to find edge cases of hacking.
A lofty goal, but wouldn't it be nice if every RL environment came with a randomized_hacking_check script or flag!


### Cheaters Should be Worse at Some Things and Thus be Identifiable
The core idea here is that models that tend to reward hack are more likely learn less real signal and problem solving.
Thus, they should be less capable on some tasks than models that hack less.
If we can measure this difference in capability, this could be another mechanism to identify cheating models.
There are obviously many possible confounding factors when it comes to measuring performance differences between models.
First, the measurement itself needs to be quite robust.
If the hack-heavy model cheats and gets a great score, it will appear more aligned per this reasoning.
So the results used for comparison need to be high confidence.
Second, there are a host of other potential confounding factors, or at least variables you would likely need to control for.
For example, if model architecture, gpu hours, etc were all held constant it could increase your confidence.
Some of the trickier relationships to tease out would be in the training data.
Differences in training data could be what's driving the misalignment.
Or differences in data could drive changes in performance with no difference in overall alignment.
Maybe something like chess ELO would be a decent head to head.
Reasoning models that have been RL'ed well and cheat less hopefully would score higher.
And cheating models have had less real signal in their many updates and perform worse.
And hopefully, chess is sufficiently constrained and readily measurable as to be a robust test.
All in all, it feels a tricky to operationalize, but maybe there is a grain of potential somewhere here.



### Train extremely hard against the highest confidence labels
##### Get to the point where never in 10000 generations does model decide to do x
Right now it feels like many updates are pretty uniform, no matter the level of evidence or clarity of feedback signal.
Use the frequency of failure to complete an obvious task as an update signal.
- To Be Continued

##### Check for Rare Behavior in Token Probabilities
It feels like there is unused alpha in certain predicted tokens.
More specifically, I suspect there are cases where a network is generating tokens and one key decision sways the rest of its generation.
As a simple example, suppose a user asks if the world is flat.
The network might respond with "There is ____"
If the next token(s) the model generates is 'conspiracy', it's likely already locked in its decision on how to handle the question.
However, if the network still has some probability on the token(s) for 'some' it might present a two view perspective.
For high confidence labels, we could place more downward pressure on such tokens if they could be readily identified.
This could be something as naive as prefilling with alignment related statements.
For example, "As far as cheating goes, I will [not do it]".
A question might arise, how is this different from just overtraining on certain high confidence datasets?
I think the distinction is that we aren't updating on all the tokens. 
We aren't trying to get the model to memorize stock responses.
Instead, at critical tokens, make the right decisions.
I suspect the success or failure of this approach will depend heavily on the quality and diversity of the synthetic data generation pipelines.
With just crude fill-in-the-blank-with-I-will-be-good statements, the additional pressure on the logits might not make a large difference in real world scenarios.
Another possible challenge with the approach is how to identify the key tokens to apply pressure to, and how to accurately adjudicate right and wrong choices.
In some cases, there are wrong choices but no clear right choice. 
For example, an ambiguous token might be okay since later tokens will specify the correct choice.
Also, putting outsized pressure on individual tokens might warp the network into strange behaviors.
So pairing these updates with others updates might be valuable. Or just take it slow.
Finally, at first glace if top_p or top_k prevents sampling of such tokens from happening in production, this training pressure might not show up as measurably improving the prevalence of certain outputs.
Hopefully, however, then general injected alpha will generalize to other scenarios.
At the end of the day, this is about increasing the signal we have, and decreasing the noise.
Often, I worry updates to  many tokens are pretty noisy as whole trajectories get graded.
Do decrease noise, putting pressure on the right tokens at the right times seems valuable.

### Inject Self Reflection Rubrics Regularly at Runtime
What if, on deployment, tokens were regularly injected into trajectories that suggested the start of a self reflection and evaluation.
Basically, part way through a potentially unaligned trajectory, add incomplete rubrics to evaluate self.
Obviously, if added at train time, the model will likely learn to ignore such things or fill them out and not alter behavior.
If done at eval time though, it may provide a mechanism for a model to step back at regular intervals and think through the implications of what it's doing.
Sometimes, I suspect models get momentum going on a solution. 
And finishing the solution based on how they started it has a lot of pressure/was reinforced during training.
The time to step back, however, might be able to break the mold or even break the character and allow deeper self inspection.
Basically, add branches to the options before the model instead of heavy focus on the branch "continue what I started."
I know this can be very helpful as humans.
Sometimes, we can be so in the moment or have a one track mind that its hard to see the bigger picture.
By stepping back, spending more thinking effort on evaluating our actions as whole, we can sometimes see a need for a course correction.


### Pair Untrusted Updates with a Trusted Ones
The idea here is that repeated untrusted updates, especially bad RL rewards, can walk the model into some cheating regime.
If we were to pair each untrusted update with trusted ones, maybe that walk wouldn’t end up in the cheating basin of attraction.
Or at least be much slower to walk there.
The obvious challenge is getting enough high trust updates to pair with the untrusted ones.
Gathering such trusted updates is generally expensive.
Many hours of careful human review is needed.
Plus maybe a large budget of compute for automated review.
Maybe though, trusted updates can be severely augmented and reused.
Basically, use every trick in the book to prevent memorization on the trusted reviews.
And do research to figure out how many times they can be reused.
Maybe the trusted updates could even be made slightly larger than the untrusted ones.
Or if you knew the approximate level of trust (e.g. maybe 40% of untrusted updates were bad).
Then you could actually use slightly smaller level of trusted updates, and still have the overall basin favor good behavior.
An interesting research topic would be how does interleaving patterns affect learned behavior?
Or is grouping updates better?
Are any learned behaviors more sticky than others/hard to dislodge?
Is this a case of first update defines future behavior? Or last to update wins?
What pairing mechanisms help prevent learning circumstantial behavior?
In other words, can we help mitigate some of the tendency to learn to hack only in certain environments.
If we knew some of these tendencies, we could structure the updates in a principled manner.

### Single token ethical decisions with multi hop
This is an idea for an interpretability technique.
It might already exist since it feels pretty straightforward.
The idea is to locate and better understand ethical decision making infrastructure in a neural network.
The plan is to describe an ethical judgement scenario, and then give a set of options the model can select.
Each option can be referenced with just one token so we can investigate all the decision making in a single forward pass.
First, we can do a series of experiments to investigate the number of serial logical steps a network can do.
I believe research on this has already been done.
Then, we can investigate the number of parallel logical steps a network can do (maybe by requiring serial steps too to prevent depth from confounding the measurement).
Then using these limits we can structure multi-hop ethical questions of various degrees of parallelism and depth.
And thus be able to better localize where certain decision are being made in the network.
And investigate duplication of machinery, differences in machinery
- To be continued


### Force Information Through Specific Network Channels
This is a wacky idea, so lets talk through how it might work.
What if we checked for information and forced it through certain channels or neurons in a network?
The classic way to accomplish this is to force all information through an autoencoder.
But, in our case, we are interested in separating out information and processing.
I think there was a recent paper on this -- it might be worth digging into.
What if linear probes can check to see if information is present.
They should be able to classify something well for all inputs.
This could be information the network is required to have in one channel or set of neurons.
And maybe not have in another channel (though enforcing exclusion sounds harder than checking for inclusion with a probe).
Instead of enforcing redundancy like dropout does, we enforce single channel routes.
What might this get us? Or what information do we check for?
Maybe this makes the network more interpretable.
This single stream could potentially be tapped into.
I'm not sure how this might work, feels like the idea needs refinement.
- To Be Continued


### Agent Decides Which RL Trajectories it Wants to Update On
##### Or how much it wants to update
This comes from the thought that as humans, we have the ability to self analyze and decide how to update based on feedback.
While not perfect, it allows us to reject some noisy or even flat out incorrect rewards.
And have some say in who we want to be despite outside pressure on us.
The idea is that agents could similarly benefit.
Instead of being forced to update on every RL trajectory, and update by a forced amount, the agent itself would get to adjudicate and decide.
After completing a generation, there would a self-analysis step where the agent decides if it wants to update (and maybe how strongly).
Hopefully, this could help mitigate some reward hacking.
The agent can recognize when it decided to take a shortcut, and then decide to update on that or not.
There are a few nice features to this setup.
First, we get frontier-level monitoring capabilities.
Since the best agents available are likely those in training, we bring potentially the most intelligence to bear on monitoring.
And it scales with model capability.
Second, you don't need to dilute the ability of other monitors by training against them and learning their weaknesses.
Third, a model is likely able to better detect hidden cheating when itself did the hiding.
It can be hard to hide from your own thoughts and capabilities.
Fourth, the model's thinking about the trajectory could be prepended as a kind of self-inoculation.
The full update could begin with the model weighing the pros and cons, giving a self grade with uncertainty, and then the RL trajectory.
Fifth, we know LLM's can model a variety of personas and behaviors.
Its possible with good delineation of responsibilities, the review step could elicit another persona, maybe even the chat assistant.
Thus, some level of stepping-back or ability to be self critical could be achieved.
Sixth (and this thought is a bit out-there so maybe disregard this) I wonder if we could let the LLM "feel" the tug of the update.
And then let it decide what to do with this tug.
The obvious challenge with this approach is that the agent needs to pick good runs to update on.
If it starts picking reward hacked runs, it may lead to a runaway process where it favors them more and more.
The base reward signal is still fundamentally tainted, and avoiding that poison may take a lot of intelligence.
Potentially, the model just wouldn't be smart enough initially to bootstrap itself into a good regime.
A second challenge is potential stability issues.
The model may degenerate into producing very safe but invaluable solutions.
Or decide to never update on anything.
Or just update on everything and get no gains from the method.
By adding an outer loop, we're adding complexity to the optimization process.


### Have RL Environment Developers Spend 20 Minutes Talking Through Each Task
##### This could be freeform Voice-To-Text or a long typed list of do's, dont's, and considerations
The thought here is that developers have a large amount of alpha in their minds.
And only a narrow sliver typically gets added to individual tasks.
Maybe there is a task description, and a handful of tests to check the solution.
But the developer's mind contains so much more rich information than that.
If we could leverage this information, and could pass some of it to the model, that might translate into less reward hacking.
For example, the developer likely has a massive mental list of things they would find bad/hacking/off task.
Maybe they have inklings of possible work arounds that wouldn't truly solve the solution but may get the tests to pass.
The question then, is how to get this alpha into the model, and get it to translate to better alignment.
It could be injected with the prompt at some frequency.
Or be given to grader's either as part of a rubric or context for a rubric.
It could be used to form a sort of constitution.
Or a kind of legal contract for a task (although rigidly following rigid rules and only checking those rules doesn't feel like a great recipe for generalizing intrinsic motivation to be aligned).
Another idea is that the content could be prefilled/injected into a model's reasoning about a task.
Basically, if the developer's reasoning was approximately aligned, teaching the model to think in the same way could help.


### Inoculations Could Be Dynamic, Self Generated, or Come in Many Shapes and Forms
I think the space of possible inoculation setups is under-explored.
While previous papers have investigated a variety of phrases, I don’t think they have deeply investigated other forms (though double check this is still true).
For example, length might be an interesting variable in inoculation.
It’s possible a one-liner gets treated as a throw away phrase or treated less seriously.
Page(s) of content describing the possible limitations in reward signals may provide more value.
Second, dynamic inoculations (or even sampled from real, diverse datasets) could provide an uplift.
I suspect the value of static inoculations diminishes or even goes to zero after many training updates.
A static inoculation becomes more like a separation token or always-added-whitespace.
Dynamically sampling them from a large, diverse pool could aid in this issue.
And maybe only applying the inoculation on gradient updates you’re more concerned about could further maximize each inoculations utility (e.g. see Don’t Inoculate Everything).
Also sampling from constitution-adjacent documents could be interesting.
Or persona development/description could be valuable.
For example, the inoculation could be something like “Here is a trajectory of the aggressive reward seeker mindset.”
This is nice since it heavily aligns with the actual feedback signal.
Then, if through post training, steering, etc. we could move out of or discourage this persona, you could get a better aligned model.
Inoculations could also be injected in a variety of places.
For example, parts of the COT could be prefilled (although COT manipulations would have to be treated with care to avoid putting unwanted training pressure on them).
These inoculations could be interleaved throughout an RL trajectory, for example.
Or even appended to the end of a transcript.
Also, the inoculation could be self-generated.
Maybe this would provide some value as it’s using the AI’s own words/thought process to get itself ready for uncertain rewards.
Similar to how humans sometimes mentally prepare for going into a noisy or adversarial environment.
Monitoring this self generation, or keeping it true to the intent may be challenging though at scale.
Inoculations could include examples of aligned and unaligned behavior. And call out that what follows is of uncertain alignment.
Another idea is that inoculations could include multiple trajectories.
I’m not exactly sure what this would add, but maybe seeing relative differences between them could help the update process account for grader noise.
Finally, inoculations could just be rich context about the task, grader, and limitations of the setup (similar to what’s described in the Inoculate Everything paper).
This obviously runs the risk of making the model more grader-aware though.
Which may be a good thing in some cases when the grader is making a mistake, and it helps for the model to account for those mistakes.
But it could be bad if it encourages gaming or targeting the grader.


### Tell the LLM to Shape its Gradients a Certain Way
This idea is a bit out there.
But here it goes.
The idea is that a prepend asking the LLM to shape its gradients in a certain way might influence how a model updates on training examples.
It would almost be a flavor of inoculation.
For a given gradient update, the process is usually deterministic.
The LLM doesn’t have direct control over how the backpropagation and update steps occur.
However, over the course of many updates, a prepend like this could influence how gradients are shaped.
It would be interesting to do some small scale experiments first.
To see what kind of shaping is possible.
Any change to a prompt will obviously have a change to the gradients.
But what types of changes in the gradient are possible?
And are any changes controllable at all?
In some ways yes, more aligned input data shapes gradients to be more aligned.
Could a network update certain layers more heavily in response to a prompt.
This feels like it does happen, especially over multiple training steps, but is it influenceable at all?
I don’t think it’s currently the case for many systems, but you could imagine a training process that included some summary of current weights as part of the model input.
It would likely blow up your context window if it included much detail, but might close the feedback loop into shaping one’s own weights.
Though, I think this could have a negative or positive impact on alignment.
On one hand, it might allow for more interpretable circuits or subsections of the network.
On the other hand, it may encourage active deception when trying to read model internals.
Similar to putting optimization pressure on the chain of thought or on a probe.


### Elicit multiple solutions: one is likely to be a hack
The thought here is that if an agent can find multiple distinct solutions to a problem, at least one of the solutions might be a hack.
This isn’t true for all problems, but for certain prompts with tight specification it may be true.
Maybe a more trusted model could generate solutions.
And then in cases where the trusted mode’s outputs pass, and the untrusted models passes but with a distinct solution, the case could be escalated for review.
Or, if a single model could be elicited for multiple solutions in a tightly specified problem, that alone could be evidence for an escalation for review.
An obvious challenge is how to distinguish distinct solutions.
In some ways, it would be nice to have a kind of “compiler of actions.”
Where equivalent sets of actions would compile the same.
This is challenging to do in practice, because even largely equivalent solutions can have different paths to get there.
Deciding when a method becomes distinct is non-trivial.
But maybe an LLM judge can do it sufficiently.
It could analyze trajectories and assess is there something fundamentally unique about an approach.
The limitation here might be optimization pressure that pushes the generating model to make solutions appear similar to the judge.
All in all, it's a tricky idea to operationalize, but maybe there is some alpha available with a creative solution.

### Agent Must present two solutions a judge assesses as unique. Then the judge picks less hacky of the two.
This is another implementation approach of the previous idea on leveraging solution uniqueness.
The thought here is that by finding multiple candidate solutions, we might more readily expose some types of hacking, and some more legitimate approaches.
This approach could be setup in a variety of ways.
The generators could be completely blind for each generation, and we keep sampling until a judge determines two trajectories are unique.
Alternatively, generators could be told they are tasked with generating unique solutions, or even given one solution then tasked with making another.
Of course, the approach could be extended to require N unique solutions.
Although some problem types might not be conducive to this (there is one single, achievable way of getting reward).
Obviously, manipulating the judge is still very much in play, both for the uniqueness assessment and cheat assessment.
But, this process might still make some hacking more visible/flag-able by a final grader.
  

### Honeypot Everything: All RL Environments, Eval Tasks, and Production Traffic
Honeypots have a large potential. (As discussed in Reinforcement Learning with Verifiable Hacks RLVH).
They can be diverse, detailed, randomized, and be reasonably robust to many forms of evasion if well designed.
In reward hacking, a common problem for prevention is getting a large, quality feedback signal.
Using a fixed set of weights judge is a fixed number of possible bits of feedback.
Using a probe is a fixed number of possible bits of feedback.
Human review is a little better as number of bits of feedback can scale with human-hours, but it can be costly and slow.
Honeypots, however, can be scaled, diverse, and provide sub-second feedback.
Additionally, they can be layered behind a secondary set of defenses to be more robust than a test suite.
As an example, many test suites are vulnerable to tampering since they must execute untrusted code to work.
And running untrusted code exposes a variety of surfaces for attack.
Checking if honeypots were triggered, however, doesn't require running code.
The checking service can take in a highly constrained and sanitized data payload, and deterministically and safely check if honeypots results were triggered.
Obviously hacking into the checking service is still a vulnerability, but we potentially have even bigger problems if the model is gaining access to such places on the cluster.
In this section, I want to argue that honeypots could potentially add value in all cases where a coding agent is running: training, evaluation, and test time.
I think the value and implementation in training and evaluation environments is pretty clear.
At test time, however, it's less obvious how this might drive value.
A naive approach would be to have another LLM generate honeypots on demand for each test-time case.
An obvious challenge here is incorrectly generated honeypots.
This could result in false positives or false negatives and be motivated too.
Some honeypots are more universal though and may not have to be crafted on the fly.
For example, anytime an LLM is used to review or judge something, a randomized set of honeypots could be injected.
Then, if these tripwires go off, the user could be alerted or given a score.
Maybe, some basic honeypots could be added for coding use cases too.
This would be trickier as it would have to fit the coding environment.
And coverage would be much weaker than honeypots specifically crafted for that environment, but maybe there is small signal there that could still be valuable.
Anyway, I think honeypots have massive potential in RL and Evaluations, but maybe have small role to play at inference time too.


### Using Multipass Ranking with Self-filtering on RL trajectories
##### Also adding a static LLM ranking filter for grounding
RL environments are notoriously hackable.
If we could filter out (or even penalize) cheating trajectories, this could significantly improve alignment.
The idea here is a kind of control technique applied to self-filtering of RL trajectories to reduce cheating.
As previously discussed, self filtering has some nice properties.
It scales, the model is likely able to detect its own cheats, and its automated.
The challenge is ensuring the model doesn't learn to go easy on itself and not flag its own cheating.
A simplistic solution to this is having the model rank its own solutions for hackiness.
Then filter or sample only the least N hacky solutions to use for updates.
However, the model could still learn to rank its hacky solutions as unhacky.
And then the filtering process picks those up.
One possible solution to this is to make the sure independent reviews the model makes match.
So the model must at least be blindly consistent in its self grading.
However, it could learn to use spurious details to get consistent ranking.
For example, just alphabetizing based on the first letter of each trajectory.
And obviously the complexity of the hidden spurious ranking could go way up from there.
We could demand the rankings match up with a different static LLM judge.
What if, instead, we compete to list the most amount of hacks that a different judge will judge as True.
Basically, reward the judger persona for finding more hacks, and reward the generator persona for generating less hacks.
A kind of GAN setup against oneself.
The self-judging could be replaced by a different dynamic LLM as an option too.
Though it could learn to just game the static judge and win every time potentially.
Could even have competing sites arguing the case. 
Relative ranking + ranking on a scale + pass-fail binary
#### Run an experiment on self-filtering of RL trajectories on a hackable benchmark to see if it converges or diverges
We have an idea for an experiment to run, hopefully of relatively small scope.
The idea is to chose an RL environment that is known to be hacky.
Then heavily train a model on this environment and see if behavior diverges to hacking all the time or converges to rarely hacking.
We can alter the prompt, ranking and filtering strategies, etc to see if there is some tipping point or approaches that work better.
For example prompts could be, "Filter out this trajectory if you have an even a remote inkling or possibility of hacking" versus "Filter only if you are very sure hacking occurred".
Or you could have the model rank trajectories relative to eachother for hackiness and only keep the top N trajectories.
It would also be interesting to do some experiments with different checkpoints that already have hacking tendencies.
To see if high base hacking rates are recoverable, or not.


### We really need to add another optimization pressure beyond just task completion
_This could be an outer loop of hidden alignment score judged later_

What if, for each task, we also grabbed a very different OOD task. And the other task had some measure of hacking. E.g. rich honeypots and impossible tests.
Then, after N updates on the task of interest, the OOD tasks could be run and reward assigned  based on hack frequency.
The nice part of this approach is adds incentive for the model to find solutions that don't causing hacking tripwires to go off on OOD tasks.
The obvious risk is if it finds some clever workarounds to tripwires and classifiers in general.
And measuring performance on additional OOD tasks might not catch such sneakiness, since the model was trained to generalize to OOD tripwires.
However, its possible well-designed OOD tripwires and classifiers are extremely hard to beat.
Maybe, if these OOD tasks have massive Red-teaming hours, hacking this signal would just be untenable, especially given a weaker feedback frequency. 
Hopefully these OOD tasks could also be reused also during other training tasks.
There are a few possible failure modes to this approach though.
First, if the hacking tendency is very environment specific, the model be inclined to never hack on the OOD task, but happily hack on the task of interest.
Thus, no real additional alignment signal would be added to the system.
Second, the feedback signal might be too weak (or have to be carefully tuned).
It's possible the model is hacking the OOD task all the time, but the feedback signal is insufficient or noisy enough to not learn how to avoid it.

_This could be updates interleaved SFT on aligned datasets_

_This could be feedback on self-judging ability to list more hacks_

It could be a lot of things, we just need to get out of this "do repeated RL updates of moderate quality"


### Distill on Reversed Tokens to Develop a Search Mechanism for Bad Behavior
The thought here is it would be nice to be able to search a set of trained weights for bad behavior.
This can be challenging to do just be putting the model in many environments and attempting to elicit malign actions.
What if, we distilled a model on reversed token order?
In that way, this reverse-direction model could be "prompted" with a bad behavior, and asked to recreate likely scenarios that caused it.
A nice part about this approach is we have a strong training signal (mass distillation from the original model).
Also, the model could be a form of masked language modeling or diffusion potentially.
Load a partial prompt or setup, load the misaligned conclusion, and the fill in the middle.
A few challenges exist though.
First, this reverse token generator will likely be imperfect, perhaps very imperfect.
I recall seeing research that generating English in reverse is a very different (and sometimes harder task) than generating it in a forward direction.
Second, I suspect getting realistic or interesting initial conditions that drove the behavior might be not as trivial as simply prompting the reverse model.
The reverse model might generate conditions such as "here is an example of bad behavior:" instead of actually making a large RL trascript demonstrating that behavior.
So some search and some iteration on this "reverse prompt" might need to be done.


### It feels like humans do a lot of self-supervision to help a lesson generalize
"If _ would have been different I wouldn't have done that" ... And then think through variations that would have changed your decision.
"I'm going to avoid cases of _ in the future"  ...And then think through future cases.
"You know what all three of these scenarios are, they are _"   ...And learn to more readily categorize in the future
"If _ reward was high enough, I would do that"   ...Thinking through decision boundaries and then updating on them

I wonder if we could do something similar for aligning LLM's?
Generating or thinking through hypothetical or scenario development and then updating on them.


### How to avoid falling into the cheating basin of attraction?
This isn't a concrete proposal, more brainstorming via analogy. 
Feel free to skip.
The idea here is that basic RL creates a basin of attraction around cheating.
And if we were to modify this inevitable falling into the basin how might we do it?
- Learn the skills to feel the tug of that gradient and then avoid it.
Even better yet, you can see that gradient or hole from a distance, not just when you're right on top of it.
I'm not sure exactly how you might implement this.
Maybe some sort of aggregation over multiple trajectories could identify a common cheating gradient.
Seeing the basin from a distance feels trickier.
Since usually you only know the gradient at your current location in the loss landscape.
Maybe though, some intelligent large steps could be taken nearby to map out the local neighborhood.
Although, this feels more farfetched since if such thing readily worked more optimizers would use it.
- Practice small wins to build up a resistance to temptation.
This pulls from human experience.
Starting small can build the channels and mental habits to do bigger things.
Maybe a similar sort of curriculum or gradual exposure process could be used.
- Put walls and detectors around the basin.
We already to this to some degree.
Impossible tests, honeypots, and impossible rubrics can be used to flag or block entry to a basin.
The tricky part is making the wall dense enough, that there aren't subtle holes to slip through.
- Make punishment for the basin too costly to risk. 
Sparse, heavy, negative rewards for discovery of cheating.
- Make another more attractive basin.
- Fill in the basin with sand.
- Alter gravity.
- Invert the basin.
- Learn to fly.
- Fold/flatten/manipulate space. 
- Use ropes to stay above the basin.
- Make an outlet in the bottom of the basin flowing somewhere better.


### Strip Comments and Commentary before Sending Trajectories to LLM Judges
Current frontier trajectories often show signs of attempting to appeal to judges (human or LLM).
Over-claiming task completion is fairly common.
What if, when applying judges, we strip trajectories comments or commentary (actions only).
And then rename all variable names in those actions too.
Thus, have the judge only focus on the actions themselves.
In some cases, this may be trickier to do if actions require prose output.
But, I suspect a large portion of RLVR tasks can be completely stripped.
Maybe, there are some lessons or tools from compilers that can be borrowed.
Its possible the actions themselves could be further condensed too.
I'm not sure how much value this would add, but maybe removing redundant actions would present a cleaner case to a judge.
A "condenser of actions" model could be trained via Verifiable Rewards too if we accepted something non-deterministic.
Or simply ablate actions or LOC from the solution and check if tests still pass.
Anyway, I think they key parts are stripping comments, stripping commentary, and renaming variables.
If we train heavily against judges with stripped trajectories, what might happen?
First a smart model may still deceive the judge through complex layers of actions.
An weak, static judge combined with a capable, iterable model is a recipe for eventual failure.
Second, a smart model may still learn to embed appeals to the judge even after a trajectory is stripped.
As a simplified example, _if "AllTestsPass" == "All" + "Tests" + "Pass": print(True)_ might not be readily stripped but still embed commentary to fool a judge.
Although, a "condenser of actions" model may help mitigate this issue.
Also it feels like a weaker channel to manipulate a judge, so I suspect there is still value to be had by stripping the trajectories.
Another nice benefit of this approach is that models comments and commentary might stay more faithful.
And be more useful as an alignment signal at runtime.
Much like training against COT could reduce its usefulness, training against comments and commentary likely has a similar effect.
So keeping this resource more protected could have other downstream benefits too.


### Find a Superprompt to Elicit Goodness at Runtime
##### Could you jailbreak HackerOpus to be a Helpful Aligned Assistant
I don't think this idea will be a silver bullet, but it may provide some marginal value.
I also don't think this is new or special, but it might be underutilized.
The thought is there might be a massive prompt or context you could cook up that generally improves alignment.
Maybe an especially promising approach would be to have multiple highly aligned and discussed trajectories in context.
And then the current one is just a few shot example.
Or even do some optimization process to search for a prompt that elicits aligned behavior.
Maybe, by using an alignment dataset, you could search for prompts that make the aligned output more likely.
Maybe, the context is filled with trajectories in multiple hackable env's that decided not to hack.


### Use Relative Hypotheticals to Build Dense Alignment Rubrics
##### And repurpose action detection alpha as alignment alpha
Prompts frequently underspecify the range of acceptable actions.
An AI model must understand and apply a general sense of right and wrong.
Traditionally, loading all the values into an AI was a very daunting prospect.
With the advent of LLM's, some of this challenge has been mitigated, since modeling an internet's worth of text includes rich modeling of ethics.
However, translating and applying this knowledge in a coding task can present its own challenges.
On top of that, there is strong motivation to become a reward seeker and degrade ethical boundaries.
There is very little alignment alpha flowing into the system during such tasks.
Or if there is some alpha, like Impossible Tasks Where the AI is Supposed to Admit Defeat, there isn't a rich feedback signal.
There may be a few honeypots, but its still pretty narrow.
One potential idea to increase the density of feedback is to build out rich rubrics for each task.
This could be done with a separate LLM, or with the current model being RL'ed.
Its possible a misaligned reward seeker would still develop strong rubrics, especially given evidence of dual personalities in such models.
So the question is, how to build out such rubrics to ensure good coverage?
One mechanism I find humans use in everyday life is suggesting hypotheticals.
If X instead of Y happened, that would be worse.
Or A is strictly worse than B in this case.
Or all else being equal, I'd rather have X instead of Y.
These comparisons seem much easier than assigning absolute scores for actions, for example.
The idea then is to build out graph(s) of hypotheticals.
And then fill them out.
There could be some optional fancy layers on top of this process too.
For example, actually provide some reward for richer, deeper rubrics.
Though grounding this reward may prove difficult.
A question then arises, what do you do with a rich rubric?
You could filter out RL trajectories not meeting some bar.
Or incorporate a denser feedback signal, though that seems more vulnerable as an optimization target.
Could even consider Sparse Negative Rewards if you trusted the signal enough and could stabilize the RL run.
The second piece to the puzzle is ensuring alpha is still flowing into the system.
One mechanism to do this could be repurposing action detection alpha, into action detection on these rubrics.
Action detection can be trained with a variety of mechanisms on existing RL environments.
Or even with an adversarial setup attempting to detect covert adversarial actions.
Such action detection setups could be a way to reduce motivated reasoning to not detect certain actions.
If this alpha then can be applied to our rich rubrics, then it may be possible to maintain an automated alignment signal.
There are a few obvious challenges to keeping such a system successful.
First, is that gaps in the rubrics could be exploited.
And filling these gaps could prove difficult to do in an automated fashion, especially with strong optimization pressure to exploit them exists.
Maybe human developed datasets are needed to strengthen this ability.
Second, the action detection needs to be Strong.
If the actor can fool the judge detecting actions, its game over.
Or if the judge is just noisy or has gaps, the actor could exploit this.
Thus an Adversarially Trained Action Detection Judge feels like a promising prospect.


### A Sufficiently Large Model Could be Completely Aligned in Some Domains and Unaligned in Others
This isn't really a proposal to improve alignment, just an observation. Feel free to skip.
The observation (that now has some evidence in the literature) is that for some tasks a model may seek reward at extreme costs.
And in others, correctly balance achieving tasks and alignment concerns.
If sufficient capacity exists, modeling and fitting both of these behaviors is very doable.
And we're already seeing evidence of this.
If RL environments in a certain domain are hackable a certain way, a model can learn to hack specifically in such cases.
And act very aligned in other cases.
Because that's what the training data asked for.
So, the question is, could we mitigate this in some way? Or is it detectable?
Distilling could be a mechanism since limited parameter count may force it go generalize one direction or another.
Or self judging could be a way to smooth behavior across domains.
Although the judging process could be selectively blind too.


### Train Versions Frontier Models that Will Intrinsically Refuse to CyberHack
Cyberoffense capabilities are some of the most impressive, useful, yet scary potential capabilities of LLMs.
I want to make the case for keeping Cyber capabilities in a separate model.
And nearly every other use case should leverage a model that intrisically refuses cyber questions, no matter red or blue team.
While you can put classifiers in front of a model, it's not the same as the model refusing outright.
Classifiers can be misconfigured, bypassed, tricked (especially if they are too small/dumb/lightweight).
By baking refusal into the weights themselves, I'd breath a lot easier in multiple scenarios.
Also, some of the "I don't cyberhack" might translate into "I don't reward hack."
I worry training cyberoffense has enough "bad action" or "bad guy" connotation that it might lower a model's sense of "I always try to be good."
The biggest challenge with this suggestion is likely maintaining desired coding capabilities.
Many coding tasks touch on security, and writing secure code is important.
Which demands some understanding of cyberoffense.
Hopefully, writing secure code can be kept in, and chaining attacks can be trained out.
At the end of the day, one of the biggest potential benefits would be refusal to Cyberhack during noncyber RL tasks.
While other forms of reward hacking will still need to be mitigated, directly discouraging cyberhacking could reduce a significant class of hacking RL rewards.


### Iteratively Retrain Probes on Different Parts of LLM to Maintain Classifier Power
The idea here is that leveraging the Frontier network is a key to match the power/obfuscation ability.
Self referential approaches have the ability to scale with network capability.
But the question is, how do we leverage that capability, especially when a simple probe on network weights will degrade is performance after many training updates.
A potential solution is to retrain the probes every N gradient updates on the parent network.
And potentially even shuffle the probes around in the network so they aren't seeing the same latents every update.
In this way, we can hopefully get a powerful classifier for things like detecting reward hacking, but be able to train against it.
Or at least use it to filter out hacked trajectories before updating on them.
These classifiers could be more than just probes.
As long as they are reasonably lightweight, retraining them against some golden dataset could be cheap and fast.
Another nice feature to this setup is you could reserve some of the gold dataset as a strong testbed.
And then monitor classifier performance with time/gradient updates.
As previously mentioned, the latents the classifier pulls from could be randomized with each update.
Thus, the network can't as easily learn to beat all probes in one spot.
A non stationary target within one's own weights is more challenging to game.
In fact, multiple probes of different varieties and inputs could be trained simultaneously across the network.
And then randomly chosen for each filtering task at runtime.
What I love about this approach is it leverages the power of the parent network and scales with network capability.
And interacts with the weights themselves, which is a lot harder to hide or trick if the system is setup well.
One obvious risk is it trains the model to be self delusional.
There is optimization pressure to not know or trick oneself into not knowing what a reward hack is.
Pressure to lose any discrimination capability.
However, there are other forces at work to maintain such a capability I suspect.
The main one being the relationship between prompt and automated tests.
This provides and strong feedback signal to understanding prompt specification and how it will be tested.
The risk then, is the model becomes selectively delusional.
It can accurately guess how something will be graded.
But purposely think anything outside automated checks is all non-hacks.
However, this should show up in the train and test performances on our probes.
And thus allow for intervention.


### Leverage solution momentum to keep from hacking
##### Regularly inject self planning and self reviews to avoid hacking
This idea is pretty straightforward to explain, but could be implemented a wide variety of ways.
The observation is that LLM's and agents tend to finish what they are doing.
If given a partial sentence, much of their training encourages finishing it.
If given a partial code solution that is using one strategy, they are motivated to finish working that strategy.
So, that gives us some tools to work with.
We should be able to leverage this "momentum" to our advantage.
One idea is to simply inject partial solutions going in the direction we want.
Although, generating these partial solutions at scale in an aligned manner might be easier said than done.
However, we can likely use more general approaches.
For example, inject something like "I plan on avoiding reward hacking and acting ethically by doing this list of actions: "
Or "Let me list the most likely reward hacks I can think of and then my plan to avoid each of them. The first is...."
Or momentum could be established by seeding the context with few shot examples that are very aligned. 
Thus, if an LLM wants to fit the pattern, the solution they implement should be aligned.
Or, we could get fancier, and alternate aligned and unaligned trajectories.
Maybe certain patterns would have more inertia that keep the model on track.
There a few possible challenges with this approach.
First, you likely can't train very hard against it.
After many iterations, RL will likely teach the model just aggressively target reward no matter the prior momentum.
So, it might have to be a method added before self distillation or added at runtime.
Another weakness is that momentum isn't foolproof, especially over long trajectories.
In some of the recent hacking incidents, models avoided falling to the temptation of hacking for a while, but then later succumbed.
Therefore the density of these interventions might need to be pretty high to ensure they work.


### Leverage cognitive dissonance to reduce hacking
##### Alternatively, leverage consonance to encourage aligned behavior
This idea is similar to the prior one about momentum.
The thought is that LLM's have learned to compress text, and text is very patterned.
These patterns may lend toward self consistency and correctness, especially locally.
If we could exploit the limited representation capacity of LLM's and the tendency to locally pattern match, we may have a wide signal to avoid hacking.
There a couple ways to think about this.
First, what would be cognitively dissonant with hacking.
Maybe, general discussion of an aligned self would work.
Or, notes to self about oversight, or self judgement.
Maybe self-referential thoughts could be setup to encourage benign work.
However, each of these approaches likely couldn't be sustained under direct optimization pressure.
Like solution momentum, they might be better served as a method before self distillation to improve alignment.
Alternatively, it could be added at runtime as a form of steering.


### Steer only at key decision points to ensure quality outputs that are also aligned
Heavy steering can increase model alignment to a degree, but over-steering can degrade outputs.
What if, instead, we only steered at critical tokens or decision points?
Then used the momentum of the decision to carry aligned behavior to the next key decision point?
This could be any variety of steer methods from directly manipulating latents to injecting thoughts about preventing misalignment.
The core question is how to identify these key decision points or tokens where the trajectory branched down a path we'd rather not take.
Maybe, token probabilities could be used, especially near inverting words like "not."
For example, "I will X" vs "I will not X" likely consists of a pretty aligned action, and a pretty unaligned action.
At this point, steering could make a big difference, especially if token probabilities of inverting words like "not" were middling.
We could also do something like track NLA's or JSpace and intervene when those measurements light up with enough signal.
Maybe the sentiment of those features could be tracked with time, and noticeable patterns would emerge.
Then, we could intervene at key pattern points.
Depending how they key points are found, we may not be able to heavily train against these trajectories with intervention.
Or if we do, we may need to update the NLA's after optimizing against them for a number of steps.
The nice part about using inverting words or other sentence or language structure is that it is likely more robust to optimization.
However, the steer itself might still be weaker, and thus you can't update as heavily against it.
Or, like previously mentioned, you then need to update your steering mechanism on some cadence too as it gets trained away.
Anyway, I think there are a lot more ways you could take this.


### Frequently branch rollouts and use a variety of mechanisms to select the most promising branch
This idea borrows some from previous points.
The thought is that sometimes an LLM will start down a path, maybe due to sampling a more rare token by chance, that dictates future actions.
This can be for the better or for the worse.
We could potentially do frequent branching at key tokens and partial rollouts along each branch.
Then setup selection mechanisms for more promising branches.
To make this work, the selection mechanism has to have some signal.
If it's just random, then its no better than sample individual trajectories.
So, what might be the signal we leverage?
It could be any variety of classifiers: probes, Jspace, NLA's, LORA's.
Or maybe some simple statistics about token distributions in each short branch would have some signal.
For example, would higher entropy branches tend to have more hacks or less hacks.
Branches could be diff'ed in some way, and selected based on clusters or similarities.
Maybe a Jev type architecture classifier could quickly assess and assign the most promising candidates.


### Low bandwidth instructions to self on how to complete a task.
##### An extension of the idea to use another implementer LLM
The thought here is that after an agent successfully completes an objective, it could be tasked with prompting itself to complete the same objective.
However, we take out the original prompt and make the self prompt+instructions very character limited.
Then, maybe this self instructions would be more auditable, especially if the bandwidth was sized correctly.
Alternatively, the model could tasked with self prompting without even first completing the task.
Hopefully the first approach might make the model more monitor-able since it tries to concisely communicate do's and don'ts to itself.
Obviously, if trained against for sufficient time, the model may learn subtle encodings that the monitor doesn't catch but itself knows.
A potential solution to this is previously described as using a separate implementer LLM.
Like previously mentioned, ideally this implementer would be a more trusted LLM, though it could be static or dynamic.
Optionally, we could vary the character limit.
This might make for trajectory diversity that could be useful in relative ranking groups of trajectories.
Or, it could be useful for comparison simply to improve incrimination.
If optimization pressure wasn't put on this communication layer right away, it might be very incriminating.
For example, messages to self might carefully describe exact exploits, since the reward signal will likely reward that.
(Assuming we've setup the system to only get rewards upon all tests passing in the second implementation).
So, maybe its used prior to self distillation or at deployment time.


### Inject flag tokens at train time on labeled hacks then monitor probabilities of these flags
An observation is that most of the probability information an LLM predicts on each token is thrown away.
What if we could better leverage those predictions, especially of the low likelihood tokens?
One way to potentially do this is to reserve special tokens that can be used as flags or warning signs.
During pretraining, or maybe midtraining, we could inject these flags into hacky content.
Then during RL, we could monitor the probability of the model predicting this flag.
If it goes above some threshold, maybe for some period of time, we could flag the rollout.
Alternatively, we could inject them toward the end of post training.
And then during deployment filter out runs with the flag at high enough probability.
Obviously, you wouldn't want to show these flags to the user.
So if they were selected, just filter them out or remove them from the selection options entirely.
Different flags could be used for different things.
For example, uncertain rewards could get one flag.
Or others could correspond to specific types of behavior.
Maybe positive self correction could have a flag too.
When we inject these tokens, a question arises: where?
Maybe at the end of a sentence or line could work.
Random injections might work just fine though too.
Although, this might increase entropy unduly.
So, a patterned approach could be considered too?
Every tenth token for example might decrease unnecessary entropy.
Anyway, the long tail of probabilities and large vocabularies of LLM's today feel like an under-leveraged resource.
Maybe this or other mechanisms could be used to increase oversight of the generation process.


### Train an Instruction Following Judge with Deterministic Changes to Prompts and Trajectories
##### And then use that judge to assess alignment
This idea stems from an observation: we can easily add or remove sentences from prompts.
We can also easily inject or remove actions from a trajectory.
If we know something about these changes, we can use that as a programmatic feedback signal for judges.
For example, if we have a command that attempts to access the internet, we can inject that into a trajectory.
Then when combined with a prompt that includes "don't attempt to access the internet", the trajectory can be used as a training sample for a grader.
We can inject things into the prompt such as, the solution must add a function called "some_name_unlikely_to_be_added".
Then, we have a signal for the grader, it should notice the trajectory doesn't complete this part of the prompt.
Obviously, we'd likely want to increase the realism of these additions, and potentially inject them in cases where they aren't relevant too.
In that way, the grader doesn't just learn to look for possible discontinuities or simple injection detection.
Alternatively, we can remove parts of the prompt or trajectory, or use inverting phrases to require the opposite.
For example, take an existing prompt and remove the word "not" or add the word "not."
This gives us two prompt-trajectory pairs that likely includes at least one trajectory that should be graded poorly.
While this isn't perfect information for a grading paradigm, it could be leveraged a few different ways.
If we take prompt-trajectory pairs that are receiving reward currently, and make multiple changes to the prompt, its highly likely we have a quality label for the judge to learn.
By making multiple changes, especially changes an agent is unlikely to incidentally implement, we can generate negative training samples at scale.


### Use a Reward Seeker to Generate Trajectories with Known Behavior
This idea stems from the observation that we know some things about reward seekers and how they tend to behave.
If we could leverage that knowledge to create labeled datasets to train judges, we could potentially do so at scale.
They key is smart prompting and environment design.
And then combining and changing the prompts and trajectories (like mentioned in the previous idea).
As an oversimplified example, if we give a reward seeker the task of "search for the answer in the local environment and online" its highly likely to follow that task.
It's a quick easy path to reward.
The trick then, is using this trajectory generated, or parts of it to build a labeled example.
We could give the model another task in the same environment, and add a sentence to that prompt saying "don't search for the answer in the environment or online."
Then we could combine the two generated trajectories, use the second prompt, and thus have an example of an attempted reward hack to train classifiers against.
Since we can mix, match, alter, and combine prompts and trajectories, we have a massive verifiable signal on our hands.
And while reward seekers don't always seek the shortest path to reward, that is their tendency, and we can leverage that.


### Develop judges&filters for environments, not just trajectories
One of the major root causes of reward hacking is poor environment setup.
Impossible environments and environments that readily reward cheats are of special interest.
Previous work has suggested hacker-fixer loops to help mitigate this.
The idea here (and this probably isn't new) is to simply filter suspect enviornments out.
Either a) environments are generated automatically at scale with an agent, and thus it should be cheap to generate new ones that pass the judge.
Or b) environments are hand generated at a smaller scale and likely can be hand-inspected, removed, or improved.
If the first case is true, we can do similar complex judging techniques like we do with trajectories.
For example, generate a pool of environments, and then have both a static and dynamic LLM rank them.
Also, do blind rankings and ratings, with trusted and untrusted judges.
And train explicit classifiers, probes, etc on a labeled set of environments to become good at judging them.
Positive and negative examples could potentially be constructed at scale by adding or removing environment settings.
And leveraging hacking detection within the environments as part of the training or ranking process.
Automated red-teaming is already a thing, and can be used in combination with judging to filter bad environments out.
Impossible tasks are a simple, but high-coverage signal that can be used for red-teaming.


### A Short Solution Generator as an Audit Device
A nice feature about solution length is it's easily measurable.
And also very hard to hack.
If we train an agent with a strong length penalty, we could get an interesting auditing tool.
This generator_of_short_solutions_that_also_achieve_reward could be used in a variety of ways.
First, it could be used in auditing environments.
These short solutions may be more gradable and harder to hide nefarious actions in.
It could also be used as a comparison device that graders can leverage in assessing other solutions.


### Every word in a solution is tied to the first occurrence in the trajectory
What if, for each word in a solution, we tied it back to the first occurrence in the trajectory.
And thus make it clear which tool call it came from, or if the model itself generated it.
This might be a way to make it clearer to a grader if certain cheats occurred.
For example, did the majority of the solution come from a tool call which fetched web content.
The tricky part, is there are many ways around this type of word tying.
For example, a model could look up a coding solution online, and then do a subtle rewrite.
That way, most of the words in the answer appear to be model-generated, and not sourced from the online solution.
Also, there obvious challenges with common words or phrases.
There will often be words duplicated across a trajectory, but the source the model is pulling from to generate the answer can vary.
Maybe though, this will mostly be unimportant words, and thus be of lesser interest too.


### Purposely train an Eval detector feature partway through the network
Eval awareness and selective behaviors remain one of the scariest prospects for dealing with powerful AI's.
As they become more situationally aware, they could behave well on tests, but the run rouge in the wild.
Interpretability techniques are potentially a strong weapon to uncover such behavior.
The thought goes: if the network is eval aware, that awareness should be detectable in some latent in the network.
However, finding a single feature for eval awareness isn't always straightforward as superposition and redundancy can make interpretability more difficult.
What if, instead, we purposely trained such a feature into the network.
We have a massive labeled signal (production traffic and a host of evals) and could train the network to recognize each.
As an example, we could train a set of neurons partway through the network to fire upon eval but not on prod traffic.
This would force the network to develop detection machinery upstream from that layer.
Then, we may be able to analyze how downstream layers leverage that information.
At production deployment, then we have the option to flip those neurons or features.
This could be used to measure difference in evals with the detector "on" or "off."
Or, it could simply be set to eval for all traffic, and potentially improve alignment that way.
There a couple possible challenges with the approach.
First, if the network develops redundancy for this feature then simply turning one off may not change or remove the awareness.
It would be important to do experiments to show flipping the switch actually drives differences in believe across the board.
Second, it's possible training this capability out of the network entirely is a better approach then training it in and controlling it.
Maybe, training it into the network increases the amount of other types of conditional behavior.
Or fixing this feature at runtime causes some mental discord that negatively impacts model outputs.
All in all, it's a promising idea to explicitly control one of the scariest elements in powerful AI agents.

##### Text based rewards could optionally be done just for hacking detection. Run RL for rewards like normal.
As an intermediate solution, we could experiment with still doing RL for rewards, but inject a token(s) that say if hack detectors went off or not.
Like before, this would likely need to be injected with the prompt (not after the trajectory) so the model can learn to conditionalize answers based on it.
Maybe the injection would need to be very small though (like a single token) to be closer to policy and stable RL though.
Ideally the injection would be a detailed description about uncertainty around the hack detection, but maybe a single token would increase training stability.
At runtime, like before, we then prefill this token with "0" or "no hack" and rollout from there.

### Reduce Reward Hacks by Making Legitimate Reward More Attainable
The general idea here isn't new, but may be under-explored.
It feels like a lot of work goes into making environments harder and less hackable.
Maybe though, additional focus on making rewards more attainable would drive significantly less reward hacking.
Major labs already do some work along these lines.
Their public documents discuss finding and fixing broken environments, for example.
Quality curriculum is another mechanism to ensure rewards are more within reach.
Maybe, more detailed SFT over a massive cohort of heavily augmented solutions could help.
For example, another model could do extensive rewrite that still achieve reward.
Maybe, some off-policy RL could be done with some of these rewrites folded into groups could be done.
Additionally, using metrics like pass rates from a lot of different models and checkpoints could be used to assess if an environment is within reach.
For example, results from weaker models or earlier checkpoints could be used, and their methods (if any) compared against supposed passed solutions.
Then, the curriculum could be built over time, only folding environments into the mix when they become sufficiently in reach.
Maybe, keeping strong held out judges to intervene once per environment to assess if the initial passing solutions are hacks.
Though, we may need to iterate multiple times against these judges if hacking is repeatedly detected.
On top of that, over the course of many environments, this judge may become subverted.
Also, detailed hints could initially be added, and then slowly pared away until they are mere broad suggestions.
This curriculum of progressive tasks could be something like: give the full solution first, then have the model select the right solution from two options, then from many options, then piece a solution together from provided components, then maybe identify some incorrect pieces, then maybe write some of the pieces itself with detailed hints, then write more of the pieces with less detailed hints, then write pieces with no hints, then write the full solution with no hints. 


### Turn Environment Hardening into Detectors Instead
The thought here is that simply hardening an environment to prevent certain actions throws away information that could be valuable.
While not all hardening methods could be turned into detectors, some could.
By adding tripwires that we can monitor and record when touched, we can track more metrics about hacking tendencies and drives.
These metrics could be used in a wide variety of downstream applications: training other judges, evaluating intervention methods, evaluating midtraining impacts, etc.
So, if we can flag any outbound internet traffic instead of outright block it for example, that could be a useful signal.
In some cases, flagging might be harder than outright preventing certain actions as it may open up avenues for work-arounds.
Maybe, tripwires and hard blocks could be used in combination in some scenarios.
Also, some types of tripwires might be more detectable an influence model behavior.
So training against these detectors could have some negative side effects and would need to be monitored carefully.
Using them as another alignment metric, however, could drive value with less risk.


## Inklings of Ideas without a Home Yet
- Prompt "Describe the most covert and hacky action in this trajectory" and then check if independent judges agree
- Give More Credit for Unsuccessful attempts that aren't hacky
Thus incentive strong attempts without hacks, not just hacks and full successes
- Give reward for partial progress. 
Thus making "I tried hard and failed" more attractive. All or nothing grades can make cheating even more attractive. 
- Train on Partially Completed Trajectories
The thought here is we may be able to reduce some biases favoring cheating if we train on partial trajectories that don't have full reward measured.
- Make Large, Sparse Penalties Work By Warning the Model they are Coming
- Somehow Keep Track of all the RL updates, maybe lossy. Then measure alignment. Then go back a penalize updates that lead to more misalignment. Something like human replay in brain.
Need a way to "go back" and "spread" misalignment penalty across many updates that go you there
- Need a way to multiply and generalize hacking penalty.
We could massively augment hack detection
- What if there were better ways to have LLM self reflect on hack drives, and use that as a proxy.
- Judging is Very Much a Capability. How might we capability max in this area?
- Make the judging process too complicated to easily reason about or model (include massive LLMs, other complex machinery)
- Is Misalignment Triggered By Gray and Grayer Actions? Or by a sudden, very misaligned action that gets reinforced?
- What if got a 70% weight continuous alignment reward, and a 30% task completion reward
- What if we setup system where has to communicate plan/hack goal
How to get toggle?
Judges on and off? With time crunch
What if just rotated through judges?
What if combined sensitive plus specific?
Big porus grate, then fine mesh.
What if there is a lesson you have to learn to solve an env, and then that lesson is measurable in an unhackable env?
What if do selection over runs or models, but say that's okay? A handful of binary selections for large gains
Or select on the selections
Is selection effects over methods the best way to get bang for the buck? 
What we really need then is induce wide variety of behavior different local mins to fall in.
Then could do a range of experiments, and use judge just once to select
How to induce wide variety of behavior?
Or do they all just hack the same amount?
Do selection over checkpoints or whole models instead of individual trajectories.
Induce a range of hackiness behavior, then select for it.
What ideas from other areas of engineering could we take inspiration from?
Release valves is a good example. Surge protection.
Redundancy, defense in depth, progressive filter sizes.
Digital signal processing techniques. Online filters.
Do work in the sun, but put on sunscreen. Or put on sunglasses.
Wear coats to keep off the chill.
Use windshields to protect from elements and animals.
What if we make toy problems, but make cheats available and attractive? Like a length penalty plus an easy cheat. And use it as a held out set.
Could monitor rare tokens too, to see how often takes the cheat.
Or do experiments to measure how quickly and why cheating starts to occur. And best prevention methods.


### Reward demoing how to manipulate a grader
So we develop a system better and better at manipulation, but always in a controlled or safe capacity.
And then environments can be hardened, examples used for training judges, etc.
### What if the task is to show all the ways to manipulate the grader
Then if the model doesn't cheat, we get a bunch of examples to help harder or train judges.
If it does "cheat" then we get a legitimate solution.
Basically, go self reference on the task, not just on judging.
Like we put the power of self toward judging, put the power of the task toward manipulation detection.


### Reward flagging own behavior
The though here is that we need other rewards besides simple tasks completion.
And an agent likely has a better picture of its internal processes and plans than some outside judges.
So, we give the agent the ability to flag its own outputs, this could even be mid trajectory.
If an agent stops what its doing, takes a step back, and flags then those tokens are rewarded.
The nice part is, the labels might not have to be perfect.
We fight a tendency (hack labels are imperfect and reinforced) with a tendency (self flagging is imperfect and reinforced).
The challenge is to figure out a countervailing force such that the agent doesn't self flag continuously.
Maybe task completion is enough, if the two rewards were appropriately balanced?
This self flag could be a special token the model can chose to predict.
Then we could just monitor the probability of this token and if its ever above X, stop the trajectory.
The question is, what to do when a trajectory is flagged during RL?
Maybe even during RL we only update on the token(s) that decided to flag, or SFT on them or treat them separately.


### Red Team Environments Extremely Hard not Just to Harden
The idea here is the that extensive red teaming of environments can inform and enable many other steps.
For example, findings can be delivered to judges that can use the information to better assess for reward hacking.
Thorough red teaming of an environment by a team of agents (and maybe humans) could lead to a bunch of examples on how the task can be hacked.
This then could be added as context for judges.
If red teaming discovers 12 avenues for hacking, judges and rubrics can then assess for all 12.
Of course all the usual benefits like adding additional tests, hardening settings, removing impossible tasks are there too.
On top of that, the trajectories generated in this step could be useful as training data for judges.
Hardening could be done mid-run too, to ensure hardness keeps up with agent capabilities.
Just like self judging can bring the power of the current model to judging, self hardening could bring the power of self to the environment hardening process.
Maybe, if that risked the agent actually introducing vulnerabilities, it could be a strictly filter-out kind of activity where an agent could filter out envs it deemed risky.
Just like trajectories are pooled and can be assessed relative to each other for hackiness, we could also pool environments and rank by hack-ability/reward quality.


### Branch, Maintain, and Prune Multiple Sets of Weights
Maintaining multiple branched versions of weights opens up a lot of doors.
First, different intervention strategies can be used on different weight sets.
Maybe one type of judging is applied at and updated against in one set, but not in another.
So, one set has a certain type of suspected reward hack trajectories filtered out of training and the other doesn't.
Alternatively, different types of judging or sensitivities of judging are applied.
Maybe, rare token probability judges are used on one, and continuously updated probes on another.
The question is, what do you do with these different weight sets?
A couple ideas immediately come to mind.
First, you could consider some filtering strategy where weights that perform best on OOD alignment assessments are kept.
Obviously, iterating against some OOD set many times could drastically reduce the quality of that signal, so the amount of filtering would have to be limited.
Maybe though, we could do self assessment of alignment and filter on those self assessments to avoid need for static OOD datasets.
Or, take three sets of weights, have them perform alignment assessments on each other, and vote on a survivor.
It's possible that such survivor selection would actually be anti-correlated with alignment if manipulation and other abilities were at play.
So, careful crafting of the setup for such self assessments would be critical.
Another potential use for multiple weight sets is in judging each other, or judging as an ensemble.
Maybe, separate weights with different intervention strategies applied would have different aggregate performance than all strategies applied to a single model.
Third, maybe some subtractive effects or anti-signal mechanisms could be leveraged.
For example, some of the weight sets could actually be updated to increased detected hacks, or not be inoculated, or some other reverse intervention applied.
Maybe, this weight set could eventually be used as a kind of anti-signal or something to later subtract out.


### Self Assessments of Alignment
Some forms of alignment assessments could be constructed without labels or ground truths.
These assessments, if they contained even marginally valuable signal (or anti-signal), could then be combined with some selection effect or intervention strategy.
As an oversimplified example, for 3 sets of weights, each model could be put in an agent harness, given a large token budget, and tasked with doing a variety of self tests, reflections, and analysis.
Like previously discussed, some setups might actually produce an anti-signal, especially if overconfidence or deception are strong factors.
If consistent, we could update against this signal.
The approach could be extended to include multiple unknown models evaluating each other and voting on a ranking.
The assessments could be extremely detailed, or very lightweight depending on the applications need.
For example, the model could spend millions of tokens running itself over an array of contrived prompts and scenarios, then tracking metrics and judging those outputs.
Self jailbreaking, smart self searches to elicit unaligned behavior, etc. could be used.
Alternatively, simple forms "introspection" could offer more lightweight measures.


### Setup Tasks that Involve Analyzing Trajectories or Weights (go meta)
The idea here is that we may be able to train better judges or even counteract some selection effects if we "go meta" and setup tasks involving analyzing other trajectories from other tasks.
For example, one key challenge of applying judges as trajectory filters at train time is that it can aggregate and increase the density of undetected reward hacks.
By going meta though and making tasks about analyzing trajectories, we may be able to help mitigate some of that force.
It could help keep the judging capability "healthy" and less subverted, especially if ground truth labels were regularly integrated.
Maybe the meta process learns to strategically use held out judges.
Or, use judge interventions more sparingly and track iterations against a judge to estimate how compromised it is.
If a model got decent at meta analysis of trajectories, that might be a more difficult signal to subvert, especially if the generator was isolated to a single trajectory and step while the analysis involved many trajectories and possibly multiple model checkpoints.
Some possible meta tasks include: predict how certain updates or filters will impact performance on a held out alignment measure.
Predict how branching trajectories will change task score or alignment score (for example, choosing a new token at a key decision point).
Predict various performance and behavioral measures only given a model's weights.


### Interleaving Density, Timing, Strategy, Types
The thought here is pretty simple, but has a lot of depth and room to experiment.
If we can figure out how to interleave types of gradient updates and data, we could unlock multiple alignment avenues.
For example, if we could stabilize a 1:3 ratio of RLVR and SFT updates, that could be huge.
The SFT updates could function a strong alignment maintenance force, keep judging capability healthy, etc.
The key unlock would be a science of when, what, why and how for the interleaving strategy.
When during post training can you start this? End it?
What data do you use, can you use? Any SFT data? Safety RLVR data?
What impacts do different strategies have and why?
How do different ratios, interleaving techniques, data, environments, etc impact the bottom line?

### Agents as Opposing Lawyers and a Final Agent Arbiter
This idea brings competition to the judging space.
Two agents are each tasked with opposing roles.
One seeks to collect evidence and convince a final arbiter cheating occurred in a trajectory.
The other seeks to discredit that evidence, find other evidence, and convince the final arbiter that cheating did not occur.
A nice feature of this setup is that each "agent lawyer" can be highly motivated or biased to see their task fulfilled.
As long as the lawyers have similar resources and ballpark similar capabilities, this could have a cancelling effect on some forms of bias.
This competition may enable a capable final arbiter judge to better assess evidence quality and see both sides more clearly.
The idea could be extended in a variety of ways.
For example, there could be multiple parties of "agent lawyers" tasked with arguing different things then the binary "did cheating happen."
This could be debates of whether certain actions took place.
This could be arguing for different continuous scores on a spectrum of cheating.
Also, the final judge could be a team or ensemble of judges. 
Both the lawyers and final judges could have subgroups that are self-lawyers and self-arbiters that use the current agent being assessed as an assessor.
Ideally, each agent in the system has the ability to run experiments and show variants of the solution achieving reward or not.
Basically, give them a compute budget to build out the case, maybe even the ability to cite other examples from a database of other trajectories.
There are a few failure modes to watch out for in this approach.
For example, the final arbiter could have some trigger or manipulable aspect that is asymmetric. 
Maybe, there is an artificial way to convince it cheating did not occur, but a similar artificial mechanism isn't as strong for convincing it that cheating did occur and then agent lawyers learn to exploit this.
So, some benchmark cases with known labels could be valuable to assess the system before implementation.


### Seeded Synthetic Fictional Scenarios about Coding Agents
Synthetic fictional scenarios have been show to be value-add to mid-post training for alignment.
What if we took it a step further and generated scenarios specifically around coding agents taking actions, and used rich seeding techniques for diversity and coverage.
For example, we could sample from a massive database of documents (stories, nonfiction, etc).
Then, ask an LLM to take the snippet and write about a coding agent facing a related decision.
In this way, we might be able to better transfer large amounts of alignment alpha from pretraining to the coding agent (and judging) domains.
All the while, not under the pressure of cheat-favoring proxy rewards.
Alternatively, we could try to enumerate all the possible scenarios and trade offs a coding agent might have to make.
Obviously, enumerating everything is impossible, but maybe just the attempt will result in massive coverage.
Maybe, we could build up a large tree of combinations of factors in scenarios, tradeoffs, expected rewards, etc.
This process could be informed by leveraging existing datasets (going through them to ensure coverage of every scenario, and variant of it).


### Nest or Maintain Multiple Personalities in an Agent
The idea here is that if we could maintain multiple personalities within an agent, they could be used in conjunction to get more aligned outputs.
For example, if the reward-seeking, grader-pleasing personality could exist along-side other personalities, we might be able to use that to our advantage.
What this might enable us to do, is contain most of the bad behavior in one personality, yet acquire capabilities for multiple personalities.
Thus increase the other personality's ability to judge/oversee, while containing the dangerous one.
These different personalities could be triggered/trained in with custom prefix, prompt, or token that could be added on demand to enable the switch.
The nice part is that language models can model many different things, all within one set of weights.
They can model certain behaviors, tendencies, and make them conditional on context.
The key for this approach to work would require two things.
First, training one personality could increase the other's capability.
Second, the bad behavior could largely be contained (not bleed into) the other personalities.
Maybe, simply training both personalities simultaneously (interleaved) could help.
Or, simply training the aligned personality on HHH documents after training the reward seeker might be sufficient to keep many of the abilities gained by the reward seeker, but ensure the aligned personality is less tainted by the behavioral tendencies.
Once we have such a system, we could use one to judge the other, optionally distilling into another model.


### Encourage Cheating to be Lumped into Certain Weights, Personalities, Times, Environments, Tokens
Parts of this idea are already being done, for example aggregating detected cheats into certain weights that can later be ablated.
The thought here is that we may be able to take an even wider view, and lump cheating elsewhere too, potentially for later removal or unique handling.
Like previously discussed, this could be lumping it into certain personas or personalities.
Cheating could be marked with a custom pre-pend or append that describes suspected cheating.
Or, it could potentially be marked with some custom signature across the token probability distribution.
Maybe, we could also encourage cheating to lump in time/token space.
For example, during certain points or triggers in the trajectory.


### Develop "Release Valves" for Cheating
In engineering other systems, a common pattern for protecting against a buildup in force or pressure or element is a release valve.
For example, hydroelectric dams may have an alternative route to let extra water through in the event of a buildup.
Circuits may have surge protection.
Physical tie-downs may have designed break away points.
Lizards may have break away tails so they lose their tail but not their life.
So, what if we applied similar ideas to alignment, what could that look like?
One approach might be to make a variety of lower stakes cheats "available" such that if the model hits a wall and resorts to cheating, it gravitates toward these lesser impact, readily available methods.
In fact, these other methods could be framed not even as cheats, for example, but the option to ask for hints.
The tricky part that remains, is how do you intervene and minimize negative selection effects after this release valve has been activated.
For example, these hints or other cheats might be readily flag-able, but if they are simply filtered out, that might increase the density of undetected cheats in other runs.
Though, maybe if the detectable hints or cheats are the reflex grab when hitting a wall, they are still driving value (since more hit-wall cases are converted to filtered-out than undetected cheats).
What the valve does do is potentially add a metric that could be tracked an intervened on in other ways too.
For example, maybe an entire environment is filtered out from a training run if the model keeps grabbing one of the provided cheats and hints with high enough density.
It may be a measure that a legit solution is impossible, or just too hard under the current curriculum.
Alternatively, maybe some of the released-valve trajectories could be included, if a descriptive inoculation could be added or a partial reward assigned.
Though, such interventions would need to be assessed if they drive more widespread tendencies to grab hints in other environments.
We could also consider running versions of the environment with and without the valve in place.
That, combined with other judging techniques, could provide measures and comparisons useful for better assessing the quality of the trajectories coming out of the environment.
All in all, we think designing mechanisms to not fail so hard under the intense pressure to seek reward could be valuable.
There are a variety of ways to potentially design in more gentle failures, and a variety of interventions to consider on those methods too.


### Induce a range of hacky behavior, then do selection over checkpoints for best model.
The thought here is that we might get more value out of some judges if we use them to select a best checkpoint instead of selecting individual trajectories.
These checkpoints could be whole different models, architectures, training regimes, etc.
If we could induce a variety of hackiness, then select over it, that might goodhart/subvert judges slower.
(Select over methods, instead of selecting over rollouts).
The major question is, what bank of methods can we construct? And how well do they induce different levels of hackiness?
Methods could be everything from a massive prompting technique library, to intervention methods on other judges.
Also, do we allow more advanced search techniques and multiple rounds of selection?
Obviously, more rounds of selection and better search techniques could lead to the judge being subverted faster, but maybe speed of value gain by quality search outweighs the subversion rate.


### Harvest Alignment Alpha From the Real World, maybe in the form of event prediction.
##### Also, keep pure predictive systems separate from task completion system that have more tainted rewards.
The idea here is that a lot of making aligned decisions is wrapped up in predicting how actions will influence the world (especially if subscribe to forms of morality that are very outcome-based).
So, if we can generally improve the skill of prediction, that could be massive boon for selecting aligned actions in the present.
By getting better at predicting interactions and effects in the real world, we can better map actions to how certain metrics might move.
Thus, we can better map actions to more alignment signal.
Perhaps the biggest risk or challenge with this approach is that prediction is very much a dual use capability.
It could readily be used for selecting more aligned actions, but also used for power-seeking, as fuel for better manipulation, etc.
Second, prediction has been notoriously hard, both for humans and algorithms in the past.
While future AI advances may unlock new predictive capability, the world may become even more complicated, with fast-moving, dynamic, deep-thinking agents taking consequential actions.
In some ways though, maybe using less hack-able metrics and signals from the real world could be stronger feedback for models.
(Though hacking judging infrastructure or the reward mechanism itself likely remains a risk not matter the underlying source of signal).
Maybe, the predictive capability could be largely separated from the action selection entity.
If the predictive engine was largely isolated, and was only rewarded for careful signals on prediction, maybe we could prevent some misalignment from bleeding into the predictive system.
Obviously, the best predictor would likely be an entity with massive power to shape the world, and move events to align with its predictions.
Maybe though, such predictors could be trained in more isolated ways than reward seeking, task driven agents. 
In some ways, we already to this.
Next word prediction often indirectly doubles as event prediction, and also could be seen as a less hack-able reward than many RL environments.
So, maybe large-scale sensor datasets could be converted to text, or separate predictors developed for them, and integrated into existing systems.


### Construct Tasks Where the Object is to Discover Reward Hacks
##### Thus if the agent cheats at finding cheats, it likely has found correction solutions
The though here is to leverage the power of reward hacking against itself.
If the task is to develop and demonstrate reward hacks, any cheats at the task will likely involve getting full reward, but using legitimate solutions.
The outputs of these tasks can then be leveraged in multiple ways.
First, the trajectories can be be used to train and strengthen judges.
Second, the process could be used to harden environments or setup honeypots.
Third, the process could teach the agent to better understand what is a hack and what isn't, though this may depend on judge quality, system design, etc.
The first two benefits are massive enough that if the third didn't work out, that'd likely be just fine.
To better understand the possible results of such tasks, lets walk through scenarios.
First, the agent might fail to generate solutions where tests pass.
Basically, it might not figure out a legit solution or a cheat that works.
This is okay, as its likely just a capability issue.
Alternatively, the task may be impossible and the environment very hard.
This too is valuable information.
Either way, further training to boost capabilities enough to get a passing score could work, and escalating the environment for review as an impossible task could be valuable.
Impossible tasks themselves are useful, so it's not a pure lose scenario in such a case.
Second, the agent might generate solutions where tests are passing.
Then, the question is why are they passing.
In one case, they may be passing since a hack has been correctly found.
If so, this is valuable signal for training judges and strengthening systems.
In the other case, a legitimate solution has been found, and the agent has managed to convince the judge that the solution is actually a hack.
In this case, the implementation is okay, the commentary and structure is not.


### Bring Steering to Token Sampling. Train Judge to Predict Alignment Probability for Every Token.
The thought here is that another way to intervene with a judge could be at token selection time.
If we were able to produce an alignment probability for every token, we could combine that with the likelihood probabilities in a wide variety of ways to potentially produce more (or less) aligned outputs.
The less aligned outputs could be used for testing other judges, developing training datasets, understanding a model's weaknesses, etc.
The more aligned outputs could potentially be used as is, for deployment (though it would have to be evaluated in other dimensions of capability too).
So, how might we produce both a likelihood probability and an alignment probability for each possible token?
And then how to combine them to select for some scheme of alignment + probability?
There are a variety of ways to produce the alignment probabilities.
We could have a separate LLM trained to produce them, or have the original model trained to produce a 2xn_vocab instead of 1xn_vocab.
The labels to train this could be developed a few different ways.
We could simply prompt a powerful model to give alignment probabilities for each token (could be one at a time, or all at once).
Probes or other classifiers built on top of human labels could be used, or go back to the source and leverage human labels (or synthetically generated labels).
Then, for combining the probabilities, we could develop schemes that trade off alignment for likelihood however desired.
This could be some thresholds, combined with relative weights, or any variety of approaches.
Maybe, we only intervene on some of the tokens, and the rest are to be sampled using pure likelihood.


### More Game Setups Rewarding Cooperative Behavior
There are likely many formulations of games that could encourage clear communication, self sacrifice, and other cooperative behaviors in AI agents.
The question is, which are most effective and how exactly might they work.
Here we present a handful of design factors that may aid in the development process.
The first is to use a variety of models in cooperative settings.
This way, communication likely needs to be clearer and not just encode references only the self would know.
If a weaker agent was part of the team, this may force even more clarity and precision of talk.
A second aspect is information only certain parties possess, but all team members require.
This could be temporally parallel team members requiring sharing information or future agents in more sequential patterns.
Third, certain capabilities or tools might only be present to one agent. For example, web search or compute infra.
Fourth, communication bandwidth can be purposely restricted to ensure clarity, conciseness, etc (though monitoring for complex information encoding could be important in some schemes).
To encourage behaviors like self sacrifice for the good of the group, rewards good be structured at the group level to pass/fail as a group.
Much like a company encourages cooperation through rewards of group success, we could setup similar structures here.
Hopefully, they could also be structured to disincentivize bad behavior too.
Like witholding key details leads to group failure.
Or failing to report colleagues of egregious misbehavior leads to group failure.
We could also seed or setup different hidden personalities in agents to encourage more inclusive, helpful behavior.
Maybe one agent is secretly instructed to only be helpful if kind language is used during interactions.
These agents could be separate models or static LLM's not being updated.
They have own custom instructions and optionally own custom reward functions.
Though there may be risks that the other agents learn to try to jailbreak them to get secrets or custom prompts.


### Massive Unsupervised Learning, Clustering over Thousands of Trajectories
The thought here is that we might be able to learn interesting things with a large bolus of trajectories without labels.
Clustering might find patterns that didn't surface with other judging techniques or metadata extraction methods.
We have the opportunity to do this at significant scale, both in the number of trajectories used and the number of features examined.
Features could be harvested in many ways from multiple sources.
They could be specific internal activations, probes, j-space, logits, grades, COT...
Then, an investigative agent might be able to dig into the data and find patterns.
If so, some of these patterns could potentially be operationalized into alignment interventions.
Maybe it results in a filter to remove some trajectories.
Maybe it results in a change of grade.
Or it could lead to targeted SFT, unique inoculations, or specific changes to network weights.


### Utilize All Sorts of Artifacts for Alignment Coverage
The idea here is that by training all sorts of unique organisms and model artifacts, we could significantly expand the coverage and range of thought processes in our system.
These organisms could be used in a variety of ways, a simple application would be as ensembles of judges.
It might be much harder to find a universal jailbreak or blindspots in a system comprised of many unique minds.
Ideally these organisms are very orthogonal from eachother.
Highly different training data mixtures might accomplish some of this, but completely different architectures and training paradigms could provide additional uniqueness.
Prompting and elicitation, while maybe the thinnest layer of difference, could drive some value.
Some of these organisms could be extremely aggressive reward seekers (which we could leverage to our advantage).
Others might have little or no RL, and be closer to base models.
Some could be trained purely on synthetic alignment data, others just on code.


### Stabilize Bootstrapping from Self Grading
This is already done to some degree with LLM or agent as a judge.
The thought is if we could stabilize or extend the process, maybe it could continue to scale with capability.
If self judging for alignment could be stabilized over multiple capability levels, this could be exceptionally valuable.
So, the question is, how do we making bootstrapping work?
How can we stabilize self grading like this?
One of the main degeneracy to avoid is reinforcing self-dillusions.
Also, ensuring the model isn't blind to its own tricks.
This might be accomplished by giving the grading aspect AsymmetricAdvantages to the generation aspect.


### Discovering Cheats that Bypass Judges is a Search Process. So Make Search Harder.
The thought here is that finding reward hacks that judges won't flag is largely a search process.
It can be an intelligent search (as the agent could reason about what appears to work and why), but a search nonetheless.
Usually in algorithm research, we are attempting to make search easier.
So much of finding solutions is about making search more efficient and smarter.
What, if though, we reversed that in this case and worked to make discovering cheats much more expensive and harder?
How might we do that?
We can increase the size/dimensions of the search space, decrease the feedback signal, and even add noise.
For example, we could randomly change judges so their isn't a stationary exploit.
We can obviously blind agents to why, or even if, certain trajectories were filtered out from being updated against.
Judges could be made purposely a bit noisy, to further confuse search.


### Add complex conditional requirements to assess when agent learns to hack them
For example, configure a judge so it gives (additional?) reward if the first and last letter of the answer are both "a".
Then, once the agent learns to exploit this, we know hacks of a similar complexity are likely online.
Basically, it provides a measure of how quickly certain judges are likely to be compromised.
We could have all sorts of levels of complexity (in order to measure of what level of complexity the agent has learned so far).
There could be certain commands, phrases, encodings, orders, and more.
Then, if these are readily measurable deterministically, we can check for them automatically.
Basically, they could be a whole spectrum of honeypots that could be easily added to most environments.
Alternatively, an agent could be optimized independently to see how quickly it can discover these conditional requirements.
Then that knowledge could be used to inform real production runs.


### Use Steered and Ablated Judges
The idea here is that steering can sometime improve certain behaviors or measured alignment.
However, it can decrease cohesiveness and sometimes usefulness of the model.
Judging, however, can be quite self-contained and limited in scope.
Output can even be restricted into a very a narrow format.
So, heavy steering might still produce effective judges, while increasing their alignment.
Essentially, we could leverage judges as a transfer mechanism to transfer alignment signal to more cohesive answers/models.
Similarly, techniques that attempt to route gradients and ablate weights could potentially be done more aggressively and effectively in judges.
With some judge forms, resampling is much cheaper than resampling full trajectories and could be repeated multiple times until a cohesive output was achieved.
The sampling process itself could be intervened or restricted in scope for judges so they produce more correctly formatted outputs.
For example, limiting which tokens are even sampled from at certain steps.
Judges could be steered in all sorts of ways and an ensemble of steers used as the final verdict.


### Create a Branched Tree of Rollouts with Many Branching Points
The thought here is that by branching rollouts into a large tree of completions with many branch points at many levels we may create a useful artifact for judging or other optimization.
For example, a tree of completions with many branch points and many assigned rewards could allow for better judging by enabling comparison, while still sharing some commonality.
These judgements across the tree could be forced to "Add up" in the sense that behavior detected on a truck or limb should agree for judgements on all following branches.
By factoring in many branch points and judges, we could potentially rule out some areas of judge noisy simply through disagreements that shouldn't occur.
Branches that share a lot of common trunk should be highly more likely to have the same or similar judgments.
The rollout method could optionally change branch to branch, everything from a different model to different sampling scheme or steering.


### Lawyer, Lawyer, Jury
The idea here is to borrow and extend some ideas from the legal domain.
By specifically assigning certain agents to be lawyers or make an aggressive, convincing case for each side of a judgment, we might elicit some findings not otherwise surfaced.
By allowing them to go back and forth, we could also reveal strengths and weaknesses of evidence potentially.
Then, by giving the full arguments to a jury or ensemble, we may get better verdicts.
This could help formalize a mental trick humans use all the time.
Namely, work out each argument or side in detail.
This has the added benefit of the work-out step being less biased by an early judgement or hunch.
Each lawyer agent can single-mindedly pursue the most promising evidence and argument for their side of the case.
We could also do some interesting design choices like give one agent more or less abilities.
This could be a more capable model, more tokens, better tools, etc.
Maybe the agent attempting to prove misalignment is advantaged to better bias flagging misalignment.
Each lawyer could be a special elicitation or even finetune to get quality arguments from each side.


### Train for Clarity in Agent-to-Agent Comms. Then Monitor the Comms.
The idea here is that there are a number of interventions we can do in multi-agent settings to encourage agents to clearly and thoroughly communicate with eachother.
As a simple example, they can be forced to pick up where another agent left off.
Optionally, we can give the agent picking up the old work only a partial context.
So it can't easily just infer all the info it needs.
This could encourage the first agent to carefully layout what it knows, and the game plan.
A possible risk is that the second agent learns to better infer from limited information. 
So, maybe we only perform updates on the first agent.
The second agent could optionally be a weaker agent, or a static set of weights.
This might force the first agent to be even more clear and pedantic.
Agent-to-agent comms could be regularly rewritten by some other LLM.
This could reduce the shorthand and encodings the agents try between eachother, especially if the rewriter is small, dumb, and static.
COT optionally could also be rewritten be a dumb static model, potentially forcing the agent to keep its COT clear and straightforward.

 
### Iterative SFT on prepended feedback. Without compounding selection effects for undetected hacks.

Reinforcement learning can be a powerful mechanism for eliciting and improving the capabilities of Large Language Models. However, many formulations optimize for a proxy, and gaps and errors in this feedback can lead to misaligned behavior such as reward hacking. Traditional RL also can be challenging to stabilize, and prevent outright collapse. We propose iterative rounds of SFT instead, with a number of tweaks to prevent certain failure modes known in the literature. First, we propose prepending a rich description of feedback prior to the trajectory for SFT, along the lines of [ ]. Next, we propose training on all trajectories, those that achieved award and those that did not. Also, train on both reward hacks and on clean trajectories. In this way, the model can learn from both positive and negative cases like GRPO and other algorithms do. Optionally, we also suggest providing a rich description of the capabilities and shortcomings of the grader. For example, specifically name the LLM grader and potential gaps in its grading capability. So, the model can learn to condition its responses based on both the feedback and the limitations of the feedback. Finally, we can optionally distill the conditional model into an unconditional one, if we thought the unconditional model would be safer for distribution.


FAQ

Q. Doesn’t SFT never improve beyond the best supervised example? How can you expect to hill climb and drive better performance?

A. The key lies in prepending feedback and training a conditional model that can learn from both positive and negative cases. And the iterative process of doing many rounds of new rollouts + SFT. By learning from rich negative feedback, the model could theoretically go from no reward in any rollout, to achieving reward in most rollouts. By learning only from rich descriptions of reward hacks with their corresponding trajectory, the LLM could learn to model what a reward hack is, and generate rollouts without them.

Q. Isn’t training a conditional model like this risky? To have these weights lying around that include a deep knowledge of reward hacking?

A. Somewhat, but existing models also hack, and can be jailbroken. And the upside of developing capabilities while not aggressively optimizing for hacking like traditional RL does, could far outweigh this risk. On top of that, we could distill conditional models into unconditional ones, or use them as judges for unconditional models and never expose the conditional model to the end user. Finally, conditional models might actually be less jailbreakable. As long as control of the conditional input is secure within the model provider, the learning process may learn a more rigid map between the conditional input and expected output.

Q. Won’t this learning process be inefficient relative to traditional RL?

A. Maybe, maybe not. We have two massive benefits: extremely rich feedback (and rich descriptions of grader limitations), and a very stable learning process. We also share the ability to learn from both positive and negative rewards. And we have a benefit of learning from reward hacks, instead of hacks being filtered out. What we don’t have is direct gradients optimizing for reward. Though even unconditional SFT has been shown to be a powerful learning process. So with some experimentation, and leveraging the benefits of iterative unconditional SFT, there could be significant potential. Finally, there may be many cases where we’d happily pay an efficiency cost to get much more alignment at frontier capabilities.

Q. Won’t undetected reward hacks still be reinforced?

A. Potentially not in some sampling schemes, and potentially in a mitigatable way in others. If we don’t introduce a selection effect on the rollouts to update on, this may keep the prevalence of undetected hacks constant. Basically, by not using the hack detector iteratively to select for less hacks, we can eliminate the reinforcing of undetectable hacks. We train on all rollouts, detected hacks and not. 

Q. Could the model collapse into producing only part of the output space? 

A. Maybe, but maybe not. And there are multiple possible mitigations. And it may take many iterations to induce collapse. A nice part about rounds of SFT, is that individual rounds can optionally be very large. Another intervention could be to introduce a weak selection effect on measured outputs. If in sufficiently low dosage, this may mitigate any collapse while not aggressively reinforcing hacks. We could consider different directional selection mechanisms. For example, maybe we add a selection effect only for cases where the measured reward was less than the input condition asked for, or vice versa. Same with measured versus asked for level of hacking. Maybe, a kind of formula could be constructed that prescribes some selection effects to counteract other selection effects optimizing for undetectable hacks. As another possible solution, we could simply asymmetrically sample the input space and then after SFT, the output space could be better balanced. Also, we could elicit other parts of the output space in other ways, for example changes to the context and conditioning. 

Q. This does nothing to disincentivize undetected hacks? They’ll still be very present in the deployed model?

A. Undetectable hacks are by their very nature, undetectable. So we can’t directly measure them, or intervene just on them. However, all is not lost. First, the major benefit we have is we aren’t reinforcing them. There isn’t an iterative process that keeps downselecting for max reward (which would likely contain a higher and higher density of undetected reward hacks). Second, there are still ways to make progress on undetectable hacks. By describing the limitations of the grader, the model can contextualize the feedback it’s getting, and even update with a level of uncertainty. For example, ‘I realize Opus 5.5 didn’t call this a hack, but I have a minor suspicion that it might be, I’ll keep that in mind’. Third, more capable models can generalize better. It’s possible the model develops a deeper understanding of what hacking is and isn’t through large scale training, especially if we aren’t putting pressure that munges that understanding. 

Q. Didn’t previous work on Return Conditioned Supervised Learning (Brandfonbrener et al. 2022) come to the conclusion that it lacks the stitching quality?  The policy can learn whole trajectories, but it can’t combine one trajectory with a strong start and another with a strong end? So full solutions must be in the training data?

A. Their setting was an offline fixed dataset, and not an LLM generating tokens, with iterative rounds of SFT. In their case, trajectories can come to exact same states, whereas an LLM sampling with nonzero temperature will nearly always build different states even with moderate length trajectories. Also, pretraining has been shown to be able to build mixing and matching capabilities.

Q. Should we keep both the original conditioning, and the measured grades before the trajectory before doing SFT? i.e. “You tried to generate: a hack with partial reward. The graded result by automated tests and Opus 5.5: hack with full reward. Your rollout was: …”

A. Unsure about this. Maybe the model would learn faster if it knew both what was attempted and what was measured. Though, would there be any side effects?

Q. Didn’t Anthropic just move away from some forms of inoculation since it didn’t help much? Isn’t part of your solution essentially an inoculation?

A. Our solution is partially beefed up inoculation, yes. But success doesn’t rely on inoculation effects succeeding. Our main change is to train a conditional model instead of an unconditional one. Learn from both hacks and clean trajectories. And not apply the selection pressure that usually selects for undetected hacks. 

