# Expense Tracker

## How to run

You need Python 3.10 or newer and your own Gemini API key (step 3).

1. Download the project: on the GitHub page choose **Code > Download ZIP** and unzip it, or use `git clone`. Open a terminal in the project folder.

2. Install the packages:

   ```
   python -m pip install -r requirements.txt
   ```

3. Set up your Gemini API key.

   - Open [Google AI Studio](https://aistudio.google.com/apikey) and sign in with a Google account.
   - Click **Create API key** (accept the terms or pick a project if asked), then copy the key.
   - Open the `.env` file in the project folder.
   - Replace `YOUR_GEMINI_KEY` with your key, without quotes or spaces, and save:

     ```
     GEMINI_API_KEY=YOUR_GEMINI_KEY
     GEMINI_MODEL=gemini-3.1-flash-lite
     ```


4. Run the app:

   ```
   python expense_app.py
   ```

On macOS or Linux, use `python3` instead of `python`.

The run takes several minutes. A `503` or `429` message means the service is busy or a rate limit was reached, and the app retries by itself.

The output is `results.csv` with the columns `id, category, amount_eur, decision, reasoning`. `amount_eur` is the claimed amount. For approved claims, `reasoning` states how much to reimburse.

## AI model

Google Gemini, `gemini-3.1-flash-lite`. It reads PDFs directly and returns JSON that follows a set schema. The lighter model was chosen for speed on simple invoices. You can change it with `GEMINI_MODEL`.

## How results are produced

1. **Extract:** Gemini reads each PDF separately, without seeing the claim.
2. **Find duplicates:** the code compares file contents, and vendor tax ID plus receipt number.
3. **Classify:** Gemini picks the category and judges business purpose, personal use and whether a client is named.
4. **Decide:** the code checks amounts and limits, subtracts alcohol and returns `APPROVED`, `REJECTED` or `MANUAL_REVIEW`.

Gemini reads and interprets, while the code does the calculations and makes the decision. Unclear or failed cases go to manual review. Responses are cached so that an interrupted run can resume.

## High-level solution diagram

```mermaid
flowchart LR
    IN["Inputs<br>claims, invoices, policy"] --> APP["Expense approver<br>command line app"]
    APP <--> AI["Google Gemini<br>reads and classifies"]
    APP --> OUT["results.csv<br>decision and reasoning"]
    OUT --> REV["Reviewer<br>checks MANUAL_REVIEW claims"]
```

## Pipeline Diagram

```mermaid
flowchart TD
    CSV[claims.csv] --> APP[expense_app.py]
    PDF[documents/*.pdf] --> EXT[Gemini: extract invoice data]
    APP --> EXT
    EXT --> DUP[Code: find duplicates]
    DUP --> CLS[Gemini: classify claim]
    POL[policy.md] --> CLS
    CLS --> DEC[Code: apply rules]
    DEC --> OUT[results.csv]
    EXT <-.-> CACHE[(cache)]
    CLS <-.-> CACHE
```

## What I would improve with more time


- Process invoices in parallel, within the API rate limits.
- Handle other currencies
