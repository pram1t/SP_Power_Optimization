## project file structure

sp_power_optimization/ ← git repo root
├── .gitignore # FIRST file. Data/secrets never enter git.
├── pyproject.toml # metadata + dependencies + tool config
├── README.md # what it is, how to set up, how to run
├── PROBLEM.md # your scoping doc (already here)
├── src/
│ └── sp_power/ # the package: all reusable logic lives here
│ └── **init**.py
├── configs/ # YAML configs (step 3)
├── notebooks/ # exploration only, e.g. 01_sizing.ipynb
├── tests/ # tests for src/sp_power
├── data/ # git-ignored: raw/, processed/
├── artifacts/ # git-ignored: models, metrics per run
└── reports/ # outputs you show people
