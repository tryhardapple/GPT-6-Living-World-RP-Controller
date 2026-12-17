# Living World RP Preset — V258 | GPT-6.2

A system prompt I've been developing for roughly four months (258 revisions) with the primary aim of making RP on GPT much less predictable, whilst improving character individuality and reducing AI slop.

- [System prompt](SYSTEM_PROMPT.txt)
- [V7.132 vs V258 — 25 regenerations across five configurations](V7.132_vs_V258.md)
- [Sustained RP — Echidna (11 turns)](V258_Echidna.md)
- [Sustained RP — Lady Veyra (7 turns)](V258_Veyra.md)
- [Analysis of the RP examples and methodology](V258_Three_Scene_Review.md)

## What I'm trying to achieve

Most RP prompts attempt to combat AI slop at the output level, i.e. banning particular phrases, reducing overly polished dialogue, therapy speech, etc. But after a while you can pretty much predict how the model is going to respond even if the dialogue and prose look slop free. The underlying narrative sequence is still predictable.

I've been trying to solve that further upstream, at the level of the actual possibilities the model generates in response to your input. I want characters to develop their own interests, pursue things that matter to them, get distracted, and do things I wouldn't have thought to write myself. Importantly, I want them to do all of that whilst remaining in character.

The controller primarily does this by:

- Generating genuinely distinct candidates using a reference library of human experiences, with substantially different associations across regenerations.
- Randomly selecting a candidate, with adaptive weighting according to the character's motivations and circumstances.
- Individualising the execution of that action, even if the candidate itself is quite conventional.

It also maintains world continuity and player agency. NPCs don't have to respond to every input, and an NPC who's already doing something doesn't need to make another decision just because you've spoken.

## How to use it

I've developed and tested the preset on GPT-6.2 Sol High in ChatGPT, with Python available.

1. Attach [SYSTEM_PROMPT.txt](SYSTEM_PROMPT.txt) to a chat or add it to a Project.
2. Provide the character card, scenario and opening (or continue an existing RP).
3. Specify which character you control. For instance:

> Consult the attached SYSTEM_PROMPT.txt before each RP continuation. I control Kester. Write in second person. Keep the existing scene as it stands and wait for my next message.

The preset is designed to present its OOC diagnostics in collapsible popovers where supported by the ChatGPT interface. This allows you to read the RP without immediately seeing the candidate possibilities, weights, selection and continuity record. Plain text diagnostics can also be used.

This is currently a standalone system prompt rather than a native SillyTavern preset. If adapting it to ST or another frontend, you'll need to consider how the external randomisation is handled. Without a random tool the controller can only approximate the selection. I haven't tested other models extensively.

## Examples

### Sketch — regenerating the same response

The premise is fairly simple. A reserved art student returns a misdelivered parcel to her neighbour. Her cat is yelling behind her door, and the neighbour introduces himself after three years of just nodding at each other.

| Configuration | Main outcomes across five regenerations |
|---|---|
| Vanilla GPT | 5 introductions; 4 also address the cat. |
| Old controller, general RP instructions only | 5 introductions, all addressing the cat. |
| Old controller + random selection, no banks | 2 introductions, 2 responses to the cat, 1 question about the cat being audible through the wall. |
| Full V7.132 | 2 departures, 1 response to the cat, 1 comment about it being awkward to introduce herself, 1 question about deliveries. |
| Full V258 | 2 studies of her own hand, 2 expressions of appreciation for the existing arrangement, 1 acoustic experiment in the hallway. |

The actual candidates are considerably more interesting than this table alone suggests. V258 retains some of the old candidates but generates much more specific possibilities, e.g. quietly meowing back at her cat to test its response whilst slightly embarrassed that her neighbour is there, or trying to work out which apartment number the delivery driver would have been able to see first.

[Full comparison, including all 25 V258 candidates, recurring candidates and actual RP outputs](V7.132_vs_V258.md).

### Sustained RP — character motivations

I think the sustained RP examples better illustrate what makes the controller fun to actually use.

In [Echidna's garden](V258_Echidna.md#turn-8), I suggest I might be dreaming. Rather than explaining whether or not I am, she asks:

> "Do the people in your dreams ever know things you don't?"
>
> "Things you could actually learn from them, I mean."

This develops into a conversation about whether I can deliberately alter my expectations within my own dreams. Her interest in the subject develops throughout the RP and influences the weighting of later candidates. For once I'm having to actually think about how to respond.

In [Veyra's interrogation](V258_Veyra.md#turn-4), a commander interrogating a captured enemy general decides to impersonate one of his officers as a means of getting information from him. She gets distracted by his ridiculous performance, continues impersonating him for her own amusement, then later makes use of the information he inadvertently gave her.

[More detailed analysis of both examples](V258_Three_Scene_Review.md).

## Human experience library

The library is a particularly important part of the prompt. The idea is to get the model to draw on experiences and associations beyond the most salient ones for a particular character or situation.

| Bank | Purpose | Entries |
|---|---|---:|
| [A](SYSTEM_PROMPT.txt#L249) | Behaviour and attention | 36 |
| [B](SYSTEM_PROMPT.txt#L290) | Individual motivations and preferences | 32 |
| [C](SYSTEM_PROMPT.txt#L327) | Recombining circumstances with changes in behaviour | 64 |
| [D](SYSTEM_PROMPT.txt#L396) | Execution, mistakes and corrections | 18 |

The model predicts conventional continuations and familiar attempts at originality, then explores alternatives using randomised starting points and freely chosen bank references. The references themselves aren't randomly assigned. The same references can produce entirely different candidates across regenerations.

When a decision is fairly open (EVERYDAY), distinctive candidates get eight times the weighting of conventional candidates. When established motivations materially affect the decision (WEIGHTED), the relative weighting of those motivations is determined first and divided amongst the methods of pursuing them. This is important for sustained RP, where an NPC shouldn't suddenly stop caring about something just because an unrelated candidate is more creative.

## Token count

| | V7.132 | V258 |
|---|---:|---:|
| Bank entries | 3,372 | 150 |
| Bank reference tokens | 37,466 | 4,776 |
| Controller tokens (excluding banks) | 7,837 | 8,685 |
| Total tokens | 45,303 | 13,461 |

The prompt itself is approximately 70% smaller (counted with o200k_base). The actual instructions are slightly longer; the reduction came from reworking the banks. Per-turn diagnostics still consume tokens.

## For other prompt makers

I'd be particularly interested to see people adapt the human experience library concept into their own prompts. I suspect Opus/Fable would be suitable for adapting similar methodology, though this controller is written in a very GPT-specific way and the comparisons here are from GPT-6.2.

Perhaps as a community we can develop a collective human experience bank and refine it through testing on different models and prompts. If you're interested in the methodology, [the comparison](V7.132_vs_V258.md#how-the-reference-banks-contributed) illustrates how the same bank entries produce different candidates, and [the sustained RP analysis](V258_Three_Scene_Review.md) shows how adaptive weighting works.

[Original Reddit discussion](https://www.reddit.com/r/SillyTavernAI/comments/1ylfgac/killing_ai_slop_with_dynamite_this_time_much_less/).
