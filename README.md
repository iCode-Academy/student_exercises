# student_exercises
Public course pilot. Fork once and submit one pull request per exercise. Never include private information or grades.

![From Buzz to a protected GitHub merge, including the revision loop](COURSE_FLOW.png)

## First submission

This repository is public. Your profile, commit metadata, code and review
comments can be read by anyone. Check your Git email privacy settings.
Ask your teacher privately for an alternative if you cannot publish.

1. Open the exercise in Buzz and read the linked LMS lesson.
2. [Fork this repository](https://github.com/iCode-Academy/student_exercises/fork)
   once. In Terminal or Git Bash, replace YOUR_LOGIN with your GitHub username.
   If you already cloned your fork, skip this block.

```bash
git clone https://github.com/YOUR_LOGIN/student_exercises.git ~/Desktop/student_exercises
cd ~/Desktop/student_exercises
git remote add upstream https://github.com/iCode-Academy/student_exercises.git
```

3. Start each exercise from the latest course main. Replace s042 with your
   assigned public alias and use a new exercise number each time.

```bash
cd ~/Desktop/student_exercises
git fetch upstream
git switch --no-track -c exercise_01 upstream/main
mkdir -p students/s042/exercise_01
```

4. Practice with fictional data. Create `answer.md` inside that folder.
   How many scores in [59, 60, 61] are at least 60? Explain why and
   test [60] alone. Include the expected and actual results.

```bash
git add students/s042/exercise_01/answer.md
git diff --cached
git commit -m "Explain the passing score boundary"
git push -u origin exercise_01
```

5. On GitHub choose **Compare & pull request**. Check that the base is
   **iCode-Academy/student_exercises → main** and the head is your fork’s
   **exercise_01**. Check that only your file changed. Open the PR and
   share its URL with your teacher in Buzz.
6. For corrections, edit the same file, stage and commit the fix, then
   run `git push` on the same branch. Reply on the original PR.

## Teacher review

Open the PR in Buzz and check the changed files and test evidence.
On GitHub use **Files changed → Review changes** to request changes
or approve. New code dismisses stale approvals. One eligible reviewer
other than the author must approve before a maintainer merges. This
applies to admins too. Record grades privately in the LMS.

For the first live trial, verify that the learner cannot merge, request
one revision, confirm the PR updates, then review the latest commit.
Never run learner submissions with staff credentials.
