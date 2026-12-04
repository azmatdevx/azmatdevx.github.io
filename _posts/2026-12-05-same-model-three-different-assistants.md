---
layout: post
title: "Same model, three different assistants"
description: "GPT 6.1 in ChatGPT, GitHub Copilot and an internal RAG system can behave like three assistants, because each one wraps the model differently."
date: 2026-12-05 02:58:46 +0400
author: azmat
tags: [AI, Engineering]
image: '/images/model-assistant.webp'
featured: false
toc: false
---

It is tempting to treat a model name as a description of a product. If ChatGPT, GitHub Copilot and an internal RAG system all say they use GPT 6.1, it seems fair to expect the same answers from all three. I don't think that is the right expectation. The model is shared, but almost everything around it is not.

## What the model actually receives

A model answers from what it already learned plus what is put in front of it for that request. Each product decides what goes in front of it: the instructions, the history, the files or documents, and the tools it may call. Your question is only one part of that input.

## ChatGPT: the general assistant

ChatGPT is built for open-ended conversation. It has its own instructions and, depending on your plan and settings, features such as memory, web search and file uploads. A vague question tends to be read broadly, because the product cannot assume what you are working on.

It suits thinking out loud: exploring an idea, drafting, or asking about something you don't know well yet.

## GitHub Copilot: the assistant inside the code

Copilot lives where the code is. It can draw on the file you have open, other parts of the repository, and instructions the team has written down, for example in `.github/copilot-instructions.md`.

So the same question, "why does this fail?", means something narrower there. It is about this code, in this project, with these conventions. If the relevant file never reaches the model, the answer can be confident and still miss the point.

## An internal RAG system: the assistant with your documents

A retrieval-augmented generation (RAG) system searches a set of documents first, then gives the matching passages to the model with the question. Usually the team that builds it decides:

- which documents are indexed, and how often they are refreshed
- how documents are split and searched
- who is allowed to see what
- what the model should do when nothing relevant is found

It can answer questions about things no public model was trained on. It also inherits every gap in the documents. An outdated page that ranks well can produce a clear, wrong answer.

## What I take from this

When an answer differs between the three, "which model is it?" is the wrong first question. Better ones are:

- What instructions was it given?
- What context did it actually see?
- What tools could it use?
- What is it supposed to do when it doesn't know?

It also changes how I would choose between them. For open exploration, a general assistant. For work on a codebase, the tool that can see the codebase. For questions about how things are done inside an organisation, the system that can reach the right documents, as long as someone keeps those documents current.

A model upgrade can help all three. It won't supply a missing file, a stale document or an unclear instruction. That part is system design.
