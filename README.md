\# slm-journey



I run an automation agency and I want to build small language models.

Problem: 2 weeks ago I didn't know what backprop was.



So this repo is me learning it properly. I watch a Karpathy video, code along,

then close everything and rebuild it from memory in a fresh notebook.

If I can't rebuild it, I don't move on.



\## what's done



\*\*01\_micrograd\*\*: tiny autograd engine + a small neural net, all from scratch.

Got stuck for a while because my backward() was indented inside build()

and every gradient came out 0. Final loss 0.0065.



\*\*02\_makemore\_bigram\*\*: generates names one character at a time.

Built it twice: once by just counting letter pairs (loss 2.454),

once as a neural net trained with gradient descent (loss 2.48).

Both spit out the same weird names, which was the whole point. cexze. konimittain.



\## next



makemore MLP → GPT from scratch → fine-tuning real small models → shipping one to a client.



Updating this as I go.

