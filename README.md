# Darb — Fares and Refunds Assistant

A bilingual (Arabic and English) AI assistant for Darb riders. It helps answer questions about fares, discounts and refund policies, check trip status, and prepare complaint tickets.

This project is an educational demo. It uses synthetic Darb data and should not be used for real travel or refund decisions.

## What can it do?

- Answer fare, discount and refund-policy questions using the official policy documents included in the project.
- Retrieve trip status using the Darb services provided in the AE-203 lab.
- Check preliminary refund eligibility using Python rules.
- Ask the rider for missing information instead of guessing.
- Prepare a complaint ticket and create it only after the rider explicitly confirms.
- Reply in Arabic or English.

## How it works

1. **Load policies:** Read the active policy sections (P01–P05, P12 and P13).
2. **Create the knowledge base:** Split the policy sections into documents, create multilingual embeddings, and store them in ChromaDB.
3. **Retrieve information (RAG):** Find relevant policy sections for the rider's question.
4. **Generate the answer:** Use the Groq language model to write a clear answer and include policy citations.
5. **Understand the request:** Use Pydantic structured output to extract details such as request type, route, date and complaint category.
6. **Use Darb services:** Check trip status or prepare a complaint using the provided Darb tools.
7. **Check refund eligibility:** Apply the refund conditions in Python. The language model does not make or change this decision.
8. **Confirm tickets:** Create a complaint ticket only after explicit confirmation.
9. **Chat interface:** Use the Gradio interface to interact with the assistant.

## Technologies

- Python
- Google Colab
- LangChain and LangChain Agents
- Groq LLM (`llama-3.1-8b-instant`)
- Hugging Face Sentence Transformers (`paraphrase-multilingual-MiniLM-L12-v2`)
- ChromaDB
- Pydantic
- Gradio
- SDAIA Academy AE-203 Darb tools and synthetic data

## Setup and run

The notebook is designed to run in **Google Colab**.

1. Open `Darb_Fares_Refunds_Capstone.ipynb` in Google Colab.
2. Make sure the notebook can access the `ae-203` lab repository and the required `darb.py` file. The setup cell clones the repository and copies `darb.py` from Google Drive into the `labs` folder. Update the `DARB_PATH` variable in that cell if your file is stored in a different location.
3. In Google Colab, open **Secrets** and add a secret named `GROQ_API_KEY` containing your Groq API key. Allow the notebook to access it.
4. Run the notebook cells from top to bottom. The notebook installs the required Python packages, loads the policies, builds the vector database, and starts the assistant.
5. At the end, open the Gradio link printed by Colab to try the chat interface.

**Important:** The Gradio link created with `share=True` is temporary. Do not enter real personal or sensitive information.

## Evaluation

The notebook includes two evaluation parts:

- **Refund rules:** 15 predefined test cases compare the Python refund decisions with manually labelled expected results.
- **Assistant responses:** A 10-question golden dataset checks answer correctness, expected behavior and required policy citations. An LLM judge is used to compare the meaning of answers; citation matching is checked separately in Python.
- **Retrieval comparison:** The assistant is evaluated with `k=2` and `k=4` retrieved policy sections.

Run the evaluation cells in Section 8 of the notebook to generate the results. The notebook exports `refund_results.csv`, `evaluation_k2.csv`, `evaluation_k4.csv` and `evaluation_comparison.csv`.

| Metric | Result |
|---|---|
| Python refund-rule accuracy | Add the value printed by the notebook |
| Answer correctness (k=2 / k=4) | Add values from the comparison table |
| Behavior accuracy (k=2 / k=4) | Add values from the comparison table |
| Required citation match (k=2 / k=4) | Add values from the comparison table |
| Overall pass rate (k=2 / k=4) | Add values from the comparison table |
| Evaluation errors (k=2 / k=4) | Add values from the comparison table |

*Note: Evaluation depends on the availability and rate limits of the Groq model. If an API request fails, the notebook records an evaluation error. Do not treat missing results as zero or as a completed evaluation.*

## Limitations

- The project uses synthetic trip and ticket data, not live passenger services.
- Refund eligibility is preliminary and depends on the information available in the supplied data and the rider's answers.
- The trip feed provides route-level daily totals. It does not provide individual trip evidence, announcement timing or the exact gap until the next departure.
- The assistant does not keep conversational memory between separate requests. The Gradio page displays chat history, but each new request is processed independently.
- The Gradio public link is temporary.
- The LLM evaluation is approximate and may be affected by model availability, rate limits and response variation.

## Future improvements

- Add secure persistent storage for user sessions and conversation history.
- Connect to verified live trip and customer-service systems.
- Improve refund checks using complete trip-level information.
- Add more test cases and evaluate retrieval quality and answer accuracy regularly.
- Improve error handling and provide a stable, authenticated deployment.

## Acknowledgment

This project was developed as part of the Developing Generative AI Solutions (AE-203) training program at [SDAIA Academy](https://github.com/SDAIAAcademy).
