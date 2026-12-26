# Ferncastle Home support bot

This notebook answers questions about fictional furniture purchases. Each turn combines policy evidence from the course PDF with the signed-in customer's records. The date is frozen at 15 February 2027, as required by the assignment.

## Run in Google Colab

1. Use a personal Supabase project. In the SQL Editor, run the course file `ferncastle_seed.sql` once. It drops and rebuilds the entire `ferncastle` schema. Skip that step if the supplied data is already loaded. The expected counts are 15 customers, 30 products, 42 orders and 64 lines.
2. Open `Ferncastle.ipynb` in Colab. Enable notebook access to two secrets named `OPENAI_API_KEY` and `SUPABASE_DB_URL`. Use the PostgreSQL Session pooler URI from **Connect**. To avoid editing the URI, leave its password placeholder intact and set a third secret, `SUPABASE_DB_PASSWORD`, to the raw database password. If the URI is already complete, encode special characters in its password and omit the third secret.
3. Leave `MODE` set to `live`, choose **Runtime → Run all**, and read the counts and outputs. This uses the OpenAI API and may incur charges. The notebook includes the original PDF and CSV bytes so it can run without Drive or a second upload. The seed runs separately in the SQL Editor.
4. Compare the full answers with the assignment. The checker uses wording patterns and can miss errors or flag a correct paraphrase. Record any manual judgment with a reason in `REVIEWS` and actual fixes in `FIXES`. Rerun the report and download cells after edits. Preserve any earlier failed runs before retrying.
5. Use the results ZIP from the same run for `tests.md` and the T12 screenshots. If the screenshot tool fails, open the exported HTML and capture the order panel and every evidence panel manually. Keep the detailed JSON log private unless it has been reviewed.

## Design

- **Index.** pypdf strips the repeated footer and skips the cover. Each numbered subsection is a single chunk, including its table. Headings with no content are omitted. This gives 26 chunks with no overlap, and page metadata follows text across page breaks.
- **Search.** The live version stores normalized `text-embedding-3-small` embeddings in memory in a NumPy matrix. This corpus is small enough for exact cosine search. The question retrieves three chunks using 70% dense similarity and 30% word and bigram TF-IDF. Each topic expansion adds its best hit, scored with 70% heading similarity and 30% of the hybrid score. Duplicate sections are merged. Definitions, counting conventions and contact details (1.2, 1.3 and 11) are added from the PDF if absent. The number of unique sections varies. Missing or inaccessible order IDs are rejected before policy search.
- **Orders.** The application supplies a customer ID for each independent conversation. In production this must be bound to a verified login. All PostgreSQL queries are fixed SELECT statements with customer and order IDs bound as values. A SQL predicate scopes the join before records reach the model. The transaction is read-only. No arbitrary SQL tool exists. Notes are reduced to a presence flag in SQL. Names, addresses, emails and the original note text never enter the prompt.
- **Reasoning.** A single pipeline selects relevant lines, extracts numbers and supporting phrases from retrieved policy text, calculates candidate findings and asks `gpt-5.4-mini` to answer from those findings, the evidence and the scoped records. Only the retrieved subset enters the prompt. Python handles calendar arithmetic and Decimal amounts, rounded half up per line. Each pickup estimate groups the eligible items in one order together. Neither test numbers nor expected amounts are input to the bot.
- **Checks.** The output guard verifies cited section IDs, order references, dollar amounts, selected dates and action claims. It retries once after validation errors and then uses the calculation summary or refers the customer to care. API errors are reported separately. The guard cannot establish the truth of every sentence. Trace data includes returned rows, selection, source text, scores, calculator findings and rejected drafts. Traces are for course evaluation, outside the customer-facing answer.
- **Local comparison.** Set `MODE` to `local` and rerun all cells to use read-only SQLite populated from the supplied CSV files, TF-IDF vectors and the extractive calculation summary. This uses no hosted model. The report and evidence identify which mode ran. The two modes should be evaluated separately.
- **Limits.** The extractors and routing vocabulary depend on this policy's headings, English wording and tables. A different PDF format needs new regression tests. The seed has no price-match history or proof of item condition. Before production, use a restricted database role, authenticated identity, protected logs and staff review for ambiguous requests.

## References

The course materials are *AI Agents Homework — Ferncastle Support Bot*, sections 2–7, *Ferncastle Home Customer Policy*, the four course CSVs, and the RAG slides, especially slides 14–22. All store data is fictional.

[Supabase database connections](https://supabase.com/docs/guides/database/connecting-to-postgres) · [Embedding model](https://developers.openai.com/api/docs/models/text-embedding-3-small) · [GPT-5 mini](https://developers.openai.com/api/docs/models/gpt-5.4-mini) · [Structured outputs](https://developers.openai.com/api/docs/guides/structured-outputs)

## Live results

The [original live report](tests.md) records 14 automatic passes and one failure, plus two additional issues found in manual review. [T12 screenshots](T12) show the returned rows and all nine retrieved sections from the exported live HTML. See the [reflection](reflection.md).
