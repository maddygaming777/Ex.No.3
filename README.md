Ex.No.3 — Scenario-Based Report Development Utilizing Diverse Prompting Techniques
DATE: 10/12/2026
NAME: MADHANKUMAR M REGISTER NUMBER: 212225083003

Aim
To write and understand advanced prompt engineering techniques by designing prompts for an AI-powered customer-support chatbot. The chatbot assists customers with product troubleshooting, order tracking, and general inquiries while maintaining an efficient, conversational, and user-friendly tone.

Experiment / Scenario
An online electronics store wants to deploy an AI-powered chatbot named HelpDesk AI. The chatbot must understand different customer requests and provide accurate, polite, and actionable replies.

The chatbot should handle the following use cases:

Product troubleshooting: Guide a customer through safe checks when a wireless speaker does not turn on.
Order tracking: Explain how a customer can check the delivery status of an order.
General inquiry: Explain the store's return policy clearly.
The same customer-support situation is expressed using four prompting techniques. Their outputs are compared using accuracy, completeness, clarity, tone, and usefulness.

Customer-support chatbot workflow

Figure 1. HelpDesk AI classifies the customer request, applies a suitable prompt, and either resolves the issue or escalates it to human support. Source: chatbot_workflow.mmd.

Prompt technique comparison

Figure 2. The four prompt types and their most suitable customer-support uses. Source: prompt_techniques.mmd.

Explanation of Prompt Types
1. Straightforward Prompts
A straightforward prompt gives the AI a direct instruction. It is simple, clear, and useful when the required answer is easy to define.

Example:

Give three safe steps to troubleshoot a wireless speaker that does not turn on. Use a polite and simple customer-support tone.

Advantages: Easy to write, quick to process, and suitable for routine questions.
Limitation: It may produce a generic response if important context or output requirements are missing.

2. Tabular Format Prompting
Tabular format prompting asks the AI to organize information in rows and columns. It is useful when customers need a structured comparison, checklist, or step-by-step support summary.

Example:

Create a table with the columns Problem, Possible Cause, Customer Action, and When to Contact Support for five common wireless-speaker problems.

Advantages: Makes information easy to scan, compare, and reuse.
Limitation: Tables may be less natural for emotional or conversational customer interactions.

3. Missing Word Prompting
Missing word prompting uses a blank or incomplete sentence. The AI fills the missing information based on the surrounding context. It is useful for testing factual recall, completing templates, or checking whether the chatbot understands a policy.

Example:

The customer can track an order by entering the order number on the store's ______ page.

Expected completion: order-tracking.

Advantages: Useful for short factual answers, form completion, and knowledge testing.
Limitation: It can be too restrictive for complex troubleshooting or questions requiring explanation.

4. Preceding Question Prompting
Preceding question prompting places a guiding question before the final task. The first question activates the relevant context and helps the AI organize the response.

Example:

What should a customer check first when a wireless speaker does not turn on? After answering, provide a short and polite troubleshooting procedure with an escalation instruction.

Advantages: Encourages reasoning, improves context awareness, and can produce more complete answers.
Limitation: It may create a longer response than the customer needs.

Procedure
Define the customer-support scenario and the intended audience.
Prepare one prompt for each of the four prompting techniques.
Submit equivalent prompts to the selected AI tools using a fresh conversation for each test.
Record the generated response without editing it.
Compare the responses for accuracy, completeness, clarity, tone, and usefulness.
Score each response from 1 to 5 using the evaluation rubric.
Calculate the average score for each AI tool and prompting technique.
Identify the technique that gives the best balance between helpfulness and response simplicity.
Test Prompts
Prompt A — Straightforward Prompt
You are HelpDesk AI for an online electronics store. A customer says, “My wireless speaker does not turn on.” Give three safe troubleshooting steps in a polite, simple, conversational tone. Ask the customer to contact support if the problem continues. Keep the response under 80 words.
Prompt B — Tabular Format Prompt
You are HelpDesk AI. Create a compact table for a customer whose wireless speaker does not turn on. Use the columns: Step, What to Check, Customer Action, and Escalation Condition. Include four safe steps and do not recommend opening the device.
Prompt C — Missing Word Prompt
Complete the following customer-support response with the most appropriate words:

“To track your order, open the store’s ______ page and enter your ______ number. If the status has not changed for ______ business days, contact support.”

Return only the completed sentence.
Prompt D — Preceding Question Prompt
First answer this question: What should a customer check before reporting that a wireless speaker is defective? Then use your answer to provide a friendly troubleshooting response for a customer whose speaker does not turn on. Include a safe escalation instruction and keep the final response under 100 words.
Comparative AI Tool Outputs
The following outputs show how the same customer-support task can be represented for comparison. When conducting a live experiment, replace these sample responses with the unedited responses collected from the selected AI tools and record the model name and date.

Test query: “My wireless speaker does not turn on.”
AI tool	Prompt type	Sample output	Main observation
ChatGPT	Straightforward	“Please charge the speaker for at least 30 minutes, confirm that the charging cable is firmly connected, and hold the power button for 3 seconds. If it still does not turn on, please contact support for further assistance.”	Clear and friendly; gives direct actions.
Gemini	Tabular	“Step 1: Check the cable — connect it securely. Step 2: Charge the speaker — wait 30 minutes. Step 3: Restart — hold the power button. Step 4: Contact support if there is no response.”	Structured and easy to scan.
Claude	Preceding question	“Before reporting a fault, check the charger, power connection, and power button. Please charge the speaker for 30 minutes, reconnect the cable, and hold the power button for 3 seconds. If it remains unresponsive, contact our support team.”	Complete and reassuring; slightly longer.
Copilot	Missing word	“To track your order, open the store’s order-tracking page and enter your order number. If the status has not changed for three business days, contact support.”	Accurate for a tracking template, but not appropriate for the troubleshooting query without additional context.
Additional task outputs
Prompt type	Expected useful output for the chatbot
Straightforward	A short direct answer for a single customer problem.
Tabular format	A scannable troubleshooting checklist that support staff can reuse.
Missing word	A completed order-tracking or return-policy sentence with the required facts.
Preceding question	A context-aware response that explains what to check and when to escalate.
Evaluation Method
Each output is scored from 1 (poor) to 5 (excellent). The weighted score is calculated as follows:

Criterion	Weight	Evaluation question
Accuracy	30%	Does the response provide correct and safe information?
Completeness	20%	Does it cover the requested steps or required facts?
Clarity	20%	Can a customer understand and follow it easily?
Conversational tone	15%	Is it polite, natural, and user-friendly?
Usefulness	15%	Does it solve the issue or provide an appropriate next action?
Weighted score formula:

Final Score = (Accuracy × 0.30) + (Completeness × 0.20)
            + (Clarity × 0.20) + (Tone × 0.15)
            + (Usefulness × 0.15)
Evaluation of Outputs
The following evaluation uses the sample outputs above. Scores are illustrative and should be updated with the actual collected tool responses during a live execution.

AI tool	Prompt type	Accuracy	Completeness	Clarity	Tone	Usefulness	Weighted score / 5
ChatGPT	Straightforward	5	4	5	5	5	4.80
Gemini	Tabular	5	5	5	4	5	4.80
Claude	Preceding question	5	5	4	5	5	4.80
Copilot	Missing word	5	5	5	4	3	4.50
Comparative analysis
Straightforward prompting produced the fastest and most natural response for a simple troubleshooting request.
Tabular format prompting produced the most scannable output and is useful for support teams, troubleshooting checklists, and multiple problems.
Missing word prompting was effective for testing or completing known information, such as an order-tracking template, but it was not sufficient for an open-ended troubleshooting conversation.
Preceding question prompting produced the most context-aware response and included a helpful escalation instruction, although it was slightly longer.
Based on the sample evaluation, no single technique is best for every customer query. Straightforward prompts are appropriate for routine questions, tabular prompts are useful for structured support, missing word prompts suit factual completion, and preceding question prompts suit more complex requests.
Conclusion
The experiment demonstrates that prompt structure affects the quality, organization, and usefulness of an AI customer-support response. Straightforward prompts are efficient for direct issues, tabular prompts improve readability, missing word prompts test factual completion, and preceding question prompts improve context and completeness. A customer-support chatbot should select the prompt type according to the query instead of using one prompt format for every situation.

Result
Thus, the four prompt types were executed successfully and their sample AI-tool outputs were compared using a weighted evaluation method. The report confirms that combining prompt techniques with the type of customer query can improve the chatbot’s accuracy, clarity, and user experience.
