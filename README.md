# CloudZenia - Document Summarization Pipeline

## Project Overview

For this project, I designed a Document Summarization Pipeline using AWS services and Generative AI to help users generate concise summaries from uploaded documents. My proposed architecture uses Amazon S3 for storing documents and summaries, AWS Lambda for document processing, Amazon Bedrock for AI inference, and AWS Step Functions for managing the workflow. I also included Amazon EventBridge to trigger the workflow when a document is uploaded.

## Implementation Approach

For the implementation task, I chose **Option B — Prompt Engineering**. I developed a Python function that dynamically constructs summarization prompts based on document length and returns both the generated prompt and the reasoning behind the selected approach. I also handled edge cases such as empty documents, invalid inputs, incorrect configuration values, and very long documents. For oversized documents, the function recommends chunk-based summarization instead of sending the entire document in one request.

I selected Amazon Bedrock as my primary AI inference option because it provides managed access to foundation models. As an alternative, I considered Ollama for running an open-weight model on a local machine or self-managed server. I also considered important challenges such as hallucinations, prompt injection, error handling, and cost optimization while designing the architecture.

## How to Run

1. Make sure Python 3 is installed.
2. Save the implementation as `prompt_engineering.py`.
3. Run the file using `python prompt_engineering.py`.
4. Test the function with normal, empty, invalid, and very long document inputs.

**Note:** The Python implementation constructs prompts and explains the selected strategy; it does not make live calls to Amazon Bedrock or Ollama. The AWS architecture represents my proposed system design.
