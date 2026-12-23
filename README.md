# Expense Tracker and Approver

A command line app that checks employee expense claims against their invoices and the expense policy.

## How to run

You need [Python](https://www.python.org/downloads/) 3.10 or newer and your own Gemini API key (step 3).

1. Download the project: on the GitHub page choose **Code > Download ZIP** and unzip it, or use `git clone`. Open a terminal in the project folder.

2. Install the packages:

   ```
   python -m pip install -r requirements.txt
   ```

3. Set up your Gemini API key.

   - Open [Google AI Studio](https://aistudio.google.com/apikey) and sign in with a Google account.
   - Click **Create API key** (accept the terms or pick a project if asked), then copy the key.
   - Open the `.env` file in the project folder with a text editor. On Windows run `notepad .env`, on macOS or Linux run `nano .env`.
   - Replace `YOUR_GEMINI_KEY` with your key, without quotes or spaces, and save:

     ```
     GEMINI_API_KEY=YOUR_GEMINI_KEY
     GEMINI_MODEL=gemini-3.1-flash-lite
     ```

   The file must be named exactly `.env` (not `.env.txt`) and sit next to `expense_app.py`. Keep your key private: do not commit or share this file once your key is in it.

   If you get a key error, check the value in `.env`. A `GEMINI_API_KEY` or `GOOGLE_API_KEY` already set on your computer can take priority over it, so remove that variable and open a new terminal.

4. Run the app:

   ```
   python expense_app.py claims.csv documents
   ```

On macOS or Linux, use `python3` instead of `python`.

The run takes several minutes. A `503` or `429` message means the service is busy or a rate limit was reached, and the app retries by itself. Check `results.csv` for processing errors, and run again if there are any.

The output is `results.csv` with the columns `id, category, amount_eur, decision, reasoning`. `amount_eur` is the claimed amount. For approved claims, `reasoning` states how much to reimburse.

## AI model

Google Gemini, `gemini-3.1-flash-lite`. Gemini was a project requirement. It reads PDFs directly and returns JSON that follows a set schema. The lighter model was chosen for speed on simple invoices. You can change it with `GEMINI_MODEL`.

## How results are produced

1. **Extract:** Gemini reads each PDF separately, without seeing the claim.
2. **Find duplicates:** the code compares file contents, and vendor tax ID plus receipt number.
3. **Classify:** Gemini picks the category and judges business purpose, personal use and whether a client is named.
4. **Decide:** the code checks amounts and limits, subtracts alcohol and returns `APPROVED`, `REJECTED` or `MANUAL_REVIEW`.

Gemini reads and interprets, while the code does the calculations and makes the decision. Unclear or failed cases go to manual review. Responses are cached so that an interrupted run can resume.

## What I would improve with more time

- Measure accuracy against a hand-labelled set of invoices.
- Add automated tests for every policy rule.
- Read the policy limits from one config file, as they are currently repeated in the code.
- Process invoices in parallel, within the API rate limits.
- Catch near-duplicates, such as a rescanned receipt with an unreadable number.
