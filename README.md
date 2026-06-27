## Custom Architecture MoE LLM 
### Inspiration
When I was younger, I was obsessed with *AntsCanada* a YouTube channel documenting the lives of different ant colonies. My strongest memory was how efficient ant colonies were, with all ants working in unison. And how there were specialized classes of ants instead of one ant trying to do everything: 
- supersized ants for moving larger pieces of food
- large soldier ants for defense and offense
- smaller worker ants that forages for food gathering

With this thought in mind, I wanted to apply my architecture idea (with the addition of specialized workers) to LLMs, which I had always wanted to learn about (and now with an idea for a custom architecture that I wanted to implement). After a bit of research I found out my thought process was very similar to MoE, which is a neural network architecture where a *router* directs tasks to specialized sub-networks *experts*

In a traditional LLMs, every single parameter is used for every single word processed which is incredibly inefficient. Inspired by the specialization of an ant colony, I wanted to build an architecture where:
*   **The Router:** Acts as the queen, evaluating an incoming word token and instantly deciding which specialist is best equipped to handle it.
*   **The Experts:** Acts as the classes of ants, banks of independent, parallel feed-forward networks where *Expert 1* specializes in syntax and punctuation, *Expert 2* handles verbs and logic, and *Expert 3* used for nouns only waking up when their class is called upon

This project is my documentation to connect my childhood to current trends in machine learning and data science, by building a specialized language models using a consumer grade gpu


### Coding LLMs From Scratch
[Video Tutorials For Coding LLMs](https://magazine.sebastianraschka.com/p/coding-llms-from-the-ground-up)

### Constraints
- Training only on 8gb of VRAM (consumer grade 4060ti running on a local machine)

### Method


#### *Research*
How a LLM Works:
- [LLM Architecture](https://medium.com/thinking-sand/a-guide-to-large-language-models-for-non-techies-2b2ac152ccc8)

How A MoE Works:
[Visual Guide to Mixture of Experts](https://newsletter.maartengrootendorst.com/p/a-visual-guide-to-mixture-of-experts)
[Mixture of Experts: Use Cases and Applications](https://www.datacamp.com/blog/mixture-of-experts-moe)
[Mixture of A Million Experts (MoME): Key Concepts Explained](https://www.datacamp.com/blog/mixture-of-million-experts)