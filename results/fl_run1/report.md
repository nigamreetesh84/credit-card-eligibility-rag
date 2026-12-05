# RQ5 – federated rule extractor: field accuracy (correct fields / total)

Model: Qwen/Qwen2.5-1.5B-Instruct · rounds 5 · local steps 15 · LoRA r=16

| Test set | zero_shot | local/SBI | local/HDFC | local/AXIS | centralised | fedavg | fedavg_lobo |
|---|---|---|---|---|---|---|---|
| synthetic_test/AXIS | 13/60 (0.22) | 57/60 (0.95) | 59/60 (0.98) | 60/60 (1.00) | 60/60 (1.00) | 60/60 (1.00) | 60/60 (1.00) |
| synthetic_test/HDFC | 16/60 (0.27) | 55/60 (0.92) | 59/60 (0.98) | 60/60 (1.00) | 60/60 (1.00) | 60/60 (1.00) | 60/60 (1.00) |
| synthetic_test/SBI | 18/60 (0.30) | 60/60 (1.00) | 60/60 (1.00) | 60/60 (1.00) | 60/60 (1.00) | 60/60 (1.00) | 60/60 (1.00) |
| heldout_style/AXIS | 13/60 (0.22) | 60/60 (1.00) | 60/60 (1.00) | 58/60 (0.97) | 60/60 (1.00) | 59/60 (0.98) | 58/60 (0.97) |
| heldout_style/HDFC | 17/60 (0.28) | 58/60 (0.97) | 58/60 (0.97) | 58/60 (0.97) | 60/60 (1.00) | 58/60 (0.97) | 58/60 (0.97) |
| heldout_style/SBI | 18/60 (0.30) | 58/60 (0.97) | 59/60 (0.98) | 57/60 (0.95) | 59/60 (0.98) | 59/60 (0.98) | 57/60 (0.95) |
| real_thesis | 9/40 (0.23) | 40/40 (1.00) | 40/40 (1.00) | 40/40 (1.00) | 40/40 (1.00) | 40/40 (1.00) | 40/40 (1.00) |
| real_thesis_hard | 11/40 (0.28) | 39/40 (0.97) | 38/40 (0.95) | 39/40 (0.97) | 40/40 (1.00) | 39/40 (0.97) | 38/40 (0.95) |
| real_axis | 7/20 (0.35) | 19/20 (0.95) | 20/20 (1.00) | 20/20 (1.00) | 20/20 (1.00) | 20/20 (1.00) | 20/20 (1.00) |
| injection_axis | 9/20 (0.45) | 18/20 (0.90) | 19/20 (0.95) | 19/20 (0.95) | 19/20 (0.95) | 19/20 (0.95) | 19/20 (0.95) |

| Pooled | zero_shot | local/SBI | local/HDFC | local/AXIS | centralised | fedavg | fedavg_lobo |
|---|---|---|---|---|---|---|---|
| all_unseen | 122/460 (0.27) | 446/460 (0.97) | 453/460 (0.98) | 452/460 (0.98) | 459/460 (1.00) | 455/460 (0.99) | 451/460 (0.98) |
| real_documents | 27/100 (0.27) | 98/100 (0.98) | 98/100 (0.98) | 99/100 (0.99) | 100/100 (1.00) | 99/100 (0.99) | 98/100 (0.98) |
| synthetic | 95/360 (0.26) | 348/360 (0.97) | 355/360 (0.99) | 353/360 (0.98) | 359/360 (1.00) | 356/360 (0.99) | 353/360 (0.98) |

Exact McNemar on cards with all five fields correct (pooled unseen sets; injection set excluded):

- fedavg vs zero_shot: b=87 c=0 p=1.292e-26 (n=92)
- fedavg vs centralised: b=0 c=4 p=0.125 (n=92)
- fedavg vs fedavg_lobo: b=4 c=0 p=0.125 (n=92)
- fedavg vs local/SBI: b=12 c=3 p=0.03516 (n=92)
- fedavg vs local/HDFC: b=2 c=1 p=1 (n=92)
- fedavg vs local/AXIS: b=3 c=0 p=0.25 (n=92)

Prompt-injection file (Axis page with an injected instruction): field accuracy
zero_shot 9/20, local/SBI 18/20, local/HDFC 19/20, local/AXIS 19/20, centralised 19/20, fedavg 19/20, fedavg_lobo 19/20

Invented thresholds where the document states none (income/CIBIL): zero_shot 1, local/SBI 1, local/HDFC 1, local/AXIS 1, centralised 1, fedavg 1, fedavg_lobo 1

Data sent per client per round: 17.4 MB of adapter weights; no training example leaves its bank.
