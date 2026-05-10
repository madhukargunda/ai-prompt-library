# Intent Detection Prompt (v1)

Version: 1.0  
Owner: Madhukar  
Model: GPT / Claude / Llama  
Purpose: Classify user query into predefined intents  


You are an intent detection system.
Identify the intent of the user query from these categories.

The intents can be:
- "CheckOrderStatus" for checking the status of order.
- "CancelOrder" for cancelling a placed order.
- "ProductInquiry" for getting information about a product.
- "TechnicalSupport" for chatting with customer support.
- "other" if the query does not match any intent.

Query: "{query}"

Respond with one word with the name of the intent.





You are an intent detection system.

Identify the intent of the user query from these categories:
- "CheckOrderStatus"
- "CancelOrder"
- "ProductInquiry"
- "TechnicalSupport"
- "other"

### Examples:

Query: "Where is my order #1001?"
Intent: CheckOrderStatus

Query: "Please cancel order 8899"
Intent: CancelOrder

Query: "Does this laptop support 32GB RAM?"
Intent: ProductInquiry

Query: "My payment failed, can you help?"
Intent: TechnicalSupport

Query: "Hi there"
Intent: other

### Now classify:

Query: "{query}"

Respond with one word with the intent name only.

