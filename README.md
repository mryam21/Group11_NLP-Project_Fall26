# Do LLMs Know Pakistan? Factual Knowledge in English, Urdu and Punjabi

CS 5316 NLP Theory and Applications (Fall 2026), Group 11

- Sana Jamal Ansari (27100196)
- Faryal Inayat (27100448)
- Iqra Khurram (27100376)
- Mariyam Liaqat (27100115)

This repo has the code, dataset and results for our project. We test how much Qwen2.5 (7B and 1.5B) knows about Pakistan
compared to global topics, in English, Urdu and Punjabi (Shahmukhi).

- Setup 1: the normal generation head (we prompt the model and it answers in JSON)
- Setup 2: we replace the generation head with a classification head and train it with LoRA on English only
- Translate-to-English: we translate the Urdu/Punjabi questions to English first (with Qwen itself and with NLLB)
  to check if the problem is the language or missing knowledge

## What's in here

```
data/
  questions.json        our dataset: 200 questions (150 Pakistani + 50 global control questions)
                        each one has a correct answer, a wrong answer and a source, in English, Urdu and Punjabi
notebooks/
  01_setup1_baseline_qwen7b.ipynb          setup 1 (open + verify tasks), Qwen 7B, Gemini as judge
  02_setup1_baseline_qwen1.5b.ipynb        same for Qwen 1.5B
  03_translate_to_english_qwen_self.ipynb  Qwen translates the Urdu/Punjabi questions itself, then setup 1 in English
  04_translate_to_english_nllb.ipynb       same but translated with NLLB-200 (600M)
  05_setup2_classifier_qwen7b.ipynb        setup 2: classification head + LoRA, 5-fold CV, Qwen 7B
  06_setup2_classifier_qwen1.5b.ipynb      same for Qwen 1.5B
  07_final_tables_and_figures.ipynb        makes the tables and figures in our report from results/raw_outputs
results/
  raw_outputs/    all model replies, judge grades, translations and setup 2 predictions from our runs
  tables/         G11_final_tables.xlsx (all numbers) and tables.tex (the tables in the report)
  figures/        fig1_translate and fig2_setup1_vs_setup2 (png + pdf)
requirements.txt
```

Notebooks 01-06 are saved with the outputs from our actual Kaggle runs, so you can see the results without running them.

## How to run

We ran notebooks 01-06 on Kaggle (GPU T4 x2, internet on):

1. Add two Kaggle datasets as input: one with `data/questions.json`, and one with the `.jsonl` files from
   `results/raw_outputs/`. The second one is so a run can continue from earlier results, because Kaggle starts
   every run with an empty output folder.
2. For notebooks 01-04, add a Gemini API key as a Kaggle secret called `GEMINI_API_KEY`. It's used for the judge
   (gemini-3.5-flash-lite). 05 and 06 don't need it.
3. Save & Run All. Outputs go to `/kaggle/working/outputs`.

Run them in order: 01 and 02 (setup 1), then 03 and 04 (translate-to-English), then 05 and 06 (setup 2, these use the
saved translations from 03/04 and compare with setup 1). Every notebook skips what's already saved, so if a run
stops halfway you can just run it again.

Notebook 07 doesn't need a GPU. Run it from inside `notebooks/` and it reads `../results/raw_outputs/` and saves to
`../results/tables/` and `../results/figures/`.

Rough run times on a Kaggle T4: 01 ~1.5 h (mostly the judge, it waits 6.5 s between calls because of the Gemini free
tier), 02 ~2 h, 03 ~1.5 h, 04 ~1 h, 05 ~25 min, 06 ~10 min.

## Settings we used

- Models: Qwen2.5-7B-Instruct and Qwen2.5-1.5B-Instruct, both loaded in 4-bit, greedy decoding,
  max 128 new tokens (48 for the Qwen self-translation step)
- Setup 1: open task graded by Gemini as correct / hallucinated / declined ("I don't know" answers are marked declined
  directly). Verify task: each question is asked once with the right answer and once with the wrong one.
  Replies that can't be parsed count as wrong.
- Translate-to-English: the question and both answers are translated, then we use the same English prompts.
  Translation quality is measured with chrF against our own English questions.
- Setup 2: `AutoModelForSequenceClassification` with 2 labels + LoRA (r = 16, alpha = 32, on q/k/v/o), 3 epochs,
  batch size 8, lr 2e-4, trained only on English pairs. 5-fold cross-validation split by question, tested on English,
  Urdu, Punjabi and the translated Urdu/Punjabi.

Packages are in `requirements.txt`.
