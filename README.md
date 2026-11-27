# OptiStore

I'm a third-year engineering student and I'm rebuilding OptiStore from scratch, mostly to learn. The idea is a tool that looks at where a company keeps its files (local folders, AWS S3, Azure Blob), finds the waste, and suggests cheaper ways to store things.

I already built a first version of this in an older repo (`optistore-ai`). This time I'm redoing it step by step, because I want to understand every piece instead of just having it work. So this repo is a work in progress, and right now it's small.

## What I want it to do in the end

- scan local folders, S3 and Azure Blob
- find duplicate and near-duplicate files
- predict which files are likely to be used again
- recommend cheaper storage tiers
- answer questions about my own files (a chatbot over the content)
- run an agent that proposes changes, but never applies one without my approval

None of that exists yet, apart from the two experiments below.

## Where it stands today

The repo has two small prototypes, both using the `all-MiniLM-L6-v2` sentence embedding model. I picked it after trying three embedding models and comparing them on the same data.

**`optistore/semantic_search.py`**
Embeds 20 short sentences in 5 groups (cloud costs, cold/archive storage, duplicate files, privacy and access, and a group of random everyday sentences as noise), puts them in a FAISS index, and runs 10 test queries against it. A few of the queries are deliberately off-topic (weather, baking a cake, quantum computing) to see what happens when nothing in the index should match.

**`optistore/near_duplicate_test.py`**
Takes 20 pairs of sentences in 4 categories (identical edit, paraphrase, tricky, unrelated) and prints the cosine similarity of each pair.

### What I found

The "tricky" pairs are the ones where a tiny change flips the meaning: "30%" vs "3%", "must" vs "must not", "a.m." vs "p.m.". The model scores these about as high as pairs that really are near-duplicates. So embeddings alone can't tell me "these two files say the same thing" from "these two files say opposite things".

I'm keeping this on purpose, because it's the reason I'll later need a conflict check and probably a fine-tuned model instead of trusting plain similarity.

## Running the prototypes

I'm on Windows 11, so these are the PowerShell commands:

```powershell
python -m venv .venv
.venv\Scripts\activate
pip install -r requirements.txt
python -m optistore.semantic_search
python -m optistore.near_duplicate_test
```

Run them from the root of the repo, not from inside `optistore/`, because they import the sentence lists from `tests/`. The first run downloads the model, so it needs internet and takes a bit longer.

This setup is temporary. In the next step I'm moving to a proper `uv` project and moving these scripts into an `experiments/` folder.

## Notes about the repo

- The files in `tests/` are not pytest tests. They're just the data (sentences and pairs) the scripts use. I'll move them and write real tests later.
- I only write down numbers that I actually measured and can reproduce. Anything simulated will be labelled as simulated.

## License

Not decided yet.