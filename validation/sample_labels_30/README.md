# Label sheets for a 30-trajectory sample

Two label sheets for the same 30 failed trajectories (10 per scaffold, 1,126 steps).

| File | Content |
|---|---|
| `label_sheet_original.csv` | The final labels of the 30 trajectories, extracted from `data/traj_data_v2_all89tasks.json`. |
| `label_sheet_Sean.csv` | Labels for the same 30 trajectories by one author. |

Both sheets have the same columns. In `label_sheet_original.csv`, `t_lock` is the field
`t_commit` of the data file, the two quote columns are `t_err_evidence` and
`t_commit_evidence`, `notes` is `trigger_explanation`, and the confidence column is empty.
