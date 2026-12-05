# Exno.7-Develop a prompt-based application tailored to their personal needs, fostering creativity and practical problem-solving skills while leveraging the capabilities of large language models.

# Date: 05/12/2026

# Register no. [212225060002]

# Aim: To develop a prompt-based application using ChatGPT - To demonstrate how to create a prompt-based application to organize daily tasks, showing the progression from simple to more advanced prompt designs and their corresponding outputs.

# AI Tools Required:
* **ChatGPT (GPT-4)** – Used as the primary Large Language Model to design, simulate, and execute the personal productivity assistant based on the given prompt.

# Explanation:

**Prompt:**
"Design a personal productivity assistant that can help manage daily tasks, schedule reminders, suggest wellness tips, and answer general queries. The assistant should interact using natural language and be adaptable to the user’s changing preferences over time."

**Procedure:**

**1. Define the core requirements of a personal productivity assistant.**
* Based on the prompt, the assistant must cover four core functional areas:
  * **Daily Task Management:** Accepting tasks in plain language, prioritizing them by urgency/deadline, and summarizing pending items.
  * **Smart Scheduling & Reminders:** Setting time-based reminders, checking for overlapping events, and recommending free slots.
  * **Wellness Recommendations:** Delivering timely advice on hydration, posture, exercise, and screen breaks.
  * **General Query Handling & Adaptability:** Answering everyday questions concisely while updating its behavior based on user preferences over time.

**2. Identify and construct appropriate prompts for each task using an LLM (e.g., ChatGPT).**
* Using the main prompt as the system instruction in ChatGPT, task-specific sub-prompts are constructed to drive each capability:
  * **For Daily Task Management:** *"Here are my tasks for today: finish my lab record before 5 PM, buy groceries, and revise for tomorrow's test. Organize them by priority and deadline."*
  * **For Smart Scheduling:** *"Schedule a team meeting from 4:00 PM to 5:00 PM and remind me to buy groceries at 4:30 PM. Alert me if there is any schedule conflict."*
  * **For Wellness & General Queries:** *"I have been working continuously on my laptop since 9:00 AM. Suggest a quick wellness tip, and also explain the 20-20-20 eye rule."*

**3. Simulate natural user interaction through a simple interface or command-line system.**
* **Simulated User Input (Chat Interface):**
  > *"Hey, remind me to call mom at 6 PM, finish my lab record before 5 PM, and schedule a team meeting from 4 PM to 5 PM. Also, set a grocery reminder for 4:30 PM. I’ve been staring at my screen since 9 AM—any wellness advice?"*
* **Simulated Assistant Response:**
  > * **Daily Task Summary:**
  >   1. **[High Priority]** Finish lab record (Complete before 4:00 PM to meet the 5:00 PM deadline).
  >   2. **[High Priority]** Team meeting (4:00 PM – 5:00 PM).
  >   3. **[Medium Priority]** Call mom (6:00 PM).
  > * **Schedule Conflict Alert:** Your grocery reminder at **4:30 PM** overlaps with your **Team Meeting (4:00 PM – 5:00 PM)**. Suggested alternative slot: **5:15 PM**.
  > * **Wellness Tip:** Since you have been on-screen since 9:00 AM, take a 5-minute break now, drink a glass of water, and follow the **20-20-20 rule** (every 20 minutes, look at something 20 feet away for 20 seconds).

**4. Collect feedback or inputs from users and adapt responses accordingly.**
* **Simulated User Feedback:**
  > *"Thanks! However, I prefer doing heavy tasks like lab records early in the morning when my focus is best, and I don't like plain water—suggest green tea or lemon water for hydration reminders instead."*
* **Adapted Assistant Output:**
  > * **Preference Memory Updated:**
  >   * Heavy/academic tasks automatically prioritized for morning focus slots (7:00 AM – 10:00 AM) in future schedules.
  >   * Hydration reminders customized to herbal tea or infused water alternatives.
  > * **Updated Wellness Tip:** Take a 5-minute screen break now and rehydrate with a warm cup of **green tea** or **unsweetened lemon water**.

**Output (Example Response by LLM):**

Personal Productivity Assistant Features:

**1. Daily Task Manager:**
* Accept tasks via natural language (e.g., "Remind me to call mom at 6 PM").
* Organize tasks by priority and deadline.
* Provide daily summaries and pending items.

**2. Smart Scheduler:**
* Schedule events and set reminders using contextual understanding.
* Notify user of overlapping appointments or free time slots.

**3. Wellness Tips Generator:**
* Suggest daily wellness advice (hydration, exercise, screen-time breaks).
* Adapt suggestions based on past user preferences and responses.

# Result:
The lab exercise resulted in the creation of a prototype concept for a personal assistant powered by large language models. Students were able to:
* Understand how to tailor LLM prompts to real-life applications.
* Foster creativity by designing features suited to their personal or academic lives.
* Learn prompt engineering techniques for optimal interaction with AI tools.
* Experience the versatility and utility of generative AI in solving everyday problems.
