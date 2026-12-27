<div align="center">

<img src="docs/images/cover.webp" width="100%" alt="LLM Chat in the Terminal cover with a sample of its code">

# LLM Chat in the Terminal

**A command-line AI assistant that can search the web**

<img src="https://img.shields.io/badge/Node.js-339933?style=flat-square&logo=nodedotjs&logoColor=white" alt="Node.js">
<img src="https://img.shields.io/badge/Groq-F55036?style=flat-square" alt="Groq">

</div>

---

## Features

- Chat with Llama 3.3 70B through Groq
- The model asks for a web search when it needs one, and Tavily runs it
- Keeps the conversation until you type `exit`

## Run locally

```bash
git clone https://github.com/imamhossenbu/llm_invoke.git
cd llm_invoke
```

Create a `.env` file with your own values:

```env
GROQ_API_KEY=
TAVILY_API_KEY=
```

Then start it:

```bash
npm install
npm start
```
