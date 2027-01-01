# Datasets analysis



## 1.CUAD dataset Analysis

### 1-1. Dataset Structure and Format

CUADv1 dataset is in json format and its structure is as follow:

```text
CUADv1.json [dict]
│
├── version [key : str]
│
└── data [key : list of dictionaries]
    │
    └── contract [dict]
        │
        ├── title [key : str]
        │
        └── paragraphs [key : list of dictionaries]
            |
            └── paragraph [dict]
                │
                ├── qas [key : list of dictionaries]
                │   │
                |   └── QA record [dict]
                │        │
                │        ├── id [key: str]
                │        ├── question [key: str]
                │        ├── answers [key : list of dictionaries]  
                |        |       |
                │        │       └── answer [dict]
                │        │           ├── text [key: str]
                │        │           └── answer_start [key: int]
                │        │
                │        └── is_impossible [key: bool]
                │
                └── context [key: str]
```


### 1-2. Dataset Statistics

| Property | Quantity |
| --- | --- |
| Total contracts | 510 |
| Paragraphs per contract |	1 |
| QA records per contract | 41 |
| Total QA records | 20,910 |
| Distinct QA categories per contract |	41 |
| Unique QA IDs | 20,910 |
| Answer per contract | 0-55 |



### 1-3. Dataset Metadata

| Feature | Description | Note |
| --- | --- | --- |
| data | All the contracts records | --- |
| title | Contract title | One title per contract |
| context | Textual content of the contract | One context per contract |
| id | Unique identifier associated with a contract and a legal category | Each contract has 41 ids |
| question | Question associated with a legal category | Each contract has 41 questions |
| is_impossible | Indicates whether the question is unanswerable | True means no answer is available; False means an answer is available |
| text | Answer provided for a question | Possible to be not provided | Each answer dictionary contains one answer text. Each question might have more than one answers |
| answer_start | Starting character position of the answer within the context | Used to locate the answer in the contract text |



### 1-4. Data Quality assessment

Several checks were performed to assess the completeness and consistency of the CUAD dataset.

**Contract-level validation**

- All 510 contract records contain a non-null and non-empty `title`.
- All contracts contain a non-empty `paragraphs` list.
- Each contract contains exactly one paragraph object.
- Contract contexts were checked for null and empty values.

**QA-level validation**

- Each contract contains exactly 41 QA records, resulting in 20,910 QA records across the dataset.
- All QA IDs are non-null and non-empty.
- All 20,910 QA IDs are unique.
- The contract-title component of each QA ID matches the title of its corresponding contract.
- The category encoded in each ID appears in its corresponding question.
- Each contract contains 41 distinct categories, and all contracts share the same set of categories.
- Questions were checked for null and empty values.

**Answer-level validation**

- The `answers` field is a list of dictionaries, with each dictionary containing `text` and `answer_start`.
- Some `answers` lists are empty. This is consistent with the `is_impossible` field: whenever `is_impossible` is `True`, the `answers` list is empty; whenever it is `False`, the list is non-empty. Therefore, empty answer lists do not represent missing or invalid data.
- All existing answer texts are non-null and non-empty.
- All `answer_start` values are non-null integers.
- Answer texts were compared against their corresponding contract contexts at their annotated starting positions to validate the consistency of the answer annotations.

**Overall Assessment**

The performed checks indicate that the dataset has a consistent structure and that the examined fields satisfy the expected completeness and consistency conditions. Empty answer lists are meaningful and correspond to unanswerable questions rather than representing data quality issues.



### 1.6 Potential Ingestion Challenges
