# Meeting 1 · Continuous integration with Python

The [greeting module](app/greet.py) has three [pytest cases](tests/test_greet.py) covering the default greeting, a custom name and the uppercase version. The [CI workflow](.github/workflows/ci.yml) runs on pull requests and pushes to `main` using Python 3.12.

## Verification

| Exercise | Result |
| --- | --- |
| Dependency failure | Adding an unavailable package stopped [installation](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/actions/runs/49899565540) before pytest ran. All three tests passed after [restoring the requirements](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/actions/runs/49899727810). |
| pip cache | The first [test job](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/actions/runs/49899443951/job/153781960064) saved the cache in a 7-second run. The [second successful job](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/actions/runs/49899727810/job/153783006388) reported a cache hit and took 8 seconds. These timings show no measurable speedup. |
| Timeout | A five-minute job limit bounds a stalled installation or test. |
| Merge rule | The [default branch rule](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/rules/29735705) requires the `test` check. |
| Code review | The [inline comment](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/pull/1#discussion_r4952885861) explains why a warm pip cache still requires installation. |

[Original pull request](https://github.com/dansak19/devops-lesson-1-Danlyo-Sakovskyi/pull/1) · [Exit ticket](NOTES.md) · [Workshop results](https://github.com/dansak19/task-app-Danylo-Sakovskyi/blob/main/DEMO.md)

## Local verification

Run the following commands in a Python virtual environment from the repository root.

```bash
python3 -m pip install -r requirements.txt
bash scripts/check-env.sh
```
