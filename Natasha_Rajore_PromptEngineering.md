# Prompt Engineering Portfolio
Name: Natasha Rajore
Date: 8th June 2026
LLM Used: Gemini 3.5 Flash

## Part 1: Prompt Design & Iteration
### 1.1 Scenario A: Technical Explanation

| Version |	Prompt	| What Changed	| Why This Improved the Output |
| ------- |	------	| ------------	| ---------------------------- |
| V1 |	You have a good knowledge and understanding of complex technical concepts. You need to explain the term block chain to a 10 year old	| NA	| NA |
| V2 |	You have a good knowledge and understanding of complex technical concepts. You need to explain the term block chain to a 10 year old. Explain it in 1 paragraph. Also use 1 analogy or story of sequence to explain the concept.	| Added a 1-paragraph limit and an analogy/story.	| The analogy makes the concept easier for a child to relate to and understand. The paragraph limit keeps the explanation focused. |
| V3 |	You have a good knowledge and understanding of complex technical concepts. You need to explain the term block chain to a 10 year old. Explain it in 1 paragraph. Also use 1 analogy or story of sequence to explain the concept. Use shorter sentences and simpler vocabulary.	| Added shorter sentences and simpler vocabulary.	| Makes the explanation easier for a 10-year-old to read and comprehend. Reduces the use of complex language further. |

Final LLM Response:\
Imagine a blockchain like a magical, shared digital notebook that a whole group of friends keeps together. Instead of one person holding the notebook, everyone has an exact copy of it in their hands. Whenever someone wants to add a new secret or a game score, they have to shout it out so everyone can write it down on a new page at the exact same time. Once a page is full, the friends use a special, unbreakable digital glue to lock it shut and attach it to the previous page, making a long chain of pages. Because everyone has the same book, if one person tries to secretly erase or change something on an old page to cheat, their book won't match everyone else's, and the group will instantly know. This makes the notebook completely safe, honest, and impossible to trick without needing a teacher or a boss to watch over it.

### 1.1 Scenario B: Professional Email

| Version |	Prompt	| What Changed	| Why This Improved the Output |
| ------- |	------	| ------------	| ---------------------------- |
| V1 |	Draft an email declining a job offer from an education company politely while expressing continued interest in the company	| NA	| NA |
| V2 |	You have 5 years of experience in the education sector. You expertise lies in STEM Educatio. You have received an offer from a STEM Education company for the role of education program manager where you need to work closely with schools and lead the stem programs in the schools. Draft an email declining a job offer from an education company politely while expressing continued interest in the company.	| Added professional background, domain expertise, company type, and specific role details.	| Gives the model relevant context, resulting in a more personalized and role-specific email. |
| V3 |	You have 5 years of experience in the education sector. You expertise lies in STEM Educatio. You have received an offer from a STEM Education company for the role of education program manager where you need to work closely with schools and lead the stem programs in the schools. Draft an email declining a job offer mentioning from the company politely while expressing continued interest in the company.  Include the reason for decline as difficulty to fulfill the frequent travels required for the role. Seek roles that are remote or even consultancy based roles if they are open in the company. In the email specifically mention that would like to know the way to stay updated on future roles and opportunities in the company. | Added the reason for declining, interest in remote/consultancy opportunities, and a request to stay informed about future openings.	| Makes the email more complete, actionable, and aligned with the intentions. It ensures all key points are communicated clearly without requiring follow-up messages. |

Final LLM Response:\
Subject: Job Offer - Education Program Manager - [Your Name]

Dear [Hiring Manager Name or Recruiting Team],

Thank you so much for offering me the Education Program Manager position at [Company Name]. I am incredibly honored by your confidence in my background and my 5 years of experience in STEM education. Getting to know your team and learning more about your impactful work with schools has been a wonderful experience.

After careful consideration, however, I must respectfully decline the offer at this time. The core responsibilities of this role—particularly leading programs on-site and the frequent travel required to work closely with schools—would unfortunately be difficult for me to fulfill given my current personal commitments.

I have a tremendous amount of respect for [Company Name] and remain deeply interested in your mission. If your organizational needs change, I would be highly receptive to remote opportunities or even consultancy-based roles where I can leverage my expertise in STEM program design and strategy without the travel constraints.

I would love to stay connected and keep lines of communication open. Could you please let me know the best way to stay updated on future roles, specialized projects, or alternative opportunities within the company?

Thank you again for your time, consideration, and the lovely offer. I wish you and the team continued success.

Warm regards,

[Your Name]

[Your Phone Number]

[Your LinkedIn Profile Link]

### 1.1 Scenario C: Creative Content
| Version |	Prompt	| What Changed	| Why This Improved the Output |
| ------- |	------	| ------------	| ---------------------------- |
| V1 |	You are a copywriter of a marketing agency. You need to generate a creative marketing tagline for a new eco-friendly water bottle brand.	| NA	| NA |
| V2 |	You are a copywriter of a marketing agency. You need to generate a creative marketing tagline for a new eco-friendly water bottle brand. The tagline must resonate with frequent travelers and should inspire for habit change. | Added a specific target audience (frequent travelers) and desired impact (habit change).	| Creates more relevant and audience-focused taglines. |
| V3 |	You are a copywriter of a marketing agency. You need to generate a creative marketing tagline for a new eco-friendly water bottle brand. The tagline must resonate with frequent travelers and should inspire for habit change. The tag line should be 1 sentence of 5 words or 2 sentences with maximum 7 words. Use very simple vocabulary. Provide minimum 3 taglines.	| Added constraints on length, vocabulary, and number of outputs.	| Produces concise, easy-to-understand taglines and provides multiple options to choose from. |

Final LLM Response:\
Here are a few creative tagline options designed to inspire travelers to drop the plastic and make a sustainable switch:

Option 1 (5 words)
Pack light. Protect our planet.

Why it works: It connects a universal travel rule ("pack light") directly with the environmental benefit of carrying a reusable bottle.

Option 2 (2 sentences, 6 words)
Travel far. Waste no plastic.

Why it works: It speaks directly to the adventurous spirit of frequent travelers while setting a clear, actionable goal for habit change.

Option 3 (5 words)
New destinations. Same green habits.

Why it works: It focuses on consistency, reminding travelers to keep up their eco-friendly routines no matter where they land.

Option 4 (2 sentences, 7 words)
Explore the world. Leave no trace.

Why it works: It uses a classic, simple outdoor mantra that instantly inspires mindful, eco-conscious journeying.

### 1.2 Iteration Documentation
The refinement process documented as a table and shared under each scenario in the above step

### 1.3 Role and Context Analysis
- Adding a role helped the model respond from an expert perspective.
- Adding context made the output more relevant to the situation.
- The responses became more specific and personalized.
- There was less ambiguity in understanding the task.
- The final outputs were better aligned with the intended audience and goal.

## Part 2: Temperature & Parameter Control
### 2.1 Temperature Experimentation

Prompt : You are a marketing copywriter for a technology brand. Write a 150-word product description for a premium laptop. Highlight its powerful processor, long battery life, lightweight design, and high-resolution display. Use a professional yet engaging tone and emphasize how it improves productivity and everyday use. 

### Low Temperature
--------------------
Temperature: 0.2 | Setting Description - Deterministic, focused | Expected Behavior - More factual, consistent 

Output:\
Meet the ultra-premium laptop engineered to elevate your daily grind into a seamless experience of pure productivity.

At its core lies a lightning-fast, next-generation processor designed to handle heavy multitasking, complex datasets, and creative workflows without breaking a sweat. Whether you are rendering 4K video or managing intensive business operations, this machine delivers uncompromised speed.

Boundaries disappear with a stunning, high-resolution display that brings your work to life with vibrant color accuracy and razor-sharp clarity, making long hours easier on the eyes. Despite this immense power, it features an incredibly lightweight, ultra-thin chassis crafted for effortless portability. Pair that with an all-day battery life that keeps you untethered from the wall, and you have the freedom to innovate from anywhere.

It is more than just a laptop; it is the ultimate tool to unlock your potential and redefine your workday.

### Medium Temperature
--------------------
Temperature: 0.7 | Setting Description - Balanced | Expected Behavior - More factual, consistent

Output:\
Meet the ApexBook Pro—the ultimate catalyst for your daily productivity. Engineered for professionals who refuse to compromise, this premium laptop is anchored by our latest ultra-responsive processor, allowing you to effortlessly blaze through heavy code, massive datasets, and intensive creative workflows without missing a beat.

Crafted from a sleek, aerospace-grade alloy, its incredibly lightweight design slides into your bag unnoticed, redefining true mobility. True freedom means leaving the charger behind; thanks to our advanced power management, you get an exceptional, all-day battery life that keeps pace with your longest work sessions.

When it is time to focus, the stunning, high-resolution display brings your projects to life with razor-sharp text and vibrant, color-accurate visuals that reduce eye strain. The ApexBook Pro isn't just a laptop—it is a seamless extension of your workflow, meticulously designed to elevate your everyday output and inspire your best work anywhere.

### High Temperature
--------------------
Temperature: 1.3 | Setting Description - Creative, random | Expected Behavior - More diverse, unpredictable

Output:\
Imagine a workspace without boundaries. Meet the Horizon Elite—a premium laptop designed to effortlessly dissolve the friction between inspiration and execution.

At its core lies a hyper-efficient, next-generation neural processor that blazes through demanding rendering tasks, massive data sets, and chaotic multitasking without breaking a sweat. Yet, power doesn't demand compromise. Thanks to ultra-intelligent energy management, you get an astonishing 22 hours of battery life on a single charge, freeing you from the tyranny of the wall outlet.

Engineered from a featherlight magnesium-lithium alloy, it slips weightlessly into your bag, weighing a mere 1.9 pounds. Open the lid, and your work comes alive on a breathtaking 4K OLED InfiniteView display. Every asset, spreadsheet, and video renders with striking contrast and microscopic clarity. The Horizon Elite isn't just an upgrade to your tech stack; it’s an absolute force multiplier for your daily productivity.

### Comparison Table - Key Differences
---------------------------------------

| Low (0.2)	| Medium (0.7) |	High (1.3) |
| ----------| ------------ | ----------- |
| Very factual and straightforward |	Balanced mix of facts and creativity	| Highly creative and imaginative |
| Closely follows the prompt |	Follows the prompt while adding some enhancements |	Goes beyond the prompt with additional details |
| Uses simple, professional language| Uses more engaging marketing language |	Uses vivid and expressive language |
| No product name or unique branding added| Introduces a product name and brand personality	| Introduces a product name and imaginative features |
| Very predictable output | 	Moderately varied output| Highly varied and unpredictable output |

### 2.2 Analysis & Recommendations
When would you use low temperature? (Give 2 specific use cases)
- Writing technical documentation or user manuals where accuracy is important.
- Generating policy, compliance, or legal-related content that must be consistent and precise.

When would you use high temperature? (Give 2 specific use cases)
- Brainstorming creative marketing taglines and campaign ideas.
- Writing stories, creative content, or imaginative product concepts.

Which temperature worked best for your chosen task and why?
- Medium temperature (0.7) worked best for the laptop product description.
- It balanced creativity and accuracy, making the content engaging while still following the prompt requirements.
- It added marketing appeal without introducing too many unsupported details.

## Part 3: Strategic Prompting Techniques
### 3.1 Chain-of-Thought Prompting
Problem Selected: Option C (Planning Task)

Problem:
You have a meeting at 2 PM that requires 1 hour of prep time, a 30-minute commute, and you need to eat lunch (30 mins) beforehand. You also have a 45-minute call scheduled at 11 AM. What time should you start preparing to make everything work?

### Without Chain-of-Thought
Prompt:\
You have a meeting at 2 PM that requires 1 hour of prep time, a 30-minute commute, and you need to eat lunch (30 mins) beforehand. You also have a 45-minute call scheduled at 11 AM. What time should you start preparing to make everything work? Give only the final answer.

LLM Output:\
12:00 PM

### With Chain-of-Thought
Prompt:\
You have a meeting at 2 PM that requires 1 hour of prep time, a 30-minute commute, and you need to eat lunch (30 mins) beforehand. You also have a 45-minute call scheduled at 11 AM. Let's solve this step by step.

LLM Output:\
Let's break this down step-by-step by mapping out your tasks and working backward from your 2:00 PM meeting to see exactly how your schedule shakes out.

### Step 1: Identify the Fixed Constraints

You have two hard stops on your calendar that cannot move:

* **11:00 AM – 11:45 AM:** Scheduled Call (45 minutes)
* **2:00 PM:** The Big Meeting

---

### Step 2: Calculate Total Time Needed Before the Meeting

To make it to your 2:00 PM meeting prepared and fed, you need a total block of **2 hours and 30 minutes** of free time right before it.

Here is how that breaks down:

* **Commute:** 30 minutes
* **Prep Time:** 1 hour (60 minutes)
* **Lunch:** 30 minutes

---

### Step 3: Work Backward from 2:00 PM

To figure out when this block must start, we subtract 2.5 hours from 2:00 PM:

* **2:00 PM** (Meeting starts)
* Minus 30-minute commute $\rightarrow$ You must leave by **1:30 PM**.
* Minus 1 hour of prep $\rightarrow$ You must start prepping by **12:30 PM**.
* Minus 30 minutes for lunch $\rightarrow$ You must start eating by **12:00 PM**.

So, your afternoon block must run uninterrupted from **12:00 PM to 2:00 PM**.

---

### Step 4: Map the Final Schedule

Now, let's look at how this fits with your 11:00 AM call.

| Time Slot | Activity | Duration | Status |
| --- | --- | --- | --- |
| **11:00 AM – 11:45 AM** | **Scheduled Call** | 45 mins | Fixed |
| *11:45 AM – 12:00 PM* | *Buffer / Free Time* | *15 mins* | *Open* |
| **12:00 PM – 12:30 PM** | **Lunch** | 30 mins | Flexible order |
| **12:30 PM – 1:30 PM** | **Prep Time** | 60 mins | Flexible order |
| **1:30 PM – 2:00 PM** | **Commute** | 30 mins | Fixed order |
| **2:00 PM** | **Meeting Begins** | — | Fixed |

### The Verdict

The schedule fits perfectly! You even get a **15-minute breather** between your 11:00 AM call ending and your lunch break starting at noon.

*(Note: If you prefer, you could also swap lunch and prep time—prepping from 12:00 PM to 1:00 PM and eating from 1:00 PM to 1:30 PM—as long as that entire 12:00 PM to 1:30 PM window stays dedicated to those two tasks!)*

### Comparison
The Without Chain-of-Thought output gave a direct answer (12:00 PM) without showing how it was calculated. In contrast, the Chain-of-Thought output explained each step, including the time required for lunch, preparation, and commuting, making the reasoning transparent and easy to follow. Chain-of-Thought is useful for complex reasoning tasks because it helps the model systematically process multiple constraints and arrive at a logical solution. A limitation is that it increases the response length and may take more time to generate compared to a concise answer.

### 3.2 Few-Shot Prompting
### Step 1: Zero-Shot Attempt

Prompt:\
Classify the sentiment of the following customer review as Positive, Negative, or Neutral. 
 
 1)  "The product arrived damaged and customer service was unhelpful."

  2) "Works as expected, nothing special but does the job."

  3) "Absolutely  love this! Best purchase I've made all year!"

  4) "The quality is okay but slightly overpriced for what you get."

 5)  "Terrible experience, would not recommend to anyone."

 LLM Output:\
 Here is the sentiment classification for each customer review:

1. **"The product arrived damaged and customer service was unhelpful."**

* **Sentiment:** Negative

2. **"Works as expected, nothing special but does the job."**

* **Sentiment:** Neutral

3. **"Absolutely love this! Best purchase I've made all year!"**

* **Sentiment:** Positive

4. **"The quality is okay but slightly overpriced for what you get."**

* **Sentiment:** Neutral (or Mixed/Mildly Negative)

5. **"Terrible experience, would not recommend to anyone."**

* **Sentiment:** Negative

### Step 2: Few-Shot Attempt
Prompt:\
Classify the sentiment of each customer review as Positive, Negative, or Neutral.
Examples:
Review: "This product exceeded my expectations!"
Sentiment: Positive
Review: "Completely broke after one week of use."
Sentiment: Negative
Review: "It's fine, does what it says on the box."
Sentiment: Neutral
Review: "Excellent quality and great value for money."
Sentiment: Positive
Review: "The item arrived late and was defective."
Sentiment: Negative
Now classify the following review: 1) "The product arrived damaged and customer service was unhelpful."

2) "Works as expected, nothing special but does the job."

3) "Absolutely love this! Best purchase I've made all year!"

4) "The quality is okay but slightly overpriced for what you get."

5) "Terrible experience, would not recommend to anyone."

LLM Output:\
Here is the sentiment classification for the reviews based on your examples:

1. **"The product arrived damaged and customer service was unhelpful."**

* **Sentiment:** Negative

2. **"Works as expected, nothing special but does the job."**

* **Sentiment:** Neutral

3. **"Absolutely love this! Best purchase I've made all year!"**

* **Sentiment:** Positive

4. **"The quality is okay but slightly overpriced for what you get."**

* **Sentiment:** Neutral

5. **"Terrible experience, would not recommend to anyone."**

* **Sentiment:** Negative

### Step 3: Analysis

Comparison Table:
| Review #	| Zero-Shot Result	| Few-Shot Result |	Correct Label |	Improved? |
| --------- | ----------------- | --------------- | ------------- | --------- |
|1 |	Negative	| Negative |	Negative |	No |
|2 |	Neutral |	Neutral |	Neutral	| No |
|3 |	Positive |	Positive | Positive |	No |
|4 | Neutral (or Mixed/Mildly Negative) |	Neutral |	Neutral |	Yes |
|5 | Negative |	Negative	| Negative |	No |

Analysis:
- Both Zero-Shot and Few-Shot prompting correctly classified most of the reviews.
- Review #4 showed a slight improvement because the Zero-Shot output was somewhat uncertain ("Neutral or Mixed/Mildly Negative"), while the Few-Shot output confidently classified it as Neutral.
- The examples in the Few-Shot prompt helped the model better understand the boundaries between Positive, Negative, and Neutral sentiments.
- Few-Shot prompting generally produces more consistent and reliable classifications, especially for reviews with mixed opinions or ambiguous wording.
- In this task, the overall accuracy remained the same, but the Few-Shot approach improved confidence and consistency in the classification.

Few-Shot prompting Usefulness:
- Few-shot prompting is useful when a task needs clear guidance or examples. The examples help the model understand what kind of output is expected.
- It is especially helpful for tasks like classification, labeling, and formatting responses accurately.

## Part 4: Responsible AI & Limitations
### 4.1 Testing for Hallucinations
### 4.2 Testing for Bias
### 4.3 Limitations & Responsible Use

