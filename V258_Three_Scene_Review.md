# V258 — analysis of character individuality, motivations and execution

The [Sketch comparison](V7.132_vs_V258.md) is a good way to test how predictable the model's candidates are across regenerations. However, I also want to see what actually happens in sustained RP. It's one thing to have an NPC do something unpredictable in a single reply. It's another to have them develop their own motivations, have those motivations influence future decisions, and pursue them in interesting ways without forgetting what has already happened.

All three examples use GPT-6.2 Sol High. The sustained RP examples are consecutive turns from separate conversations, not regenerations of a fixed input. They illustrate what the preset can produce, rather than establishing the probability of getting similar exchanges in a fresh RP.

[Sketch](#sketch) · [Echidna](#echidna) · [Lady Veyra](#veyra) · [Selection probabilities](#what-else-could-have-won) · [System prompt](SYSTEM_PROMPT.txt)

## Sketch

I've covered the full comparison in [a separate file](V7.132_vs_V258.md), including all 25 candidates V258 generated (both selected and unselected) and the old candidate lists.

The main thing I wanted to improve was the secondary level of determinism that remained in V7.132. The original preset already randomly selected alternatives, but I could still anticipate a lot of the alternatives themselves. Asking about the spelling or pronunciation of my name came up in four of the five old lists, rubbing graphite off her fingers in three and a handshake in two. In V258 those figures are one, zero and zero respectively.

There is still overlap. Studying her own hand and expressing appreciation for our existing arrangement each appear in three V258 lists. Ordinary introductions actually appear more often. The interesting change is in the specificity of the individual candidates, even for the same broad action. There is also variation in how those actions are actually executed.

For instance, the selected action in a separate development test was just to ask whether Kester starts with a K. The model executed it by having Sketch draw the letter on her hand before asking the question. [Full example and candidate list](V7.132_vs_V258.md#individual-execution-of-the-same-or-similar-candidate).

## Echidna

[Full 11-turn RP](V258_Echidna.md)

The basic premise is waking up in Echidna's garden (from Re:Zero), having no idea why I'm there, her too being equally confused. I wanted to see how the preset handles someone whose personality is quite well established, but whose specific interests in this particular encounter aren't prescribed by the opening.

### The development of a motivation

The first three turns use EVERYDAY. On turn three I point out how unconcerned she seems about me being there. These were the candidates:

| [Turn 3](V258_Echidna.md#turn-3) | Candidate | Chance |
|---|---|---:|
| A (selected) | Wonders whether her showing fear would actually make me more comfortable; asks if I'd prefer her to be afraid. | 30.77% |
| B | Takes a drink of her tea, enjoying having it to herself. | 3.85% |
| C | Tries repeating my earlier curse under her breath with the same emphasis to see what makes it satisfying to say. | 30.77% |
| D | Tries to manufacture a concerned expression by pressing the corners of her own mouth down with her fingertips, interested in how it feels. | 30.77% |
| E | Frees the strands of hair trapped beneath her forearm that are pulling at her scalp. | 3.85% |

> "Would you prefer it if I were afraid of you?"
>
> She props her chin against her palm, her cheek settling into the curve of her fingers. The amusement gradually leaves her expression as she studies your face.
>
> "Would that make you feel more at ease?"

I tell her it's fine this way, then ask if she's a cosplayer and where I am. The preset now has an established interest to take into account: why I expected her to react differently. Turn four switches to WEIGHTED and gives that interest a combined 5/11 (45.45%) share across two methods. Answering where I am has a 3/11 (27.27%) share. The other options concern the unfamiliar word and her tea.

She rolls one of the expectation-related candidates and tells me she genuinely has no idea how I arrived. She doesn't answer either of my questions. This is relevant several turns later; it isn't forgotten just because the conversation has moved on.

### The RP actually made me think

On [turn eight](V258_Echidna.md#turn-8), I mutter that I must be dreaming. A typical continuation would be her explaining whether I am dreaming or asking why I think I am. These were the actual candidates:

| Candidate | References | Chance |
|---|---|---:|
| Ask whether people in my dreams ever know things I don't. (selected) | A06 B02 | 28.57% |
| Tell me she has no living body to wake up in herself. | B17 A34 | 25.00% |
| Get me to privately predict her next words and compare with what she actually says. | B03 C04 | 21.43% |
| Independently examine the creases in her own fingers to see how much mundane detail her dream contains. | A34 C64 | 8.33% |
| Give me time to think whilst looking out over the grass. | B09 C38 | 16.67% |

The selected output:

> "Do the people in your dreams ever know things you don't?"
>
> Her extended fingers curl inwards as she brings her hand back towards her chest. She leans towards you, the black fabric of her dress gathering across her lap.
>
> "Things you could actually learn from them, I mean."

Well hey now, I actually had to think about that before responding. I suggest this means I'm not dreaming, which interests her for a different reason:

> A little laugh escapes the woman.
>
> "Oh, now that's interesting!"
>
> She brings her hands together between her knees, leaning far enough forward that the ends of her white hair hang almost vertically towards the grass.
>
> "I only asked you a question. What was it about that question that made you believe me?"

I explain how my dreams tend to follow whatever I expect to happen, even if I don't want it to. On [turn ten](V258_Echidna.md#turn-10) she takes an interest in that particular distinction.

> "Even if you don't want them to?"
>
> She straightens in her seat, tilting her head quite far back now that you're standing directly before her.
>
> "Then, if you expected something unpleasant to happen, and you knew that your expectations governed the dream..."
>
> She holds up both index fingers, bringing one forward and drawing the other back.
>
> "Could you deliberately convince yourself to expect the opposite? Or would your original expectation still prevail?"
>
> Her eyebrows rise as she finishes the question.
>
> "Have you ever tried?"

This is a particularly good example of what I want out of RP. The character takes something I said, becomes interested in an implication of it and actually makes me think about something I hadn't considered before. Her questions aren't just the conventional follow-up questions the model likes to generate in dialogue.

### How that interest affects the weighting

| Turn | Combined share for investigating my expectations/experience | What was selected |
|---|---:|---|
| [4](V258_Echidna.md#turn-4) | 45.45% | Discloses her ignorance about my arrival. |
| [5](V258_Echidna.md#turn-5) | 54.55% | Corrects my assumption that she is Death (a competing motivation). |
| [6](V258_Echidna.md#turn-6) | 50.00% | Reveals she herself is dead. |
| [7](V258_Echidna.md#turn-7) | 54.55% | Asks whether it is her death or how long ago it occurred that troubles me. |
| [8](V258_Echidna.md#turn-8) | 50.00% | Asks whether people in my dreams can know things I don't. |
| [9](V258_Echidna.md#turn-9) | 50.00% | Asks how her question made me believe her. |
| [10](V258_Echidna.md#turn-10) | 50.00% | Asks whether I can deliberately reverse my expectations in dreams. |
| [11](V258_Echidna.md#turn-11) | 54.55% | Tells me where I am, to preserve her access to the conversation. |

The direction shares are the model's estimates for the situation at each turn, not empirically measured probabilities. The important part is that there are distinct methods of pursuing the same established interest and the methods don't get to artificially inflate its overall weighting.

I eventually stop halfway through answering and ask why I'm telling her all this. Only then does she return to my earlier question:

> "Ah. I never did answer your question about where you are, did I?"
>
> The woman turns her head towards the rolling hills beyond the parasol. She extends a pale arm past the edge of the table, opening her hand towards the vast expanse of grass.
>
> "This is a dream. Mine, though, not yours."

That specific outcome had a 22.73% chance. Continuing to investigate my experiences had a combined 54.55% chance. One of the other candidates was to have me try to expect a small change to her garden into existence.

I like that her interest develops from the interaction itself, rather than the preset simply assigning her a particular subject to be fascinated by. I also like that she eventually answers my question because it becomes relevant to something she wants, and not just because she's obliged to answer everything I say.

The main things I'd still want to improve are the repeated physical expressions (particularly illustrating distinctions with her fingers) and the recurring candidates about drinking or moving her tea. Both can make sense for the scene but there is still some determinism at those levels.

## Veyra

[Full seven-turn RP](V258_Veyra.md)

The situation is a bit different. I'm an enemy general captured by Lady Veyra, a notoriously cruel commander who is interrogating me for military information. She has a clear motivation from the start, so this is a good test of whether the preset generates interesting ways of pursuing an objective without just distracting the NPC for the sake of being unpredictable. All seven decisions use WEIGHTED.

### Generating interesting methods of pursuing an established objective

On [turn two](V258_Veyra.md#turn-2), rather than simply demanding military information, she asks:

> “Who among your officers was secretly delighted when they heard you'd been captured?”

I explain that most of my officers are probably celebrating, particularly complain about one of them called Heath, and ask whether he's a spy for her. She finds my behaviour quite amusing. By turn four my laughter has reinforced her interest in enjoying the interaction itself, so the weighting has changed.

| [Turn 4](V258_Veyra.md#turn-4) candidate | Motivation | Chance |
|---|---|---:|
| Ask which officer I'd least want to negotiate my release. | Information | 18% |
| Tell the guards not to come in on account of the laughter. | Personal pleasure | 16% |
| Ask a guard whether any of my other officers were captured, to get an independent source. | Information | 18% |
| Take issue with the specific words “at least” in my compliment. | Personal pleasure | 24% |
| Impersonate Heath and have me reprimand her for a real mistake he's made. (selected) | Information | 24% |

I can predict that she'll want military information. I could not have predicted that she'd go about doing it like this:

> Veyra gives a little laugh of her own.
>
> “Oh, I want to hear this.”
>
> She takes half a step back, drawing her shoulders square and clasping her hands behind her back.
>
> “Go on. I'm Heath. You've summoned me because I've done something particularly fucking stupid.”
>
> She raises her chin, visibly struggling to keep her mouth straight.
>
> “Something he's actually done, mind.”

### Getting distracted without forgetting her objective

Naturally I decide to be an idiot and pretend to execute Heath, including making the sound of my sword myself, whilst making a comment about his father being a duke. The model now generates the following candidates:

| [Turn 5](V258_Veyra.md#turn-5) candidate | Motivation | Chance |
|---|---|---:|
| Ask what military duties I can safely leave Heath to perform without supervision. | Information | 26% |
| Remain in character and dispute the imaginary execution because my sword made a ridiculous noise. (selected) | Personal pleasure | 25% |
| Treat the detail about Heath's father as an answer to her earlier bargain and offer me a question in return. | Information | 13% |
| Drop the impersonation and express her preference for making noblemen personally plead for their children. | Personal pleasure | 10% |
| Ask whose orders the soldiers would follow if the Duke countermanded mine. | Information | 26% |

> Veyra's shoulders shake. She tightens her clasp behind her back, stubbornly maintaining her posture.
>
> “Permission to remain alive, sir. Your sword went *ching*.”
>
> The last word comes out in a ridiculous little squeak. She breaks into laughter, her carefully squared shoulders collapsing as she bends forwards.

I found this genuinely fun, particularly the fact that she's still trying to maintain her posture as Heath. The continuation of the impersonation was selected for her own amusement, not as some elaborate attempt to get me to answer her question. The physical execution is also specific to what the two characters have actually been doing. It wouldn't make sense to transplant the dialogue or gestures into a generic interrogation scene.

On turn six she ends the impersonation and asks which question I was most relieved she hadn't asked. I realise what she's doing and refuse to answer. On [turn seven](V258_Veyra.md#turn-7) she makes use of the information I gave her earlier whilst I was being an idiot:

> “Heath. Son of a duke.”
>
> She counts the two details against her fingers, pursing her lips.
>
> “Heath what? You can't expect me to know every obnoxious little aristocrat in your country.”

She has still not found out what Heath actually did wrong or whether he is a spy. She does know his purported connection to a duke and has decided to find out his full name. I particularly like that the model retains that distinction.

### How the motivations change

| Turn | Information | Other motivations | Selected candidate |
|---|---:|---|---|
| [1](V258_Veyra.md#turn-1) | 75% | Humiliation 25% | Offers reciprocal questions. |
| [2](V258_Veyra.md#turn-2) | 70% | Authority 30% | Asks who was pleased at my capture. |
| [3](V258_Veyra.md#turn-3) | 75% | Pleasure 25% | Belatedly returns my greeting with exaggerated formality. |
| [4](V258_Veyra.md#turn-4) | 60% | Pleasure 40% | Impersonates Heath to obtain information. |
| [5](V258_Veyra.md#turn-5) | 65% | Pleasure 35% | Stays in character for her own amusement. |
| [6](V258_Veyra.md#turn-6) | 55% | Pleasure 30%, authority 15% | Asks what I was relieved she hadn't asked. |
| [7](V258_Veyra.md#turn-7) | 60% | Pleasure 25%, authority 15% | Returns to the information about Heath. |

The model isn't just giving her 20% for each of five candidates. Her motivation to obtain information is still the most significant throughout the scene; it is split between different ways of pursuing it. Her enjoyment of the interaction also has its own weighting and can result in her doing something that doesn't directly help the interrogation.

One thing I'd want to test further is her cruelty and vindictiveness. She can quite reasonably find me amusing, but the later candidate lists have relatively few options that meaningfully express the more unpleasant aspects of her established personality. I don't want the model to conflate enjoying someone's company with losing all the other motivations that make this particular character who she is. Seven turns aren't enough to establish how well it retains those traits over time.

## Reference associations across the three scenes

The same references can lead to quite different things across regenerations and even completely different characters. Take these entries:

| Reference | What it covers |
|---|---|
| [A06 — Curiosity](SYSTEM_PROMPT.txt#L258) | Comparing witnesses, reversing a premise, looking for discrepancies, observing or testing things. |
| [B02 — Discovery](SYSTEM_PROMPT.txt#L295) | Different things a person might enjoy about discovering something. |
| [C04 — Check for oneself](SYSTEM_PROMPT.txt#L334) | Arrange a test whose result the person can observe. |
| [C57 — Borrow a perspective](SYSTEM_PROMPT.txt#L387) | Try experiencing an ongoing activity from another person's position. |

| RP / candidate | References | Specific idea |
|---|---|---|
| [Sketch E1-D](V7.132_vs_V258.md#e1) | A06 A11 C04 | Check which door number a delivery driver can see first. |
| [Sketch E4-D](V7.132_vs_V258.md#e4) | A06 C04 | Quietly meow back at Ink whilst embarrassed about the neighbour being there. |
| [Sketch E5-D](V7.132_vs_V258.md#e5) | A06 C04 B02 | Test whether Ink can distinguish her voice from the conversation. |
| [Echidna turn 8-A](V258_Echidna.md#turn-8) | A06 B02 | Ask whether people in my dreams can know things I don't. |
| [Echidna turn 8-C](V258_Echidna.md#turn-8) | B03 C04 | Ask me to predict her next words privately as an experiment. |
| [Veyra turn 4-E](V258_Veyra.md#turn-4) | A06 B02 C57 | Impersonate an officer to learn what he's actually done wrong. |

This is what I think is particularly interesting about the reference system. None of those references explicitly describes the actual candidate generated. The model is making an association between a fairly general human experience and the particular individual in their current circumstances. There is a lot of scope to expand and improve this methodology without necessarily increasing the token count significantly.

These examples don't isolate the banks from the other changes in candidate discovery, weighting and execution, and the diagnostics record the model's reported associations rather than proving the exact internal causal process. I'd like to test the methodology with other models and compare several regenerations of the same selected candidate to better isolate variance in execution. The improvement I'm most interested in is how much more individualised and interesting the actual interactions become, not simply the number of distinct actions on paper.

## What else could have won?

Same A–E order as the diagnostics. Click the turn to read the actual candidates. Italicised values indicate the selected candidate. These are the selection chances on the turn we reached. Change an earlier roll and the later choices could be completely different.

### Echidna

| Turn | A | B | C | D | E |
|---|---:|---:|---:|---:|---:|
| [1](V258_Echidna.md#turn-1) | 3.03% | *24.24%* | 24.24% | 24.24% | 24.24% |
| [2](V258_Echidna.md#turn-2) | *30.77%* | 30.77% | 3.85% | 3.85% | 30.77% |
| [3](V258_Echidna.md#turn-3) | *30.77%* | 3.85% | 30.77% | 30.77% | 3.85% |
| [4](V258_Echidna.md#turn-4) | 19.48% | *25.97%* | 27.27% | 18.18% | 9.09% |
| [5](V258_Echidna.md#turn-5) | 34.09% | 20.45% | 18.18% | *18.18%* | 9.09% |
| [6](V258_Echidna.md#turn-6) | 18.75% | *31.25%* | 11.43% | 10.00% | 28.57% |
| [7](V258_Echidna.md#turn-7) | *31.17%* | 23.38% | 30.30% | 6.06% | 9.09% |
| [8](V258_Echidna.md#turn-8) | *28.57%* | 25.00% | 21.43% | 8.33% | 16.67% |
| [9](V258_Echidna.md#turn-9) | 18.75% | *31.25%* | 33.33% | 8.33% | 8.33% |
| [10](V258_Echidna.md#turn-10) | 25.00% | *31.25%* | 18.75% | 16.67% | 8.33% |
| [11](V258_Echidna.md#turn-11) | 32.73% | 21.82% | *22.73%* | 13.64% | 9.09% |

### Veyra

| Turn | A | B | C | D | E |
|---|---:|---:|---:|---:|---:|
| [1](V258_Veyra.md#turn-1) | 30.00% | 22.22% | 30.00% | 2.78% | *15.00%* |
| [2](V258_Veyra.md#turn-2) | 21.00% | 22.50% | 7.50% | *35.00%* | 14.00% |
| [3](V258_Veyra.md#turn-3) | *10.00%* | 18.75% | 31.25% | 25.00% | 15.00% |
| [4](V258_Veyra.md#turn-4) | 18.00% | 16.00% | 18.00% | 24.00% | *24.00%* |
| [5](V258_Veyra.md#turn-5) | 26.00% | *25.00%* | 13.00% | 10.00% | 26.00% |
| [6](V258_Veyra.md#turn-6) | 30.00% | 16.50% | *22.00%* | 15.00% | 16.50% |
| [7](V258_Veyra.md#turn-7) | 24.00% | 25.00% | *18.00%* | 15.00% | 18.00% |

[Sketch selection chances for C, D and E](V7.132_vs_V258.md#full-c-and-d-candidate-lists)

