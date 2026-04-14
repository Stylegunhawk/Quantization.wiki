MoE mostly in  MLP(Feed forward network )- used a routing gateway for experts : nvidia blog about mistral 8x7b model - having 8 experts - with 32 transformers each - 2 experts per token 
-- various routing algo avaiable
--tricks for equal token distribution - load balancing 
--used for less computation and fast token response : scaling (experts add more parameters )
--still an emerging tech

DenseModels - not routing base : full network are used - more effective - hard/expensive to train ,hard to scale 
<img width="1274" height="982" alt="image" src="https://github.com/user-attachments/assets/1d1fb718-d3c7-4859-9e71-e46720a58b8e" />


reference link : https://huggingface.co/blog/moe