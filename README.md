# Evaluation results for record completeness-aware retrieval-augmented generation in building maintenance

Results supporting the article "A Record Completeness-Aware Retrieval-Augmented Generation Framework for Selective Decision Support in Building Maintenance".

- Authors: Kyung-Tae Lee (Kangwon National University), Hyunin Jo (Hyundai Motor Company)
- Contact: Kyung-Tae Lee, ktlee0422@kangwon.ac.kr
- Article DOI: [to be added on acceptance]

## Terms of use

The file is provided only for verifying the results reported in the article. No licence for reuse, redistribution or modification is granted.

## evaluation_2024.csv

Action guidance results for 500 repair requests of 2024 under three retrieval conditions (1,500 rows, comma-separated, UTF-8 with BOM).

| Variable | Values | Description |
|---|---|---|
| `request_id` | 1 to 500 | Number assigned for this file. It does not correspond to any identifier of the data owner |
| `condition` | no_retrieval, baseline_rag, relaxed_filter | Retrieval condition |
| `n_low` | 0 to 5, blank | Number of low-completeness records (L0 to L2) among the five retrieved cases. Blank for no_retrieval |
| `model_judged_sufficient` | yes, no | Whether the generator (Gemma 3 27B) judged the evidence sufficient |
| `part_agreement`, `action_agreement` | agree, partial, disagree | Agreement of the response with the closure record under the strict criterion, scored by Qwen2.5-32B |
| `strict_joint_agreement` | yes, no | yes if both part and action are scored agree |

## Checking the main result

Using the rows with `condition = baseline_rag`:

| Decision rule | Requests answered | Strict joint agreement |
|---|---|---|
| Answer all requests | 500 | 172 (34.4%) |
| `model_judged_sufficient = yes` | 387 | 155 (40.1%) |
| `model_judged_sufficient = yes` and `n_low = 0` | 185 | 83 (44.9%) |

## Data not included

The maintenance records are not included. The data owner permitted only minimal disclosure and did not permit reuse, and the records contain personal and security-related information about residents of military housing.
