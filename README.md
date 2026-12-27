# PLE agent

An entry in progress for the Physical-Engineering's Last Exam agent harness competition. It is based on Google's [submission template](https://github.com/physical-engineerings-last-exam/submission-template) (Apache-2.0), which runs the Pi coding agent.

Status: test runs only. There is no `artifacts/` folder yet, because this harness has not completed the dev set.

## Differences from the template

- `submission.yaml` targets `google-cloud/glm-5.2`.
- `harness.py` works on one task for at most 3.5 hours (`TIME_CAP_SEC`), so a task fits in a 6-hour CI job.
- `.github/workflows/dev-task.yml` runs chosen dev tasks on a GitHub-hosted runner.

## Dev runs

The workflow replaces `model_api` on the runner only, so dev runs use an NVIDIA-hosted model (by default `nvidia/nemotron-3.5-super-vl-120b-a12b`) through its OpenAI-compatible API. Scores from it are not scores of the `google-cloud` model.

It needs two repository secrets: `NVIDIA_API_KEY`, and `HF_TOKEN` with access to the dev-set dataset.

`dev-set.yml` runs all 29 dev tasks, six at a time. Results are uploaded encrypted, because the dev-set terms do not allow reposting the tasks.
