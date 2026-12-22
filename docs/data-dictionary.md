# Data dictionary: candidate-level election results

One row per candidate per constituency per election.

| Field | Meaning | Type | Rules |
|---|---|---|---|
| state | State or Union Territory | Text | Full name |
| election_type | Lok Sabha or State Assembly | Text | One of the two values |
| election_year | Year of the election | Number | Four digits |
| constituency_number | Official constituency number | Number | As published by the Election Commission of India |
| constituency_name | Constituency name | Text | As published |
| candidate_name | Candidate name | Text | As published |
| party | Party contested for | Text | As published. Independents marked IND |
| votes | Votes received | Number | Whole number, never estimated |
| total_valid_votes | Valid votes in the constituency | Number | Whole number |
| vote_share_pct | Share of valid votes | Number | votes / total_valid_votes x 100, two decimals |
| rank | Position in the result | Number | 1 is the winner |
| margin_votes | Winner's margin over runner-up | Number | Filled for rank 1 only |
| electors | Registered electors | Number | Leave blank if unavailable |
| turnout_pct | Turnout | Number | Leave blank if unavailable |
| source_id | ID from the source register | Text | Required for every row |
| collected_on | Date collected | Date | YYYY-MM-DD |
| notes | Anything unusual | Text | Optional |

Rule: if a value is not available, leave it blank. Never fill it with a guess.
