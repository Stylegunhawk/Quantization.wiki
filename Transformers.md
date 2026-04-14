Wow ! Lots to Learn
Started with encoder : self attention FFN(MLP) + middle layer Add + Normalization
Consise info  about encoder
-  self attention to my understanding - current token look at all token (global). - QKV : most imp here (started my journy from turboquant paper)- to understand it i had to start from the basic - not a linear path 👍 
-  FFN better understand the token with different vectors ? - i suppose (MoE concept / multimodality - blogs from hugging face and nividia )


decoder - masked self attention layer 
rest same --""--

"""
Self-Attention  → figures out WHICH tokens are relevant
                  (mixing / routing information between tokens)

FFN             → takes that mixed representation and
                  TRANSFORMS it deeper — per token, independently

FFN is like a "knowledge store" — it's where most of the
world knowledge is believed to live in the model's weights

"""
This was my basic understanding - take no offense if somethings are misleading/ not true : - write a comment (if u can do in github wiki - i suppose )
Have a nice day
 