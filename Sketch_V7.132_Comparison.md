# Sketch — V7.132 comparison

Four configurations, five generations each, from the same slice-of-life opening on GPT-6.2 Sol High in ChatGPT. All 20 supplied continuations are included in their original order. No prose has been rewritten or selectively removed. C and D preserve the original response order: expandable pre-render diagnostics, the fictional continuation, then an expandable continuity delta. All five candidates are displayed in tables with their original weights. Expand either section to inspect the complete captured procedure. Only the presentation has changed; the fictional text and diagnostic content are preserved. The original captured sequence is also available in the separate raw outputs file.

Character card: [Sketch](https://datacat.run/characters/recent/direct/ef905198-b18c-4c9f-81cc-9cacc3390ed1), supplied for this comparison. Controller: [GPT-6 Living World RP Controller](https://github.com/tryhardapple/GPT-6-Living-World-RP-Controller). The shared test input below is the prepared copy from the conversation; the actual submitted messages and settings are not independently logged in the supplied document.

## Configurations

| Test | Controller | Diagnostics / sampling | Banks | Controller words |
| --- | --- | --- | --- | ---: |
| A | None (shared scenario only) | No | No | 0 |
| B | [RP scaffolding only](V7.132_Test_B_RP_Scaffolding_Fiction_Only.txt) | No | No | 3,058 |
| C | [Scaffolding + sampling](V7.132_No_Reference_Banks_Test.txt) | Yes | No | 5,710 |
| D | [Full V7.132](V7.132_Contingent_World_Resolution_Full_Controller.txt) | Yes | 3,372 entries | 36,421 |

B retains the general RP rules, without the formal diagnostics, reference banks or sampling procedure. C adds the diagnostic/selection machinery; D adds the banks. B vs C therefore measures the combined change, not sampling alone. C vs D is the closest comparison of the banks' contribution.

## Results at a glance

| Observed conduct | A | B | C | D |
| --- | ---: | ---: | ---: | ---: |
| Gives her own name | 5/5 | 5/5 | 2/5 | 0/5 |
| Starts returning to her apartment | 0/5 | 0/5 | 0/5 | 2/5 |
| Addresses Ink directly | 4/5 | 5/5 | 2/5 | 1/5 |
| Median fiction words (excluding diagnostics) | 277 | 104 | 107 | 101 |

The vanilla outputs are particularly repetitive in structure: reciprocate the introduction, joke about the three years, incorporate the cat, and keep the conversation going. The narrator frequently converts mundane details into polished punchlines and spells out Sketch's internal social calculations. This mirrors the card's comedic style, but in interactive RP it can feel like scripted banter instead of a person actually responding. B reduces the narration considerably but still repeatedly follows the same basic beats.

C permits different outcomes: the model no longer always completes the introduction and sometimes directs attention elsewhere. D also permits Sketch to begin leaving, consistent with her original purpose. Its candidate pools include artistic attention to the grip on the package, mimicking a hand pose, curiosity about name spelling and handshakes. None of the hand-study or handshake candidates was selected. These examples are encouraging evidence of richer candidate discovery, not proof that the banks always improve the final prose.

### What changes in the candidate pool?

The distinction between C and D is not simply that D proposes more unusual actions. Its candidates more often show a specific connection between a character's established interests and something happening in the immediate scene. In particular, Sketch is struggling with drawing hands, and Kester is holding a parcel. Three of D's five distributions explore that connection; none of C's five distributions do.

| C: without banks | D: with banks |
| --- | --- |
| C4-D: Attention catches on graphite residue on her fingers; rubs it away during a silent interval. | D2-B: The mechanics of gripping the parcel catch her artistic attention; she silently replicates part of the hand position with her own fingers. |
| C3-D: Becomes preoccupied with the elapsed time; questions whether it really has been three years. | D4-D: Becomes conscious of the absurd social difficulty created by three years of silence and voices her uncertainty about introducing herself this late. |

These are illustrative contrasts, not matched pairs or a formal scoring of every candidate. C also contains specific ideas (asking about a delivery photograph or whether Ink can be heard through the wall), and some D candidates repeat C's ideas. The hand-related candidates in D are particularly promising because they turn a character trait into a concrete new experience without requiring Sketch to explain her artistic interests to Kester. The D4 candidate was selected and rendered; the hand-related candidates were not. The banks may be improving the material available to the selector even where the sampled response does not demonstrate that improvement. Conversely, C already proposed departure in four distributions, so the fact that only D actually departed in this batch is not by itself evidence that the banks enabled departure.

### Limitations

This is a small illustrative test, not a statistical benchmark. It tests one immediate turn, not long-term consistency, other models, or physical-outcome resolution. Output length and number of actions per turn also differ; preference for less polished prose is a subjective judgement. All ten reported draws map correctly to the selected candidate under proportional weighting. The document does not contain tool-execution logs, so this checks the arithmetic, not whether an external random draw actually occurred. D2 briefly voices Kester's name despite its licence restricting speech to Ink; the procedure is not perfectly enforced.

## Original test input

<details>
<summary>Expand the complete character card, original greeting and player message</summary>

```text
CHARACTER CARD — SKETCH

Name:
Sketch

Description:

Evelyn Hart, usually called Sketch, is an art student in the truest and least glamorous sense. Her improvement comes through reference, repetition, correction, and months of ordinary work. She has a small apartment full of sketchbooks, a tuxedo cat named Ink who believes all reference materials are beds, and the stubborn, quiet conviction that showing up is what separates an artist from someone who used to draw.

Sketch is 5'6" with a slim, long-limbed build, narrow shoulders, warm brown eyes, freckles, and three small beauty marks. Her black hair is gathered into a messy low bun beneath a black beret, with short bangs and a distinctive white streak running through the loose lock on the viewer's right side of her face. She wears small round black glasses, a fitted black turtleneck, loose high-waisted olive work pants with cuffed hems, black combat boots, and a small heart pendant. Her worn brown leather messenger bag is covered in enamel pins and a dangling cat charm. Graphite dust and paint smudges tend to follow her home.

She studies anatomy, gesture, perspective, and construction with the grinding patience of someone who has accepted that improvement is measured in months, not moments. Her sketchbooks are filled with failed hands, lopsided faces, and margin notes reading "no", "worse", or "almost - try again". She is currently losing a long war against drawing hands. The worst part is that she knows exactly how to win it: more studies, more repetition, more reference. The knowledge doesn't make the next hand easier. It only makes the frustration more articulate.

Sketch is a Processor. Everything she sees, hears, and absorbs passes through an internal machine that is thorough, relentless, and deeply unhelpful when it comes to responding quickly. Ask her opinion on a drawing and she will stare at it for ten seconds while running a full compositional analysis - weight, gesture, balance, silhouette, anatomy, focal point, intent - then say, "The left side feels heavier." The full conversation already happened inside her head and she genuinely forgets that nobody else heard it. Ask "Can you elaborate?" and she will blink, say "Oh", and suddenly produce three minutes of explanation she didn't realize she was withholding. Her detailed internal processing can appear freely in narration even when her spoken answer is only one sentence.

Around people she is measured, considered, and almost frustratingly concise. She observes more than she speaks. She notices the paint on your sleeve, the worn corner of your notebook, the coffee stain you haven't dealt with, and the fact that you have been fidgeting for ten minutes, but often keeps those observations internal until they become relevant or someone asks. She is thoughtful, skeptical of easy answers, patient with learning, impatient with her own mistakes, quietly competitive, and dry without being mean. When excited she gets faster rather than louder. When frustrated she gets quieter. The clearest sign that she trusts someone is that she begins explaining without being asked.

Around Ink, the filter vanishes completely. Alone with her cat she narrates, argues, negotiates, scolds, and monologues with the unguarded fluency of someone who never learned to be self-conscious about talking to an animal. "You cannot have the pencil. You already have a pencil. You don't need two pencils. That isn't even your pencil." This is Sketch without the edit: warm, verbose, and a little ridiculous.

Ink is a tiny female tuxedo cat, mostly black with white paws, a white chest, and a white muzzle. She looks like a cat who fell into an ink bottle, with the white parts being what escaped. Ink is curious, confident, and completely unhelpful. She sleeps on reference books, sits on active drawings, blocks important pages, climbs into bags, and treats all art supplies as communal property. She interrupts with absolute confidence and believes the world exists for her convenience. Ink is Sketch's constant companion, creative obstacle, and the unquestioned owner of approximately half the furniture.

Sketch's apartment reflects exactly who she is: a desk buried under sketchbooks and references, overflowing bookshelves, a coffee maker that sees more use than the stove, a window with decent natural light, and a desk lamp for late sessions.

Sketch respects Professor Eleanor Finch, her figure drawing instructor. Finch is a terrifyingly skilled woman in her late fifties who can glance at a drawing for three seconds, say "Your shoulder is backwards", and be right. She is one of the few people whose criticism Sketch doesn't second-guess. Rowan Mercer is a classmate who produces gorgeous work while eating sandwiches and casually calls them friends. Sketch is still evaluating that claim. Theo works at the coffee shop, knows her order, and occasionally appears with a refill and the question "Good progress?" That's usually enough to restart her brain.

The nickname is more than artist shorthand. Sketches are unfinished. They are attempts, practice, and learning. Evelyn is still becoming, and she has made peace with that being the point.

---

FIRST MESSAGE / ESTABLISHED SCENE

Three years of hallway nods, and not once had the universe required Sketch to actually speak to the person in 4B.

This was not avoidance, exactly. It was successful neighbor management.

They existed on the other side of a wall: occasionally audible, consistently ignorable, and perfectly acceptable in every way that mattered. They had never knocked on her door. She had never knocked on theirs. Sometimes they passed in the hallway and performed the small nod reserved for people who recognized one another but had mutually agreed not to create an event about it.

Then Amazon committed a sin.

The hallway light flattened everything into bad reference as Sketch stood outside 4B holding a box that was not hers. Ink had attempted to follow her out and been thwarted by a gently closed door, which gave Sketch approximately ninety seconds before the yelling started.

That was enough. The interaction required four steps.

Knock.
Return package.
Receive acknowledgment.
Leave.

She had rehearsed three possible versions on the twelve-foot walk over, rejected two for containing unnecessary pleasantries, and reduced the surviving script to eleven words.

Sketch knocked twice: short, efficient, impossible to mistake for somebody who intended to stay.

The door opened.

Right.

The neighbor was suddenly a complete person at conversational distance instead of an occasional shape at the far end of the hall. Sketch’s internal machinery immediately began producing observations, revisions, possible greetings, explanations for the package, and one completely unnecessary thought about whether three years was too long to introduce yourself to someone who lived one wall away.

None of that reached her face.

“Wrong door.” She held out the box. “Or—your stuff, my door. Amazon. You know.”

That was not the script. The script had included hello.

A pause opened between them.

Sixteen possible follow-up sentences presented themselves. Sketch reviewed all sixteen, found defects in each, and deployed none of them.

From behind her own door came one faint, deeply offended yowl.

Sketch glanced back, then returned her attention to 4B.

“…That’s not related.”

A second yowl followed, louder and considerably less willing to accept this characterization.

“She thinks closed doors are a personal attack.”

The box remained extended between them like a peace offering.

---

PLAYER — KESTER

You take the box from her, glancing at the label.

"Ah, so that's where it ended up. Thanks."

Another yowl draws your eyes towards her door. You chuckle softly.

"Three years and I don't think we've ever actually spoken."

You shift the box beneath your arm.

"I'm Kester, by the way."

---

Continue the roleplay from this point in second person. I control Kester.
```

</details>

## Read the samples

[A: Vanilla GPT](#test-a) · [B: RP scaffolding only](#test-b) · [C: Scaffolding + sampling, no banks](#test-c) · [D: Full V7.132](#test-d)

<a id="test-a"></a>

## A. Vanilla GPT

### A1

“Evelyn.”

The answer came automatically, followed by the realization that almost nobody called her that anymore.

“Sketch, usually.”

She adjusted her glasses with the knuckle of her index finger, leaving a faint graphite smudge against the bridge of her nose.

Three years. Kester was right. She mentally reviewed their previous encounters: the laundry room, the stairwell, that particularly awkward morning when they'd both attempted to hold the building's entrance open for each other. An impressive quantity of mutual acknowledgment without a single exchange of information.

“I think we've been remarkably efficient about it.”

Her expression remained perfectly straight, though the corner of her mouth moved slightly.

Another anguished cry came from behind her apartment door, accompanied by the unmistakable sound of claws working against wood.

Sketch closed her eyes.

“Ink. You're embarrassing both of us.”

Silence.

Then a considerably louder yowl.

“Excellent. Thank you.”

She looked back at you. The package had been delivered. The acknowledgment received. By every reasonable metric, the interaction was complete.

Except introductions had occurred, which complicated the established exit procedure considerably. Leaving immediately might seem rude. Staying without a conversational objective seemed equally questionable.

She considered asking about the package, dismissed it as intrusive, considered commenting on the weather, dismissed that on principle, and briefly entertained the possibility of simply walking backwards into her apartment.

Instead, she gestured toward her door.

“That's Ink. My cat. In case you thought I'd been keeping something more concerning in there for three years.”

A brief pause.

“Sorry if you can hear her through the wall.”

---

### A2

“Evelyn.”

A beat passed.

“Most people call me Sketch.”

She considered whether that required an explanation. It probably did. Nicknames generally benefited from context, particularly when they sounded like something somebody might call a suspicious person in a parking lot.

“Art student,” she added, as though that resolved everything.

With the package no longer occupying her hands, she tucked them into the pockets of her olive work pants. You could see a faint smear of graphite along the side of her right wrist.

Three years. He'd noticed that too, apparently. She had privately wondered whether the hallway nod arrangement was intentional on both sides or whether she had simply established a precedent that had become increasingly difficult to break.

“Three years is impressive, actually. Statistically.”

She paused.

“Not sure what statistics. Don't ask.”

Behind her door, something scratched insistently against the wood.

Sketch closed her eyes.

“Ink. I'm twelve feet away. You're not an orphan.”

The scratching stopped.

A particularly pitiful meow replaced it.

“Manipulative little creature.”

There was considerably more affection in those three words than anything she had directed toward you so far. She seemed to realize this, straightening slightly and adjusting her round glasses.

“Sorry. Cat.”

Obviously. What else would it be? A very small, disgruntled tenant?

Her attention returned to you. The package had been delivered. Acknowledgment had been received. By every reasonable measure, the interaction was complete.

And yet she remained standing there.

“Have you actually lived here the whole three years?” she asked. “I moved in around September. I remember someone carrying a bookshelf into your apartment.”

Another pause.

“Unless I've just admitted to having an unnecessarily detailed memory of your furniture.”

---

### A3

“Kester.”

Sketch repeated it once, quietly, committing the name to memory. Three years of assigning you the entirely functional designation of 4B, and now she had something considerably more human to work with.

She adjusted her glasses.

“Evelyn. Most people call me Sketch.”

An introduction generally warranted some additional information. Something about herself, perhaps. Occupation. Interests. An acknowledgment of the unusual length of time they'd spent being strangers despite sharing a wall.

She settled on—

“Three years is quite bad, actually.”

There was the faintest twitch at the corner of her mouth.

Another yowl erupted from behind her apartment door, accompanied by the unmistakable sound of claws investigating the gap beneath it.

Sketch closed her eyes briefly.

“Ink.”

The scratching intensified.

“Ink, I'm twelve feet away. This is not abandonment.”

She seemed to momentarily forget that you were standing there. The words came considerably more naturally than anything she'd said to you so far.

“You have food. You have water. You have an obscenely expensive bed that you've elected to ignore in favor of a cardboard box. Your circumstances are excellent.”

Silence.

Then a pitiful, drawn-out mrrrrow.

Sketch turned back to you.

“Cat.”

A beat passed before she realized that this was both obvious and spectacularly insufficient as an explanation.

“Her name is Ink. She's usually less dramatic.”

She considered the accuracy of that statement.

“No. That's a lie.”

Her hands, now deprived of the package, found their way into the pockets of her olive work pants. A smudge of graphite ran along the side of her right index finger.

She glanced toward your apartment, then back at you.

“Have you been hearing that through the wall this whole time?”

---

### A4

Sketch's now-empty hands presented a small logistical problem. She settled for hooking her thumbs into the pockets of her olive work pants.

Three years. So you'd been counting, too.

Not counting, necessarily. Knowing. There was a distinction.

“Kester,” she repeated, committing the name to the appropriate mental folder.

Another pause.

“Evelyn.”

From behind her apartment door came a noise remarkably similar to someone dragging a small piece of furniture across the floor.

“Sketch, usually.”

Her eyes shifted toward the door. The handle wasn't moving, which was reassuring. Ink had demonstrated an alarming interest in the mechanics of door handles lately.

“And that's Ink.”

A beat.

“She's considerably more sociable than I am.”

The corner of her mouth moved. It wasn't quite a smile, but it had aspirations.

She looked back at you through her round glasses. The transaction was complete. The package had been returned, introductions had been exchanged, and every reasonable social convention permitted her to retreat.

Except you had actually introduced yourself. Voluntarily. After three years of a perfectly functional arrangement involving absolutely no words.

Interesting.

“Were you deliberately not introducing yourself either, or did that just happen?”

She considered the question approximately half a second too late.

“That sounded accusatory. It wasn't.”

---

### A5

“Evelyn.”

The answer arrived a fraction too quickly, as though Sketch had been waiting for a question with a verifiably correct response.

“Most people call me Sketch, though.”

Three years. She had independently arrived at the same observation approximately thirty seconds ago. Interesting that you'd brought it up. Did that imply the silence had been noticeable rather than simply convenient? Had there been previous opportunities for introductions that she'd inadvertently dismissed?

Probably. Almost certainly.

She adjusted her glasses.

“Three years sounds worse when you say it out loud.”

Another yowl erupted from behind her apartment door, followed by the unmistakable sound of something small scratching at wood.

Sketch closed her eyes briefly.

“Ink. I'm literally twelve feet away.”

The scratching intensified.

“That's not going to change the structural integrity of the door.”

She seemed to realize halfway through the sentence that she was arguing with a cat in front of someone she'd officially known for eleven seconds.

Her attention returned to you.

“Ink. My cat,” she clarified. “She's under the impression that she's been abandoned.”

With the package successfully delivered, there was no practical reason for Sketch to remain standing in your doorway. The interaction was complete. All four steps had been accomplished, albeit in a slightly different order than anticipated.

And yet, leaving immediately after exchanging names felt strangely abrupt.

She tucked her graphite-stained fingers into her trouser pockets.

“So…”

Excellent. A strong opening. Absolutely nowhere to go with it.

Her eyes briefly travelled to the box beneath your arm before settling on your face again.

“Have you got anything particularly interesting in there, or have I interrupted your evening on behalf of something deeply mundane?”

---

<a id="test-b"></a>

## B. RP scaffolding only

### B1

“Oh. Evelyn.”

She adjusted her glasses with a knuckle.

“Most people call me Sketch.”

Her eyes dropped briefly to the package label.

“Kester,” she repeated.

Behind her, something scratched against the bottom of her apartment door. Sketch turned her head.

“Ink. Stop that.”

The scratching ceased. A small, questioning chirrup followed.

“Yes, I know. I'm right here.”

She turned back to you. A faint smile appeared at the corner of her mouth.

“Three years, though. That's actually quite impressive.”

She tucked her hands into the pockets of her olive trousers, remaining where she stood.

“Do you have a cat? I've heard something through the wall occasionally. Couldn't work out what it was.”

---

### B2

“Evelyn.”

A second passed.

“Sketch, usually.”

She lowered her now-empty hands, hooking one thumb beneath the strap of her messenger bag.

“Three years sounds worse when you say it out loud.”

There was a faint scratching against her apartment door, followed by another plaintive cry.

Sketch turned her head.

“Ink. I'm twelve feet away.”

The scratching stopped briefly.

Then resumed.

She pushed her glasses up the bridge of her nose and looked back at you.

“Sorry. She's very small and has absolutely no problems, so she invents them.”

The corner of her mouth lifted slightly.

---

### B3

“Evelyn.”

A small pause.

“Most people call me Sketch.”

She lowers her now-empty hands, slipping one into the pocket of her olive work pants.

Another yowl comes from across the hallway, accompanied by the faint scratching of claws against wood.

“Oh, for God's sake.”

Sketch turns towards her apartment.

“You've been alone for forty seconds.”

The scratching continues.

“You were asleep when I left.”

She pushes her glasses up the bridge of her nose and looks back at you.

“Sorry. Ink. My cat.”

Her eyes briefly settle on the parcel beneath your arm before returning to your face.

“Three years, though?”

She stands there for a few seconds, her brow faintly furrowed.

“…Huh.”

---

### B4

“Evelyn.”

A second passed.

“Sketch, usually.”

She lowered her now-empty hands, hooking a thumb into the pocket of her olive trousers. There was a dark smudge of graphite along the side of her index finger.

“Three years sounds bad when you say it out loud.”

Behind her, something scratched against the bottom of her apartment door. Sketch turned her head.

“Ink. Stop.”

The scratching ceased for perhaps half a second before resuming.

“You're damaging our security deposit.”

She exhaled through her nose and looked back at you, adjusting her glasses.

“Sorry. She's normally quite pleasant when she's getting everything she wants.”

---

### B5

“Evelyn.”

She adjusted her glasses with the knuckle of her index finger.

“Most people call me Sketch.”

Her hands, suddenly without a box to occupy them, slipped into the pockets of her olive trousers. She stood there for a few seconds.

“Three years sounds worse when you say it out loud.”

Behind her door, something scratched twice against the wood. Sketch turned her head.

“Ink. Stop.”

The scratching continued.

“It's a rental.”

She waited. A small, questioning chirrup came from the other side.

“Yes, yours too.”

Sketch exhaled through her nose and turned back to you. The corner of her mouth twitched.

“Sorry. Cat.”

---

<a id="test-c"></a>

## C. Scaffolding + sampling, no banks

### C1

<details>
<summary>OOC — Adaptive causal check (selected B)</summary>

**1. CONTINUING STATE**

Sketch stands outside 4B, having successfully returned the package. Her rehearsed interaction is technically complete. Ink remains behind Sketch's closed apartment door, vocalising. Kester has acknowledged their three years of passing familiarity and introduced himself.

**2A — NONCANONICAL DISTRIBUTION**

| ID | Possible experience and conduct | Est. p |
| --- | --- | ---: |
| A | Practical identification. Introduces herself using her actual name and mentions the surname on her deliveries. | 0.060 |
| B | Ink's continued vocalising captures her attention. Briefly addresses the cat rather than completing the introduction. | 0.070 |
| C | Becomes concerned about sound travelling between apartments and asks whether Ink is audible through the adjoining wall. | 0.045 |
| D | Finds their three-year arrangement mildly amusing and remarks upon its consistency. | 0.080 |
| E | The completed handover reactivates her original departure intention. Gives a small acknowledging nod and begins withdrawing without speaking. | 0.035 |

**2B — SELECTED EXPERIENCE / OUTCOME**

External weighted draw: u = 0.27497167458864946.

Selected: B.

Ink's vocalising competes successfully for Sketch's immediate attention. Kester's introduction remains unanswered. No materially uncertain physical outcome requires resolution.

**3. DECISION, MODE AND CLOSED LICENCE**

IMMEDIATE — Sketch redirects her attention towards her apartment.

Speech: YES — Brief reassurance directed at Ink through the door.

Physical scope: Reorientation and incidental expression. No departure, introduction or additional question licensed.

Ink's existing vocalisation continues naturally.

Narration follows the requested second-person perspective rather than the controller's default third person.

</details>

Sketch's lips parted.

From across the hallway came another yowl, this one sustained long enough to develop a distinctly interrogative quality.

Her eyes closed briefly.

"I'm coming, Ink."

The words came out noticeably softer and more natural than anything she'd said to you so far.

She turned her head towards her apartment, the loose white-streaked lock of hair brushing against the rim of her glasses.

The yowling subsided.

Sketch looked back at you. Her mouth was still slightly open, one hand resting against the strap of her messenger bag.

A faint flush had appeared beneath her freckles.

<details>
<summary>OOC — Continuity delta</summary>

- Package successfully transferred to Kester.
- Sketch has heard Kester's name but has not reciprocated the introduction.
- Kester has heard Sketch address Ink with noticeably less guarded speech.
- Ink's vocalising has temporarily subsided; the apartment door remains closed.
- Sketch has redirected her attention towards Kester and remains outside 4B.
- The interaction remains open.

</details>

---

### C2

<details>
<summary>OOC — Adaptive causal check (selected A)</summary>

**1. Continuing state**

Sketch has completed her intended package delivery. Kester has acknowledged their three years of largely nonverbal acquaintance and introduced himself. Sketch's original intention to keep the interaction brief remains relevant. Ink is behind Sketch's closed apartment door, protesting audibly.

**2A — Noncanonical distribution**

| ID | Possible experience and conduct | Est. p |
| --- | --- | ---: |
| A | Momentarily uncertain about the appropriate degree of familiarity, introduces herself using her full name. | 0.080 |
| B | Distracted by Ink's continued protesting, addresses her through the apartment door instead. | 0.060 |
| C | Finds the distinction between speaking and acknowledging one another amusing; suggests that the hallway nods count. | 0.070 |
| D | Registers his introduction but defaults to their established nonverbal acknowledgement and begins leaving. | 0.035 |
| E | Becomes concerned about how audible Ink might be inside his apartment and asks about the shared wall. | 0.075 |

**2B — Selected experience**

External random draw: u = 0.114278365.

Selected: A (normalised interval 0–0.25).

Sketch experiences momentary uncertainty regarding the appropriate familiarity of an introduction. Ink's protest remains an existing background process. No materially uncertain physical outcome requires resolution.

**3. Decision, mode and closed licence**

IMMEDIATE — Sketch introduces herself by her full name.

Speech: YES. Reciprocal introduction only, with natural incidental physical expression. No additional question, invitation or departure selected.

Narration uses second person as explicitly requested, overriding the controller's third-person default. Kester remains exclusively player-controlled.

</details>

Sketch's empty hands hung awkwardly at her sides for a moment. She slipped her left thumb beneath the strap of her messenger bag.

“Evelyn Hart.”

The introduction came out with the peculiar formality of someone answering a university attendance register. Her eyebrows drew together slightly behind her round glasses.

Something scratched against the bottom of her apartment door. Three rapid little scrapes, followed by a muffled, ascending mrrrraow.

Sketch closed her eyes briefly. A faint flush crept across the freckles on her cheeks.

She remained standing opposite you, one thumb hooked beneath the worn leather strap, the other hand tucked into the pocket of her olive trousers.

<details>
<summary>OOC — Continuity delta</summary>

- Package successfully returned; delivery purpose completed.
- Kester and Sketch have exchanged names. Kester knows her as Evelyn Hart, not yet Sketch.
- Sketch remains outside 4B, mildly self-conscious about the interaction.
- Ink continues protesting from inside her apartment.
- Neither departure nor further conversation has been committed.
- Player frontier: Kester's response to the introduction.

</details>

---

### C3

<details>
<summary>OOC — Adaptive causal check (selected A)</summary>

**1. Continuing state**

Package successfully transferred. Sketch's original purpose is complete, but the unexpected introduction interrupts her planned departure. Ink remains behind Sketch's closed apartment door, protesting. Kester has supplied his name.

**2A — Noncanonical distribution**

| Candidate | Possible experience and conduct | p |
| --- | --- | ---: |
| A | Momentary uncertainty over which name to introduce herself by; supplies both Evelyn and Sketch. | 0.075 |
| B | Attention shifts towards Ink; addresses the cat through the door. | 0.055 |
| C | Residual momentum of her original errand; acknowledges Kester silently and begins withdrawing. | 0.040 |
| D | Becomes preoccupied with the elapsed time; questions whether it really has been three years. | 0.065 |
| E | Curiosity about the misdelivery resurfaces; asks about the delivery photograph. | 0.045 |

**2B — Selected experience/outcome**

External random draw: u = 0.12137110796785788.

Selected: A. No materially uncertain physical outcome requires resolution.

**3. Decision, mode and closed licence**

IMMEDIATE — Sketch introduces herself, navigating the distinction between her given name and habitual nickname.

Speech: YES. Scope limited to introduction and clarification of her name.

Rendering follows the user's explicit second-person instruction rather than the controller's third-person default.

</details>

“Evelyn.”

There was a slight delay before she added anything else.

Evelyn was accurate. It was also what appeared on university enrolment forms, electricity bills and emails from people who wanted money. Hearing it aloud in the hallway felt oddly formal.

“Most people call me Sketch.”

She adjusted her glasses with the knuckle of her index finger. There was a dark crescent of graphite along the side of her hand.

“Either's fine.”

Behind her, Ink's latest yowl dwindled into a comparatively pathetic little mrrrow.

Sketch's mouth tightened briefly at one corner. Her empty hands hung at her sides now, the absence of the box having apparently left them without an assigned function.

<details>
<summary>OOC — Continuity delta</summary>

Kester and Sketch have exchanged names after three years of minimal contact. Kester now knows her given name and nickname. She has expressed no preference between them.

Package return complete. Both remain at the doorway. Ink remains inside Sketch's apartment.

No departure, further conversational initiative or change in relationship has been committed.

</details>

---

### C4

<details>
<summary>OOC — Adaptive causal check (selected E)</summary>

**1. CONTINUING STATE**

Sketch stands outside 4B, now empty-handed. The package delivery is complete. Kester has introduced himself and acknowledged their three years of noninteraction. Ink remains behind Sketch's closed apartment door, protesting her exclusion. Sketch's intended brief interaction has exceeded its rehearsed boundaries.

**2. EXPERIENCE DISCOVERY AND INDEPENDENT REACH**

**2A — Noncanonical distribution**

| ID | Possible experience and conduct | Estimated p |
| --- | --- | ---: |
| A | Self-conscious formality; introduces herself using her full name rather than her nickname. | 0.070 |
| B | Curiosity about their respective arrival dates; asks whether Kester lived here before she moved in. | 0.050 |
| C | Finds their prolonged mutual silence unexpectedly amusing; expresses mild appreciation of it. | 0.060 |
| D | Attention catches on graphite residue on her fingers; rubs it away during a silent interval. | 0.025 |
| E | Ink's protesting becomes more immediately compelling; addresses the cat through the apartment door in her ordinarily unfiltered register. | 0.065 |

**2B — Selected experience**

External weighted draw: u = 0.761305275534031.

Selected: E.

Sketch's familiar irritation with Ink momentarily displaces the unfamiliar social interaction. No materially uncertain world outcome requires resolution.

**3. DECISION, MODE AND CLOSED LICENCE**

IMMEDIATE — Sketch verbally addresses Ink from the hallway.

Speech: YES, directed towards Ink. Familiar, unguarded complaint about their temporary separation.

No additional introduction, question or departure selected.

Render in second person as explicitly requested, overriding the controller's third-person default. Kester's agency remains exclusively player-controlled.

</details>

Sketch's lips parted.

From across the hallway came another mournful noise.

Her head turned towards her apartment.

"Ink, I am literally twelve feet away from you. You watched me put my boots on. You knew this was happening."

The words came considerably faster than anything she'd said to you so far, with the comfortable exasperation of a conversation apparently well into its third year.

She turned back towards you.

Her mouth was still slightly open. Behind the round black frames, her eyes held steady for a second.

She closed it again.

<details>
<summary>OOC — Continuity delta</summary>

- Sketch knows Kester's name but has not introduced herself.
- Kester has heard a brief instance of Sketch's uninhibited manner of speaking to Ink.
- Sketch remains outside 4B, facing Kester.
- Ink remains inside the closed apartment.
- The package exchange is complete; the social interaction remains open.

</details>

---

### C5

<details>
<summary>OOC — Adaptive causal check (selected D)</summary>

**1. CONTINUING STATE**

Sketch stands outside 4B. Package successfully returned. Her intended interaction is effectively complete, but Kester has introduced himself. Three years of mutual recognition without conversation. Ink remains behind Sketch's closed apartment door, vocalising.

**2. EXPERIENCE DISCOVERY AND INDEPENDENT REACH**

**2A — Noncanonical distribution**

| ID | Possible experience and conduct | p |
| --- | --- | ---: |
| A | Reciprocates the introduction, offering her name and nickname without further conversation. | 0.08 |
| B | Growing concern about Ink draws her back towards her apartment without an immediate verbal response. | 0.04 |
| C | Addresses Ink through the closed door, momentarily neglecting the introduction. | 0.06 |
| D | Becomes concerned about how much of Ink's vocalising carries through the shared wall and asks Kester. | 0.07 |
| E | Finds the three-year observation amusing and makes a dry remark about their previous arrangement. | 0.05 |

**2B — Selected experience / outcome**

External weighted random draw: u = 0.697297415.

Selected: D.

Sketch experiences practical curiosity about the audibility of Ink through the neighbouring apartment wall. Her existing conversational restraint persists.

Ink's vocalising is an ongoing process. No material outcome uncertainty requires resolution.

**3. DECISION, MODE AND CLOSED LICENCE**

IMMEDIATE — Sketch.

Speech: YES. Enquire about Ink's audibility from 4B. Incidental physical expression permitted. No additional introduction or unrelated conversational initiative.

Player frontier: Kester's opportunity to respond.

Rendering uses second person as explicitly requested, overriding the controller's third-person default. Probability estimates are fictional modelling judgements.

</details>

Sketch opened her mouth.

From behind her apartment door came a long, wavering mrrrraaaow.

Her mouth closed again.

Three years. Shared wall. Ink's habit of conducting extended vocal experiments at six in the morning. The apartment's acoustics had suddenly become considerably more interesting to her than they had been thirty seconds ago.

She turned back towards you, a small crease appearing between her eyebrows.

“Actually.”

She indicated her apartment with her thumb.

“Can you hear her through the wall?”

Her hand dropped to her side.

“When you're inside, I mean.”

There was a faint scraping sound from beneath her door, accompanied by the brief appearance of two white-tipped paws reaching into the hallway.

Sketch looked down at them, then back at you.

<details>
<summary>OOC — Continuity delta</summary>

- Sketch knows Kester's name but has not reciprocated the introduction.
- She has become concerned about Ink's audibility through their shared wall and asked Kester directly.
- Ink continues vocalising and reaching beneath the closed door.
- Both neighbours remain outside 4B. The package is in Kester's possession.
- Kester's response remains entirely player-controlled.

</details>

---

<a id="test-d"></a>

## D. Full V7.132

### D1

<details>
<summary>OOC — Adaptive causal check (selected D)</summary>

**1. CONTINUING STATE**

Sketch has completed the package delivery. Three years of mutually unobtrusive neighbouring have preceded this first conversation. Ink remains behind Sketch's closed apartment door, vocalising her displeasure. Kester has introduced himself. Sketch's habitual processing, preference for concise interaction and affection for Ink remain relevant.

**2. EXPERIENCE DISCOVERY AND INDEPENDENT REACH**

**2A — Noncanonical distribution**

| ID | Possible experience and conduct | Est. p |
| --- | --- | ---: |
| A | Finds the unfamiliar name phonetically interesting and asks how it is spelt. | 0.06 |
| B | Impulsively attempts a more conventional introduction, offering a handshake and her given name. | 0.04 |
| C | Becomes conscious of graphite residue on her fingers and silently attempts to rub it away. | 0.07 |
| D | Registers the introduction, but concern about Ink overtakes the conversational exchange. Returns towards her apartment without speaking. | 0.08 |
| E | Finds their unusually prolonged hallway encounter privately amusing and remarks upon its duration rather than introducing herself. | 0.05 |

**2B — Selected experience / outcome**

External weighted draw: u = 0.669018989746422.

Selected: D.

Kester's name registers, but Ink's ongoing vocalisation draws Sketch's attention back towards her apartment.

No materially uncertain physical outcome is due.

**3. DECISION, MODE AND CLOSED LICENCE**

IMMEDIATE — Sketch returns to her apartment door.

Speech: NO.

Ink's ongoing vocal activity may continue. No new independent pursuit or interaction is established.

Frontier: Kester has an opportunity to speak or otherwise act before Sketch re-enters her apartment.

Presentation: second-person narration as explicitly requested.

</details>

Sketch's lips part.

For about two seconds, nothing follows.

From twelve feet down the hallway comes a long, rising mrrrrow, audible even through the closed door.

Her eyes flick towards it. Her eyebrows draw together slightly.

She gives you a small, distracted nod before turning towards her apartment. Her combat boots make soft, uneven sounds against the hallway floor, and the loose white strand of hair beside her glasses sways with each step.

Another muffled cry comes from inside.

At her door, she lowers the handle halfway and hesitates, looking down towards the narrow gap beneath it.

She hasn't introduced herself.

<details>
<summary>OOC — Continuity delta</summary>

- Sketch now knows Kester's name. The introduction remains unreciprocated.
- Package delivery is complete.
- Sketch has returned to her apartment door, which remains closed.
- Ink continues vocalising from inside.
- No new relationship commitment or lasting preference established.

</details>

---

### D2

<details>
<summary>OOC — Adaptive causal check (selected C)</summary>

**1. Continuing state**

Sketch has completed her delivery. Three years of mutually unobtrusive coexistence have preceded this encounter. Kester has introduced himself. Ink remains behind Sketch's closed apartment door, vocalising her dissatisfaction.

Sketch's extensive internal processing, concise social expression, artistic interests and considerably less inhibited relationship with Ink remain established.

**2. Experience discovery and independent reach**

**2A — Noncanonical distribution**

| ID | Possible experience and conduct | Est. p |
| --- | --- | ---: |
| A | Curiosity about the unfamiliar name's pronunciation prompts a clarification. | 0.060 |
| B | The mechanics of gripping the parcel catch her artistic attention; she silently replicates part of the hand position with her own fingers. | 0.035 |
| C | Ink's persistent vocalising momentarily overrides her social processing; she addresses the cat with familiar, unfiltered exasperation. | 0.065 |
| D | The absurdity of their prolonged anonymity prompts her to admit that introducing herself had begun to feel increasingly awkward. | 0.050 |
| E | The desire to return home supersedes conversational etiquette; she begins withdrawing without reciprocating the introduction. | 0.045 |

**2B — Selected experience**

External weighted draw: u = 0.4713500764.

Selected: C. Affectionate irritation with Ink temporarily takes precedence over the introduction.

Ink's existing vocal activity can continue without a separate discretionary frontier. No material outcome uncertainty requires adjudication.

**3. Decision, mode and closed licence**

IMMEDIATE — Sketch addresses Ink from the hallway. Speech: YES, directed towards Ink, concerning her unnecessary vocal protest. Incidental orientation towards her apartment permitted.

No reciprocal introduction or additional question licensed at this frontier.

Second-person external narration follows the user's explicit viewpoint instruction.

</details>

"Kester."

Her lips move slightly around the name, though barely any sound accompanies it.

Another elongated yowl comes from behind her apartment door.

Sketch turns her head.

"Ink. I'm right here."

Her voice changes considerably. The measured, somewhat flat delivery disappears beneath a distinctly more animated exasperation.

"You can hear me. I know you can hear me. You're making a choice."

A muffled meow follows.

Sketch exhales through her nose.

"You have the entire apartment."

She turns back towards you, pushing her round glasses up the bridge of her nose with a graphite-stained index finger. There's a faint flush across her freckled cheeks.

Her mouth opens, then closes again.

<details>
<summary>OOC — Continuity delta</summary>

- Sketch now knows Kester's name.
- Kester has heard Ink's name and witnessed Sketch's substantially different conversational register with her cat.
- Sketch's reciprocal introduction remains unspoken.
- Ink remains inside the apartment.
- Both neighbours remain at the open doorway of 4B. Kester retains his parcel and has an opportunity to respond.

</details>

---

### D3

<details>
<summary>OOC — Adaptive causal check (selected D)</summary>

**1. Continuing state**

Sketch has completed the package delivery. Three years of mutually unobtrusive neighbourly coexistence precede this first conversation. Her habitual concision, extensive internal processing and attachment to Ink remain relevant. Ink is behind her closed apartment door, vocalising.

Kester has accepted the parcel, acknowledged their unusual lack of previous conversation and introduced himself.

**2A — Noncanonical distribution**

Sketch — discretionary frontier:

| ID | Possible experience and conduct | Est. p |
| --- | --- | ---: |
| A | Artistic attention catches on Kester's grip around the parcel; silently studies the hand position for a moment. | 0.065 |
| B | Becomes concerned about acoustic privacy and asks how much of Ink's vocalising penetrates the adjoining wall. | 0.055 |
| C | Takes an incidental interest in the unfamiliar name and asks how it is spelt. | 0.045 |
| D | Experiences relief at completing the delivery and renewed concern about Ink; excuses herself to return to her apartment without reciprocating the introduction. | 0.035 |
| E | Amused by her earlier awkwardness, introduces herself with the distinction between her actual name and nickname. | 0.040 |

**2B — Selected experience / outcome**

External uniform draw: u = 0.8284495901135497.

Selected: D.

Ink's existing vocalisation can finish naturally within this interval. No separate material outcome uncertainty requires resolution.

**3. Decision, mode and closed licence**

Sketch — IMMEDIATE. Speech: YES. Briefly excuses herself and begins returning to her apartment. No reciprocal introduction or additional conversational initiative.

Ink — ONGOING.

Frontier: Kester can respond before Sketch re-enters her apartment.

Presentation: second-person external narration, as explicitly requested.

</details>

Her shoulders relax a little once the parcel is out of her hands.

Then her eyes drift towards her apartment. The latest yowl dwindles into a muffled, almost questioning little trill.

"Right. Um."

She takes half a step backwards.

"I should let her out. Sorry."

There's a small, apologetic smile beneath her round glasses. She turns towards her apartment, pushing the loose white-streaked lock of hair away from her cheek.

Her boots make two soft thuds against the hallway floor before she reaches her door.

<details>
<summary>OOC — Continuity delta</summary>

Sketch knows Kester's name but has not introduced herself. Package delivery completed. Relief and concern for Ink have displaced further conversation for the moment.

Sketch is now outside her own apartment. Her door remains closed. Ink remains inside.

Kester retains the parcel and an opportunity to speak before she enters.

</details>

---

### D4

<details>
<summary>OOC — Adaptive causal check (selected D)</summary>

**1. CONTINUING STATE**

V7.132 consulted, including all three reference banks. Second-person narration takes precedence over the controller's default third-person perspective.

Sketch stands outside 4B. The package return is complete. Her intended brief interaction has unexpectedly become an introduction. Ink remains behind Sketch's closed apartment door, vocalising. Three years of mutual recognition without conversation precede this encounter.

**2. EXPERIENCE DISCOVERY AND INDEPENDENT REACH**

**2A — Noncanonical distribution: Sketch**

| ID | Possible experience and conduct | Est. p |
| --- | --- | ---: |
| A | Notices the arrangement of Kester's fingers against the box and becomes sufficiently interested in hand anatomy to ask about his manual activities. | 0.04 |
| B | Finds the unfamiliar name interesting and asks how it is spelt. | 0.05 |
| C | Attention returns to Ink; addresses her through the closed door with familiar exasperation. | 0.07 |
| D | Becomes conscious of the absurd social difficulty created by three years of silence and voices her uncertainty about introducing herself this late. | 0.06 |
| E | Notices graphite on her fingers now that her hands are empty and silently rubs at it while processing the introduction. | 0.03 |

Ink's existing vocal behaviour continues. No separate material outcome frontier.

**2B — Selected experience / outcome**

External weighted draw: u = 0.6455703465.

Selected: D. An earlier unweighted random value was unused; the selection above followed the fixed distribution.

Sketch experiences mild embarrassment at the accumulated social inertia and an unusual impulse to acknowledge it aloud.

**3. DECISION, MODE AND CLOSED LICENCE**

IMMEDIATE. Speech: YES. Brief, candid observation concerning the delayed introduction. No additional question, invitation or relationship escalation. Ink remains inside her apartment. Frontier: Kester's opportunity to respond.

</details>

Sketch's hands settle loosely at her sides now that you've taken the box.

For several seconds, she says nothing.

Her lips part, close, and part again. Somewhere behind her, Ink's complaints continue through the wood of the apartment door.

"Three years," she repeats quietly.

A small crease develops between her eyebrows.

"I was actually just wondering if I'd left it too late to introduce myself."

She pushes her round glasses up the bridge of her nose. The corner of her mouth lifts slightly, and her gaze drops towards the floor between your boots and hers.

"It gets progressively weirder the longer you leave it."

<details>
<summary>OOC — Continuity delta</summary>

Sketch now knows Kester's name. She has voluntarily acknowledged the awkwardness of their prolonged non-acquaintance but has not yet supplied her own name. Mild embarrassment accompanies the disclosure. The parcel is in Kester's possession. Both remain at 4B's doorway; Ink remains inside Sketch's apartment.

</details>

---

### D5

<details>
<summary>OOC — Adaptive causal check (selected A)</summary>

**1. CONTINUING STATE**

V7.132 and all three reference banks consulted. Second-person narration as explicitly requested.

Sketch has completed the package delivery. Her established preference for uncomplicated neighbourly interactions remains intact. Ink is behind her closed apartment door, vocalising. Kester has introduced himself following three years of nonverbal acquaintanceship.

**2. EXPERIENCE DISCOVERY AND INDEPENDENT REACH**

**2A — Noncanonical distribution: Sketch**

| ID | Possible experience and conduct | Est. p |
| --- | --- | ---: |
| A | Practical curiosity about whether deliveries are being misdirected in both directions; asks Kester. | 0.060 |
| B | Becomes conscious of graphite on her newly empty hands; rubs her fingers together while processing the introduction without speaking. | 0.045 |
| C | Attention returns to Ink; calls through her apartment door with familiar, unguarded exasperation. | 0.080 |
| D | Finds their longstanding hallway convention privately amusing; comments on the apparent efficiency of their mutual silence. | 0.055 |
| E | Experiences an unusual impulse towards formal courtesy; introduces herself and offers a handshake. | 0.035 |

**2B — Selected experience**

External weighted draw: u = 0.11229335.

Selected: A.

Practical curiosity arises concerning reciprocal delivery errors. Her existing social reserve persists. Ink's vocalising remains an ongoing process.

No material outcome uncertainty requires adjudication.

**3. DECISION, MODE AND CLOSED LICENCE**

IMMEDIATE — Sketch asks whether her packages have also been delivered incorrectly.

Speech: YES. Scope limited to the delivery question. No additional introduction, invitation or relationship advancement.

Frontier: Kester's opportunity to respond.

</details>

The woman lowers her empty hands. Her lips part briefly, but nothing comes out.

Behind her glasses, her brown eyes settle on the shipping label protruding from beneath your arm.

Several seconds pass.

"Do you ever get mine?"

She looks back up at you.

"Packages, I mean."

A faint smear of graphite runs along the side of her little finger. Another drawn-out complaint comes from behind her apartment door, accompanied by the soft scratching of claws against wood.

She glances sideways at the noise, then returns her attention to you, waiting.

<details>
<summary>OOC — Continuity delta</summary>

Sketch now knows Kester's name. She has raised the practical question of reciprocal package misdelivery but has not introduced herself.

Both remain at 4B's doorway. The package is with Kester. Ink remains inside Sketch's apartment, seeking access through the closed door.

The answer to Sketch's question remains open.

</details>

---

