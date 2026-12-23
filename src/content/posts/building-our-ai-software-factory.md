---
title: "What we learned building our AI Software Factory"
description: "We used to paste test errors into coding agents. See which failures our AI Software Factory sends back for a retry and what we still check by hand."
pubDatetime: 2026-12-22T09:00:00Z
tags: ["AI/ML", "Developer tools"]
canonicalURL: "https://speedscale.com/blog/building-our-ai-software-factory/"
ogImage: "https://kahrens.com/post-images/building-our-ai-software-factory/factory-stages.webp"
---

> Originally published on [speedscale.com](https://speedscale.com/blog/building-our-ai-software-factory/).

One of the jobs we created for developers in our first AI Software Factory was copying and pasting error messages.

When a test failed, the factory sent us a Slack message saying “Stopped in the verify step.” We had to find the error in the log and paste it back into the agent that wrote the patch.

![The proxymock report shows GET /api/transactions returning 200 instead of 429, with a button to copy a prompt for the agent.](/post-images/building-our-ai-software-factory/gateway-regression.png)

We wanted the factory to send the error back to the agent and run the tests again. Then we had to decide which failures the agent could actually fix.

## How we automated the retry

We tried a stop hook in Kiro. When Kiro finished editing, the hook ran the tests. If they failed, Kiro got the error and one more turn. The hook didn't run again after that turn, so we still had to check the second attempt ourselves.

In a separate test we asked Kiro to change an error message. The edit failed and the tests passed on the original code. Kiro noticed, redid the edit and ran the tests again.

We moved the retry into the factory so we could check every patch independently. In the [validation stage](https://speedscale.com/ai-software-factory/), we apply the patch to a clean checkout of the original commit and run the project's tests. Each retry starts from that same commit.

![The factory validates each patch before review. A failed check sends the patch back to the coding agent for another attempt.](/post-images/building-our-ai-software-factory/factory-stages.webp)

On our Spring Boot project, Speedscale checks whether the patch changes how the app responds to requests we've already recorded. We run [`proxymock`](https://speedscale.com/proxymock/) against the original code and the patch with the same requests. We recorded Amazon Bedrock's replies so both versions get the same answers. Kiro can add tests. The factory rejects a patch that changes the recording or the [replay settings](https://github.com/speedscale/spring-bedrock-demo/blob/ecb72c7fadd049f1a0ff662fa131dca1423575d6/.proxymock/ci.yaml).

To test the retry, we supplied the first patch ourselves. We deliberately turned on extra detail in the app's health check response. Six of the ten recorded requests hit that endpoint. All six responses changed.

The factory sent Kiro a report with the first failed request and the difference in the response. Kiro found the setting and put it back. On the second attempt all ten responses matched and all 30 tests passed. We disabled publishing for that experiment.

Our default is two retries. If the last patch still fails validation, the factory stops without opening a pull request.

## Why 15 runs failed in our first Kiro evaluation

We gave Kiro 15 failing grades on one repo before we figured out the bug was in our own script.

We built our own evaluation suite to compare coding agents on tickets we'd already worked on. We ran 12 tickets three times each with Kiro. Five tickets were in our main repo. We graded all 15 of those runs as “wrong.”

All 15 run records said “the agent step failed.” By the time we checked, the Kubernetes pods and their logs were gone.

We reproduced the failure locally. After Kiro finished editing, our script ran `git add` with an instruction to exclude a directory the repo already listed in `.gitignore`. Git exited with an error before we could build a patch.

We took the exclusion out of `git add`. The `git diff` command that built the patch already excluded that directory. We also started saving the failed command and line number in the run record.

We had to fix the factory before we could grade any of those patches.

![A response change goes back to the agent. A failed factory script needs an operator. The service owner decides whether to change an expected result.](/post-images/building-our-ai-software-factory/who-fixes-it.webp)

## Enforcing replay results in CI

In our [gateway upgrade test](https://speedscale.com/blog/ai-agent-spring-boot-rate-limit/), we used up one test user's rate limit on the Accounts API and switched to Transactions. The original gateway blocked that request with a 429. The upgrade let it through with a 200.

The report has a “Copy prompt for your agent” button. The service owner still has to decide whether the user should get a fresh limit when they switch APIs.

Our upgrade was supposed to preserve the shared limit. We ran a separate 23-request replay outside the factory with a local Redis server. On the upgraded gateway, `proxymock replay` flagged request 22 and returned exit code 0. We hadn't set a rule to fail the job on a status change.

For that recording we wanted every HTTP status to match. We added `--fail-if 'requests.result-match-pct<100'` and ran it again. The same request failed and the command returned exit code 1. The original gateway matched all 23 requests both times.

## What we still check in a pull request

We asked Kiro to fix two error messages on our chat API. If you used GET, we wanted the API to tell you to use POST. If you posted plain text, we wanted it to tell you to send JSON.

Here's what the factory put in [pull request 14](https://github.com/speedscale/spring-bedrock-demo/pull/14).

![The GitHub report shows ten matching responses, two outbound calls answered by mocks and a passing Maven build.](/post-images/building-our-ai-software-factory/readiness.png)

All ten responses matched. Six of [the recorded requests](https://github.com/speedscale/spring-bedrock-demo/tree/ecb72c7fadd049f1a0ff662fa131dca1423575d6/proxymock/recordings/support-chat) were health checks. All four calls to the chat API used POST and sent JSON. Two sent empty prompts and got a 400. None of the ten requests exercised either error the ticket asked us to fix.

Kiro added [two tests](https://github.com/speedscale/spring-bedrock-demo/blob/ecb72c7fadd049f1a0ff662fa131dca1423575d6/src/test/java/org/aws/springaiamazonbedrock/ChatApiTest.java#L187-L208). We copied the test file back to the previous commit and ran just those two tests. Both got the right HTTP status. Both failed on the error message.

| Status | Original message | Message after the fix |
| --- | --- | --- |
| 405 | Method Not Allowed | Use POST for this endpoint. |
| 415 | Unsupported Media Type | Content-Type must be application/<wbr>json. |

Both tests passed on the patch. They also checked that the app never called Amazon Bedrock for either request.

Kiro told us both tests failed before the fix. Our factory had only verified that they passed afterward. We still had to check the first half ourselves.
