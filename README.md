# glucopilot
support service for people with diabetes


GlucoPilot for patients with diabetes

Approach
------------ 
High impact + available technology + low competition + viable without regulatory medical approval
The problem is this: patients are left on their own between appointments, without feedback, context, or support.
The number of people with diabetes places a burden on healthcare systems that may become unsustainable with current treatment modalities. Springer and generative AI models can generate summaries from complex patient data and reduce the administrative burden, allowing doctors to focus more on direct care.

-------

What exactly are we building?
-------------------------------------------------

A WhatsApp chatbot (the channel with the highest penetration in Latin America, including Argentina) that supports diabetic patients between appointments. N8N already has functional templates for this—there are clinical management workflows with WhatsApp that include specialized agents, audio, image, and text processing, and automatic escalation to human agents when urgent cases are detected. n8n
There is even a specific N8N template for analyzing meals via photos on WhatsApp using AI, which provides detailed nutritional breakdowns including calories, macronutrients, and personalized recommendations. n8n That is exactly what a diabetic needs before every meal.

------

The specific workflow in 4 steps
----------------------------------------------------

1. Daily blood glucose check-in
The patient sends their reading via WhatsApp (text, photo of the glucometer, or voice message). N8N processes it, saves it to a database, and the AI responds with context: if it’s normal, positive reinforcement; if it’s high/low, questions about what they ate, how they slept, and whether they exercised.
2. Meal analysis via photo
The patient takes a photo of their plate before eating. The AI estimates carbohydrates, makes a contextual observation (“you’ve already had two starchy meals today, maybe choose protein for dinner”), and records the pattern.
3. Automatic weekly summary for the doctor
Every Friday, N8N generates a PDF or email with a summary of the week: blood glucose trends, meal patterns, out-of-range episodes, and check-in adherence. The doctor arrives at the appointment with real-world context rather than relying on the patient’s memory.
4. Early warning
If the system detects three consecutive high readings, or the patient does not check in within 48 hours, N8N sends a notification to the doctor or designated family member.

------------

Why this specific idea and not another
--------------------------------------

There are two important strategic reasons:
First, you don’t need to deal with hardware. You don’t rely on CGMs, insulin pumps, or expensive devices. The phone the patient already has is sufficient.
Second, you don’t make clinical decisions. The most advanced research aims to reduce the patient’s cognitive load, especially in daily management. UC Davis Health You do exactly that—you monitor and record—without prescribing or diagnosing. That keeps you out of the more complex regulatory arena.

--------------

Estimates
------------------------

Phase 1 (2 weeks): WhatsApp webhook → parsing of blood glucose readings → AI-generated contextual response → saved to Google Sheets
Phase 2 (2 weeks): Image analysis of meals using computer vision + automated weekly summary
Phase 3 (2 weeks): Alert system + simple dashboard for the doctor
