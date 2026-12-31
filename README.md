# CloudZenia — Document Summarization Pipeline

## Project Overview

For this assignment, I designed a Document Summarization Pipeline using AWS services and Generative AI. My goal is to automate the process of accepting a document, validating it, generating a meaningful summary, and returning the result to the user.

## Architecture and Approach

The process starts when a user uploads a document to **Amazon S3**, which stores the original file. **Amazon EventBridge** detects the upload event and triggers the workflow managed by **AWS Step Functions**.

AWS Lambda then validates and prepares the document for summarization. The workflow checks whether the document is too large for a single model request. If it is too large, the document is split into smaller chunks before summarization. Otherwise, the document proceeds directly to Amazon Bedrock.

**Amazon Bedrock** generates the summary using the selected foundation model. The workflow checks whether the model call succeeds. If it fails, the system retries the request with a delay, up to three attempts. If the request succeeds, AWS Lambda processes the result, handles the response, and saves the final summary in Amazon S3. The completed summary is then made available to the user.

I designed this workflow with conditional branches and retry handling to manage different document sizes and temporary model failures. This makes the processing flow easier to understand and maintain.

## Python Implementation — Option B

For the implementation task, I chose **Option B: Prompt Engineering**. I created a Python function that dynamically constructs summarization prompts based on document length and returns both the final prompt and an explanation of the selected approach.

The implementation handles empty documents, invalid inputs, incorrect configuration values, and very long documents. For oversized documents, it recommends chunk-based summarization instead of including the entire document in a single prompt.

## Technologies Used

- **Amazon S3:** Stores original documents and generated summaries.
- **Amazon EventBridge:** Detects document-upload events and triggers the workflow.
- **AWS Lambda:** Validates documents, prepares text, and processes model responses.
- **Amazon Bedrock:** Generates summaries using a foundation model.
- **AWS Step Functions:** Coordinates processing, conditional branches, and retry handling.
- **Python:** Implements the dynamic prompt-generation logic.

## Running the Python Implementation

1. Install Python 3.
2. Save the implementation as `prompt_engineering.py`.
3. Open a terminal in the project directory.
4. Run `python prompt_engineering.py`.
5. Test the function with short, medium, empty, invalid, and very long document inputs.

## Important Notes

The Python implementation currently focuses on prompt construction and reasoning; it does not make live calls to Amazon Bedrock or Ollama. The AWS architecture describes the proposed end-to-end system, including the integration and workflow logic required for deployment.

For the deployed workflow, the oversized-document branch must summarize each chunk and combine the intermediate summaries before saving the final result. If all model retries fail, the workflow should return a clear failure status instead of saving an invalid summary.

## Conclusion

Through this assignment, I explored how AWS services and Generative AI can work together to automate document summarization. My design focuses on dynamic prompt generation, conditional processing, error handling, and cost-conscious model usage while keeping each component responsible for a specific task.
