# LifePilot
AI course project by Faiqa Umar and Anisa Khan. Python 3.9+.

    pip install -r requirements.txt
    streamlit run app.py       # web app
    python scheduler.py        # compare A*, UCS, GBFS on an example week
    python test_scheduler.py   # check A* and UCS against brute force
    python test_app.py         # parser and app checks

Example input: "AI quiz on Monday 3 hours"
Output: editable task fields and a 7-day study plan.

    python models.py           # train and evaluate models, writes results/metrics.txt

The app suggests hours (Linear Regression, KNN, ANN compared) and priority
(Decision Tree, ANN compared). The user can override both.

Data: data/tasks.parquet from https://huggingface.co/datasets/samder03/Project1
by Sam Der and Smriti Chopra, MIT license. 

    python risk.py             # late-risk models, writes results/risk_metrics.txt
    python prepare_oulad.py    # only to rebuild data/late_risk.csv.gz from files in raw/

Late-risk data: derived from the Open University Learning Analytics dataset
(Kuzilek, Hlosta, Zdrahal 2015, https://doi.org/10.24432/C5KK69), CC BY 4.0.

    python tasktype.py         # task-type model (Logistic Regression, KNN)

Task-type training sentences are synthetic (make_task_sentences.py). Add sentences
written by people to data/task_sentences_real.csv to test the model on real input.

data/task_sentences_ai_test.csv holds 30 AI-written test sentences. They are not real student data.

## Features and limits
Add tasks in a sentence, log progress, delete tasks and get a 7-day plan.
planner.py builds the search problem. If A* exceeds its node limit the app falls back
to Greedy Best-First Search, then to an earliest-deadline rule, and says so.
Tasks are kept only for the current browser session and are lost on refresh.
