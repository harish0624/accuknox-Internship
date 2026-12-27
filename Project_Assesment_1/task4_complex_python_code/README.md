# DefectTrace AI

Sometimes the same fault keeps showing up on circuit boards as they are being made. Someone then has to go through inspection records, machine settings and supplier records to find out why. I built this project to do that work.

It spots the problem, finds the likely reasons in the data and suggests how to fix them. It waits for an engineer to say yes, and then checks if the fix really worked.

I started it for a hackathon task about finding why factory defects happen. Later I added a part that looks at pictures of boards to find faults. This part is called MX01 in the files.

All the factory data here is made up. I created it myself and hid known causes inside it, so I can check if the system finds them. Please also read "Things to keep in mind" near the end.

## What you can do with it

The app is a web page built with Streamlit. It has these tabs:

- Dashboard: a quick view of open cases and how the search for causes is going.
- 1. Incident: how often each production line makes faulty boards, compared with the target.
- 2. Investigation: the likely causes in order, how sure the system is, and why. Things that only looked like causes are listed as ruled out.
- 3. Corrective actions: the suggested fixes, shown as tasks. Nothing happens until you approve them.
- 4. Verification: compares the fault rate before and after the fix. If the fix worked, you can save the case for later.
- 5. Impact and 8D report: a rough cost of the problem and the money saved. You can also download a Word report in the 8D format, which is a common eight step problem report.
- 6. Benchmark: makes fresh sets of factory data and counts how often the right cause is found.
- 7. Visual inspection (MX01): finds and names faults in board pictures, even when the pictures are poor.
- 8. Real PCB images: the same idea tried on scans of real circuit boards. You can also try your own pictures here.

The sidebar has three examples you can try:

- Day 30: a stencil on Line 2 has been used for too long. A stencil is the thin sheet used to put solder paste on a board.
- Day 34: a bad batch of capacitors (a small electronic part) affects all lines.
- Day 44: a heater is failing in the soldering oven on Line 3.

## How to run it

```
python -m pip install -r requirements.txt
streamlit run app.py
```

The project can use Gemini, Google's AI model. To turn it on, make a file named `.env` in the same folder as `app.py` and add your key:

```
GEMINI_API_KEY=your_key_here
GROQ_API_KEY=optional_backup_key
```

The app still works without a key. It then follows simple fixed rules instead of asking the AI. Never upload your `.env` file. It is already listed in `.gitignore`, so Git will skip it.

The data in the `data/` folder was made with this command:

```
python generate_defecttrace_data.py --out data --seed 42
```

The file `ground_truth.json` lists the hidden causes. It is only used to score the results. The system never sees it.

## How it works

This is a normal Python program, and the main file is `src/orchestrator.py`. It does not use any AI agent toolkit. Each step is a simple function, and the program calls them one after another.

Only two steps use Gemini. All the numbers and maths come from my own code.

```mermaid
flowchart TD
    DATA["What goes in<br/>inspection records, machine settings,<br/>parts and suppliers, work shifts,<br/>old cases and old fixes"]
    IMG["Board pictures<br/>(camera or scan)"] --> QG{"Picture check<br/>is it sharp, well lit<br/>and lined up?"}
    QG -- "cannot be used" --> RT["Take the picture again<br/>no result is given"]
    QG -- "good enough" --> VIS["Compare with a good board<br/>and name each fault"]
    VIS -- "inspection records" --> DATA
    DATA --> T["1. First check<br/>is the fault rate twice the target?"]
    T -- "no" --> STOP(["Stop: all lines are fine"])
    T -- "yes, open cases, worst first" --> E["2. Evidence<br/>rank suspects and test them again"]
    E --> M["3. Memory<br/>find similar old cases"]
    M --> H["4. Causes (Gemini)<br/>list likely causes in order"]
    H -- "Gemini fails or gives<br/>no real proof" --> HF["Use fixed rules instead"]
    HF --> C
    H --> C["5. Fixes (Gemini)<br/>stop the damage, fix it, prevent it"]
    C -- "no believable cause" --> ESC(["Send to an engineer"])
    C --> G{"Engineer approval<br/>every task starts as waiting"}
    G -- "rejected" --> OPEN(["Case stays open"])
    G -- "approved" --> FIX["The fix is carried out<br/>in the factory systems"]
    FIX --> VER["6. Check the result<br/>before and after"]
    VER -- "it worked" --> L["7. Learning<br/>save the case"]
    VER -- "did not work or not clear" --> RO(["Open for another look"])
    VER -- "too early to tell" --> WAIT(["Wait for more data"])
    L -. "used again if it comes back" .-> M
```

A picture of the workflow is also saved in `docs/workflow_graph.png`.

### What goes in

- A record for every inspected board: time, line, shift, operator, batch of parts, type of fault and where it is.
- Machine settings for every hour, such as how long the stencil has been used, oven heat, part placement error and air moisture.
- Details of part batches, suppliers, operators, old cases and fixes used before.
- Board pictures from a camera or scanner.

### What comes out

- A case that says which fault it is, which lines have it and how bad it is.
- A list of suspects, with the numbers behind each one.
- Likely causes in order, each with a confidence score and a check the engineer can do.
- A list of tasks waiting for approval, a check of the result, a cost estimate and a Word report.
- For pictures: the type of each fault, where it is and how sure the system is. If the picture is too poor, it asks for a new one.

### The steps

1. First check (`src/triage.py`). A case is opened when one type of fault happens at twice its target rate. If many lines have it, the parts or materials are the likely problem. If only one line has it, that line's machines are the likely problem.
2. Evidence (`src/evidence.py`, `src/tools.py`). The program looks at every possible reason, such as shift, operator, batch, supplier and machine settings. It ranks them by how much the fault rate goes up with each one. Then it tests each one again while keeping the other things the same. This removes suspects that only look bad because they happen to appear together with the real cause.
3. Memory (`src/memory_agent.py`). It looks for similar old cases. It cannot see cases dated after the day being studied.
4. Causes (`src/hypothesis.py`, `src/confidence.py`). Gemini reads the evidence and suggests causes in order. My code checks them and works out the confidence score.
5. Fixes (`src/capa.py`). Gemini writes a draft of what to do now, how to fix the problem and how to stop it coming back. My code checks the team and priority, and creates the tasks.
6. Approval. An engineer approves or rejects each task in the app.
7. Checking the result (`src/verification.py`). It compares the same length of time before and after the fix. It uses a maths test to see if the change could just be luck. It also compares with lines that never had the problem.
8. Learning (`src/learning.py`). If the fix worked, the case is saved so it can help next time.

### What the program remembers

- A `report` object, returned by `run_investigation`. It holds `status`, `case`, `other_open_cases`, `evidence_pack`, `similar_past_cases`, `hypotheses`, `capa`, `engines`, `guardrail_issues` and `trace` (how long each step took). Each step reads what the earlier steps wrote.
- Your approvals, saved as `{ticket_id: APPROVED or REJECTED}` while the browser is open. A task not in this list is still waiting.
- Learned cases, saved as one CSV file for each browser session in `data/sessions/`.
- Saved AI answers in `cache/` and saved investigations in `reports/`.

### When it stops or takes another path

- If no fault is above its limit, it stops.
- If a picture is too blurry, too dark, badly lit or cannot be lined up, it asks you to take it again.
- If Gemini is down, sends back something unreadable or suggests nothing backed by real proof, fixed rules do the job instead. Before that, the program tries again, tries other Gemini models and can switch to another AI service called Groq.
- If a suspect fails the second test, it is moved to the ruled out list.
- If the top score is low, or two causes are very close, the case is marked for a person to look at.
- If there is no believable cause, no fixes are suggested and the case goes to an engineer.
- After a fix, the result can be: worked, partly worked, not clear (the other lines got better too), did not work, or too early to tell. If a fix fails, an engineer is asked to open the case again. The program does not restart on its own.

### What Gemini can and cannot do

Gemini cannot run code or read the data. It only sees a short summary of the numbers that my code worked out, and it replies in a fixed format called JSON.

My code does the real work with these functions:

- `rank_factors`, `stratified_check` and `daily_rate` in `src/tools.py`: rank suspects, test them again and track the fault rate over time.
- `find_similar_cases` in `src/memory_agent.py`: look up old cases.
- `score_hypothesis` in `src/confidence.py`: work out the confidence score.
- `verify_fix` and `estimate_impact`: check the fix and estimate the cost.

I did it this way so that every number can be worked out again, and so my code can check what the AI says. A good next step could be letting the AI choose which functions to run.

### How I stop it from making up causes

- The AI only sees numbers that come from the data.
- If it mentions proof that is not in the summary, that proof is thrown out.
- The confidence score is based on six things: how big the effect is, how strong the maths is, how many faults there are, how well the suspect passes the second test, how much of the problem it explains, and whether other clues and old cases agree. Gemini can lower this score but can never raise it.
- False suspects are listed as ruled out. For example, a supplier may look guilty only because of one bad batch.
- A person approves every action, and the data is checked after the fix.
- The Benchmark tab tests the whole system against the hidden causes.

## The picture inspection part (MX01)

The aim is to learn from pictures of good and faulty boards. For each fault it finds, it tells you what it is, where it is and how sure it is. Tab 7 uses made up board pictures where the right answers are known. Tab 8 uses real scans that are free to use for research.

In short, it works like this:

1. It checks that the picture is sharp, well lit and lined up. If not, it asks for a new one.
2. It lines the picture up with a picture of a good board and evens out the lighting. This way a tilted or shaded photo can still be compared.
3. It finds the spots that are different and names each one using a method called Random Forest, which makes a decision by combining many small decision trees.

To train the model for the made up boards:

```
python train_vision.py
```

To download the real scans into `data/deeppcb`:

```
python fetch_deeppcb.py
```

To train and score the model on the real scans:

```
python train_real.py
```

The real scans come from a set called DeepPCB (Tang et al., "On-line PCB Defect Detector On A New PCB Defect Dataset"). The authors only allow it to be used for research, so the pictures are not included here and Git is set to skip that folder. Please do not upload them. If you show results from them, please mention the paper. The boards are real, but the authors added the faults themselves.

You can read more in `MX01_CASE_STUDY.md`.

## Results so far

All these numbers come from tests on data the system did not learn from, and they are exactly what my code printed. They do not promise the same results in a real factory.

For the main project, I tested it on fresh random data 105 times. It found the right cause and rejected the false ones 103 times. I kept the two misses and did not change the test to hide them.

The picture results use these three measures:

- Precision: of all the faults it reported, how many were real.
- Recall: of all the real faults, how many it found.
- F-score (also written F1): one score that combines the two. The best possible is 1.

On real circuit board scans (500 official test pairs):

- F-score 0.924, precision 0.981, recall 0.873.
- On board designs it had never seen, the F-score was 0.914.
- When one whole board design was left out of training at a time, the F-score ranged from 0.854 to 0.972.

On the same scans, changed to look like they were photographed again:

- F-score 0.776 with small changes and 0.594 with big changes.
- It was still mostly right about the faults it reported, but it missed more of them because blur hides very small faults.

On made up boards:

| Picture conditions | F1 | Pictures sent back to be taken again |
|---|---|---|
| Perfect, like a lab | 1.00 | 0 percent |
| Like a factory camera | 0.94 | 5 percent |
| Very poor | 0.65 | 12 percent |

## Things to keep in mind

- The factory data is made up. Real data would need to be arranged in the same way, and the results would be different.
- Numbers can show that two things happen together, but not that one causes the other. That is why a person approves the action and the fix is checked later.
- The costs shown are guesses that you can change. They are not real factory figures.
- Made up boards are easy to work with, so real results would likely be lower. The camera problems are also imitated, not taken from a real camera.
- I have not tested it on photos of real built boards with soldering faults.
- The makers of DeepPCB report 98.6 percent on a score called mAP, using a more advanced kind of AI called deep learning. My method is simpler and does not do as well.
- The free version of Gemini limits how often you can use it. Saved answers and fixed rules keep the demo working when the limit is reached.

## Putting it online with Streamlit Community Cloud

1. Run this once with your key. It saves Gemini's answers for the three examples so the online app can show them again.

```
python warm_cache.py
```

2. Run this to check the packages, data, three examples and picture models.

```
python preflight.py
```

3. Upload the folder to a public GitHub repository. Include `cache/`, `reports/` and `models/`. Leave out `.env` and the DeepPCB pictures.
4. Go to share.streamlit.io and create an app from your repository. Choose `app.py` as the main file and Python 3.11 or 3.12.
5. In the app's Secrets settings, add `GEMINI_API_KEY = "your_key"`.
6. Free apps go to sleep after 12 hours with no visitors, so open the link a little before you show it to anyone.

Each visitor gets their own saved learning, and the saved answers work without a key.

## What is in the folders

- `app.py`: the app itself.
- `src/`: the steps above, plus `llm.py` (talks to the AI, tries again when needed and saves answers), `impact.py`, `report_8d.py`, `benchmark.py`, `dashboard.py` and `theme.py`.
- `src/vision/`: the picture inspection code, including making board pictures, imitating camera problems, lining up pictures, finding faults, the real scan model and its tabs.
- `data/`: the made up factory data.
- `models/`: trained models and their scores.
- `cache/` and `reports/`: saved AI answers and saved investigations.
- `train_vision.py`, `train_real.py`, `fetch_deeppcb.py`, `warm_cache.py`, `preflight.py`: small helper programs.
- `.streamlit/config.toml`: the app's colours.
