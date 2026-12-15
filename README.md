![minitr · Field notes](./horizon.svg)

I’m curious about what happens between a model making a decision and a program doing the work. These days I’m exploring **Agent Runtime** and **AI Infra**, mostly through small experiments in Go.

### Questions on my desk

- **Agent Runtime** · If a tool finishes just as an agent crashes, how can the agent resume without doing the same work twice?
- **AI Infra** · When a request slows down, how much time went into the queue, model inference, and tool calls?
- **Developer tools** · What’s the smallest example I can leave behind so someone else can reproduce a bug?

---

最近在学着用 Go 拆解智能体的运行过程。我喜欢从一个具体的故障开始，沿着一次请求往回找，再把理解写成可以反复运行的小实验。
