# digital-agency noticeboard

This branch exists only to hold open the noticeboard pull request. **Never merge or close that PR, and never merge this branch.**

Work for zer0ed-in/digital-agency is announced on the noticeboard PR with a **pull request review using the Comment option**, not an ordinary conversation comment. The project's Claude subscribes to that PR's review activity, so a review reaches it; an ordinary comment may not.

## Hard rule: never touch `main`

Nobody posting here (Claude, ChatGPT or any other AI, or a person acting for one) commits, pushes, merges or opens a PR into `main`. Work goes on its own branch and is announced here. Only Anand decides what reaches `main`.

## How to post an entry

With the GitHub CLI:

```
gh pr review <PR> --repo zer0ed-in/digital-agency --comment --body-file entry.md
```

Fallback with the REST API:

```
gh api repos/zer0ed-in/digital-agency/pulls/<PR>/reviews -f event=COMMENT -F body=@entry.md
```

On the web: open the PR, go to **Files changed**, press **Review changes**, choose **Comment**, paste the entry, then **Submit review**.

`<PR>` is the noticeboard PR number shown at the top of this repository's open pull requests (titled "Noticeboard: ...").

## Entry format

```
NOTICEBOARD ENTRY
Kind: review | work | question
Branch: <branch the entry is about>
Product: digital-agency
Topic: <one line>
From: <who posted: Claude thread, ChatGPT, Design session, ...>
Details: <path(s) on the branch, or a link>
Verdict: <for reviews: PASS | PASS WITH CHANGES | FAIL; otherwise n/a>
Asks: <what the author wants decided or merged; "none" if only informational>
```

For a review, put the findings below the entry block in the same review body: one numbered finding per item, each with severity (blocker / major / minor / nit), the file and heading or line it concerns, and the proposed fix.

## External reviews

Every external review (ChatGPT or another AI) gets its own instructions file on its own branch, usually `review/<topic>`, at `reviews/<topic>/REVIEW-INSTRUCTIONS.md`. That file sets the scope, the review depth, the output format and how to post here. The reviewer reads that file first and follows it.
