# Living World RP Controller · V258

[**System prompt**](SYSTEM_PROMPT.txt) · [Five-way comparison](V7.132_vs_V258.md) · [Echidna, 11 turns](V258_Echidna.md) · [Lady Veyra, 7 turns](V258_Veyra.md)

I wanted NPCs I could get to know without being able to predict their next line. The controller gives them room to pursue their own interests, get sidetracked and come back to something you said several turns ago. You retain control of your character.

## Using it

I use **GPT-6.2 Sol High in ChatGPT** with Python available. The complete instructions, reference banks and selection code are in [SYSTEM_PROMPT.txt](SYSTEM_PROMPT.txt).

1. Attach the file to your chat or add it to your Project. Use one controller version at a time.
2. Supply your character card, setting and opening, or continue an existing RP.
3. Tell the model which character you control. For example, I use an instruction along these lines.

> Consult the attached SYSTEM_PROMPT.txt before every RP continuation and use it as the governing controller. I control Kester. Write in second person. Preserve the existing scene and wait for my next message.

The reply includes an out-of-character check, the fiction and a short record of what changed. The check can spoil the surprise. In the transcripts here, expand the notes above each reply to see the alternatives and the draw.

For SillyTavern or other frontends, keep the whole file available to the model. If the model can't run Python, you can have your frontend draw from the fixed options and feed the result back before writing the scene. Without a random tool the controller calls the selection approximate. I haven't benchmarked other models or a native ST preset.

## What's changed since V7.132?

V7.132 already used random selection, inspired by [Verbalized Sampling](https://arxiv.org/abs/2510.01171). I kept seeing familiar options turn up under different explanations. V258 changes how the model finds possibilities, how it weights them and how it performs the one it picks.

| Count | [V7.132](https://github.com/tryhardapple/GPT-6-Living-World-RP-Controller/blob/bd79aacbb7af99156d4e83a67c1e014bd3acfaa5/SYSTEM_PROMPT.txt) | V258 |
|---|---:|---:|
| Reference entries | 3,372 | 150 |
| Reference tokens | 37,466 | 4,776 |
| Remaining tokens | 7,837 | 8,685 |
| **Full prompt** | **45,303** | **13,461** |

Counted using o200k_base. The 70% saving applies to the prompt itself. Per-turn checks still use context and output tokens. V258 is roughly the number of revisions since I started with GPT-5.6, including drafts that kept the same version number.

### How an NPC gets a turn

- **ONGOING** carries an activity or decision forward. Everyone in a group has their own attention and timing. Speaking in a room doesn't automatically prompt a response from everyone present.
- **EVERYDAY** gives an open choice five distinct possibilities. At least three must have a distinctive effect on what the character actually does. Those get weight 8, the others 1. At most one can ask the player for something and at least two don't address them.
- **WEIGHTED** gives each live goal a share first, then divides it among ways to pursue that goal. Three ways of getting information can share 60% between them. A passing interest can become important enough to change the next decision.

The model predicts five obvious continuations and seven familiar attempts at originality before looking elsewhere. Python deals five pairs of starting ideas. The model chooses relevant references freely and checks for repeated actions before the draw. Only the selected attempt enters the fiction. Material uncertainty about its success is resolved separately.

The character can stumble, correct themselves or get it right in their own way. The scene stops at the next meaningful opportunity for the player to act. An unanswered question can stay unanswered.

## Read the tests

| File | What to look for |
|---|---|
| [Sketch comparison](V7.132_vs_V258.md) | Five runs each with the card alone, general instructions, sampling without banks, full V7.132 and full V258. Includes the original opening and all 25 replies. |
| [Echidna's garden](V258_Echidna.md#turn-4) | Her interest in the stranger's expectations begins to affect the odds on turn four. Follow it through the conversation about dreams. |
| [Veyra's interrogation](V258_Veyra.md#turn-4) | She plays one of the prisoner's officers, gets distracted and later uses information he volunteered. |

These are examples from play. The probabilities are fictional estimates. Five rerolls illustrate recurring ideas and don't establish how often they'll occur in other chats.

## Adapting the human experience banks

[A](SYSTEM_PROMPT.txt#L249) covers attention and conduct, [B](SYSTEM_PROMPT.txt#L290) distinguishes motives, [C](SYSTEM_PROMPT.txt#L327) suggests ways to act on circumstances and [D](SYSTEM_PROMPT.txt#L396) covers execution, mistakes and repair.

For instance, [A06](SYSTEM_PROMPT.txt#L258) and [C04](SYSTEM_PROMPT.txt#L334) led to checking door numbers in [one run](V7.132_vs_V258.md#e1) and quietly meowing back at the cat in [another](V7.132_vs_V258.md#e4). Neither option won. It's worth comparing the losing options too.

If you're adapting the banks, I'd love to see an entry, the scene you tried it in and what happened across a few rerolls. Examples where it keeps producing the same behaviour are particularly helpful.
