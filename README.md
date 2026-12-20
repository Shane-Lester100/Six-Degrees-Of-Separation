<div align="center">

# Six Degrees: A Graph-Based Recommendation Engine

**Models a professional network as a property graph in Neo4j, backed by MongoDB documents, and recommends introductions by scoring the skills and interests two people share**

![Python](https://img.shields.io/badge/Python-Plumbum%20CLI-3776AB?logo=python&logoColor=white)
![Neo4j](https://img.shields.io/badge/Neo4j-graph-008CC1?logo=neo4j&logoColor=white)
![MongoDB](https://img.shields.io/badge/MongoDB-documents-47A248?logo=mongodb&logoColor=white)
![Context](https://img.shields.io/badge/built-2019-555555)

</div>

Recommendations like "who should I meet?" are really graph questions: who shares my skills, who works near me, who has worked on the same projects. This tool loads structured network data into two stores at once. Relationships go into Neo4j, where they can be traversed quickly, and each entity's details go into MongoDB, where they can be updated freely. On top of that it answers two ranked queries: people to meet, scored by weighted shared skills and interests, and trusted colleagues, people who share an interest or skill and have worked on the same project.

## At a glance
| | |
|---|---|
| **Problem** | Turn flat CSV exports about people, skills, interests, organizations and projects into something you can ask relationship questions of. |
| **Approach** | A Python CLI validates and loads the CSVs, writes nodes and relationships to Neo4j and matching documents to MongoDB, and runs path and recommendation queries across both. |
| **Queries** | Get all entities of a type, look up one entity, recommend people to meet, and find trusted colleagues. |
| **Stack** | Python, Plumbum (Unix-style CLI), Neo4j over Bolt, MongoDB |
| **Context** | Built in March 2019 for the Big Data seminar at Hunter College, taught by Professor Lei Xie. The data in `mock-data/` is made up. |

## How this repo was made
I built this in March 2019 for the Big Data seminar at Hunter College, taught by Professor Lei Xie, and the code is unchanged since. I updated this README from the original, which is available below, in collaboration with Claude.

## Data model
Neo4j holds the relationships:

```mermaid
flowchart LR
    U["User<br/>user_id: int (key)<br/>first_name: str<br/>last_name: str"]
    P["Project<br/>project_name: str (key)"]
    S["Skill<br/>skill_name: str (key)"]
    O["Organization<br/>organization_name: str (key)"]
    I["Interest<br/>interest_name: str (key)"]
    U -->|":works_on<br/>date_created: Date"| P
    U -->|":is_skilled_at<br/>skill_level: int (1–10)"| S
    U -->|":in_sector<br/>org_type: G, U or C"| O
    U -->|":is_interested_in<br/>interest_level: int (1–10)"| I
    O -->|":distance<br/>miles: int (1–10)"| O
```

MongoDB holds one document per entity, keyed the same way. The fields below are written at load time and are read-only; anything added afterwards can be updated freely.

| Document | Read-only fields |
|---|---|
| User | user_id (key), first_name, last_name |
| Project | project_name (key) |
| Skill | skill_name (key) |
| Interest | interest_name (key) |
| Organization | organization_name (key), sector (G, U or C) |

G, U and C stand for government, university and company.

<sub>Redrawn in Mermaid from the original UML diagram ([original image](data_model_collaborator.png)).</sub>

## How the recommendations work
- **People to meet** (`-r <user_id>`). Candidates share at least one skill or interest with the user and either work at the same organization or within 10 distance units of it. Each candidate's score is the sum, over shared skills and interests, of the user's weight times the candidate's weight. Example: user 1 weights interest `i1` at 7, and user 2 has `i1` at 10, so user 2 scores 7 × 10 = 70.
- **Trusted colleagues** (`-t <user_id>`). People who share at least one interest or skill with the user and have worked on the same project. The command asks whether to match on interests or skills.

## Run it
You'll need local Neo4j and MongoDB instances. Connection settings live in `config/db.yaml`, which ships with local development defaults; change them to your own.
```bash
git clone https://github.com/Shane-Lester100/Six-Degrees-Of-Separation.git
cd Six-Degrees-Of-Separation
python -m venv venv && source venv/bin/activate
pip install -r requirements.txt
cd src
python collaborator.py -m mock-data/load_all_data.yaml   # load everything
python collaborator.py -a skill                          # list all skills
python collaborator.py -s user,1                         # one user's details
python collaborator.py -r 1                              # people user 1 should meet
python collaborator.py -t 1                              # user 1's trusted colleagues
```
`how_to_use.md` covers every command and the exact CSV formats.

## Project structure
```text
config/db.yaml          # Neo4j and MongoDB connection settings
src/
├── collaborator.py     # the CLI: load, update, delete and query commands
├── utility_functions.py
├── db/                 # Neo4j and MongoDB services and the document schema
└── mock-data/          # sample CSVs and load_all_data.yaml
how_to_use.md           # full command and data-format guide
```

## Design decisions
- **Two stores, one load.** Graph traversals are fast in Neo4j, while free-form details are easier in MongoDB, so every load writes to both and keeps them keyed the same way.
- **Read-only loaded fields.** Fields written at load time can't be edited later, which protects the relationships the queries depend on. Anything added afterwards can be changed freely.
- **Forgiving column names.** Headers are normalized (case, spaces and underscores ignored), so `User_id`, `userid` and `user id` all load.

## What I'd do next
- Replace the 1–10 distance scale with real distances.
- Add a layer that turns raw social media exports into the CSVs the loader expects.
- Add descriptive statistics and text analysis of each person's profile.

---
<sub>Built by <b>Shane Lester</b>, data analytics director building AI products for pricing, billing and data quality. <a href="https://www.linkedin.com/in/shane-l">LinkedIn</a> · <a href="https://github.com/Shane-Lester100">GitHub</a></sub>

<details>
<summary><b>Original README (2019)</b></summary>

# Six Degrees Of Separation

This command-line tool processes structured social media data. When the data is separated into people, skills, interests, and organizational groups, it can be run through a pipeline designed to process and structure its relationships for queries and analytics. Once the data is in the proper structure (which is discussed in "How to insert data on each load in instructions.md), it can be pulled, stored, and analyzed through the data pipeline for insight.

Currently, the commands are basic explanation queries, like "what kind of relationship does this person have with other entities"), and two more advanced queries. One gives recommendations, like who to reach out to in their network or what skills/ groups to join, and the other is a list of the most trustworthy people in their network based on the degree of connection and other similarities. The algorithms are simple to understand and are both explained in instructions.md.

## System Architecture

The interface is a Python command-line tool. It has a similar feel to other Unix tools because of the library Plumbum, which makes it simple to use flags and outputs recognizable structured information similar to all other Unix tools.

Python is used for data processing where the relationship structure of the entities is formed and commands are processed for analysis. The end output for storage commands and the input for queries/ analytics are two databases, Neo4j and MongoDB. Neo4j allows for fast storage and queries on graphs. MongoDB's flexible data structure allows for each entity to store textual data for analysis and extend the structure when necessary.

## Current state of the project

All of the core logic is implemented, but richer queries involving more advanced analytics would be nice. A descriptive statistics interface would make for a much richer experience, especially if they involve a natural language processing library like Textblob.

The major limitation of this application is the missing software layer to process social media data down into CSV files for input into the pipeline. However, with NLP libraries like Textblob, it should be somewhat straightforward to implement that layer.

Also, some of the input information is not as developed as it should be. For example, the distance is a number from 1-10 when it should be miles or something more intuitive. It was built that way to implement all the core logic rapidly.

Additionally, it could use a frontend. The command-line interface isn't as accessible and a "click and drag" interface would be much easier to use for most people.

No major updates have been made since May 2019.

</details>
