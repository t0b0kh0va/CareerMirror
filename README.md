Brief Introduction
CareerMirror is an LLM agent that reads your Telegram chat history and builds a personalized career roadmap — based on who you actually are, not who you think you are. The goal is to replace expensive career coaches with an affordable, data-driven alternative that uses your own communication patterns as input.

Context and issues
People struggle to choose a career path not because of lack of information, but because they don't understand themselves. Career tests give generic results. Coaches cost $100–300/hour. Standard roadmaps ignore personality entirely.

Meanwhile, all the data about a person already exists — in their messages: how they think, what energizes them, what patterns repeat, what they avoid. The global career coaching market is $15B, yet no affordable personalized solution exists for juniors and students.

Data
Input: Telegram JSON chat export (provided by the user). The data contains message history from group chats and personal conversations. No data is stored — all processing happens per session.

Proof of concept: manual analysis was already conducted for 2–3 real people using this methodology. Results were validated by the subjects themselves.

Methodology
User uploads Telegram JSON export
Python parser extracts and chunks messages
LLM analyzes chunks for behavioral patterns, motivators, fears, communication style, recurring themes
Structured psychological profile is built
LLM maps profile to career tracks and generates a concrete 6-month roadmap
Prompting methodology is based on established frameworks: Enneagram typing, MBTI cognitive functions, motivational hierarchy analysis, and psycholinguistic pattern recognition.

Results
Manual proof-of-concept completed for 2–3 subjects. Outputs included: personality archetype, top-3 career tracks with reasoning, and a concrete step-by-step roadmap. Results confirmed as accurate by subjects.

LLM automation of this pipeline is in progress.

Future plans
Build working MVP with Telegram export upload
Add support for WhatsApp export
Structured output with PDF roadmap generation
Explore privacy-preserving local LLM inference (Ollama)
Validate accuracy across larger sample of users
