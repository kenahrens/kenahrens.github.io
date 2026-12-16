---
title: "Our AI agent’s Spring Boot upgrade split one rate limit in two"
description: "All seven tests passed and 1,452 HTTP statuses matched. Comparing the Redis calls showed what an AI agent changed during a Spring Boot upgrade."
pubDatetime: 2026-12-14T09:00:00Z
tags: ["AI/ML", "API Testing", "Microservices"]
canonicalURL: "https://speedscale.com/blog/ai-agent-spring-boot-rate-limit/"
ogImage: "https://kahrens.com/post-images/ai-agent-spring-boot-rate-limit/featured-image.webp"
---

> Originally published on [speedscale.com](https://speedscale.com/blog/ai-agent-spring-boot-rate-limit/).

When Anthropic [moved its Messages API from Python to Rust](https://www.anthropic.com/research/migrating-api-to-rust), it had two ways to measure progress. In April, the Rust version passed about 98% of its tests. On production traffic, the two versions agreed on how to handle about 24% of the inputs.

How do you get both numbers at the same time?

Anthropic had about 700 integration tests. A test for a common request counts once in that suite. In production, the same request might come in a million times. One failing test can account for a lot of unhappy customers.

Some inputs never made it into a test. Python escaped an emoji inside a JSON tool call. Rust left it alone. That changed the bytes in the prompt the model received. The model could still give you a perfectly reasonable answer.

Then there were the tests themselves. The Python tests mocked services like billing and rate limiting in memory. Claude helped port both the code and the tests. When Anthropic audited the ported tests, it found more than 100 weakened assertions.

## How do you run a request twice and bill for it once?

Anthropic ran real requests through both versions of the API. It called the model once and replayed the output to Rust. That kept the second run from counting against the customer's bill or usage limits. It also took the variation between two model answers out of the comparison.

The team compared the results at each step, right down to individual pieces of the prompt. The input match rate fell to 6.5% in early May and reached 99.6% in August as the team fixed differences and expanded the traffic sample.

We build mocks from recorded traffic at Speedscale, so we're biased. On our own demo app, we found a much smaller change by looking at what one service sent to another.

## Seven passing tests and a different rate limit

We gave a coding agent the gateway in our demo banking app. The job was to upgrade Spring Boot from 3.2 to 3.4 and Spring Cloud from 2023 to 2024, keep the behavior the same and stop when the unit tests passed.

The agent did a good job. It ran its own before-and-after check and caught a change in the headers the gateway sent downstream. The new version had stopped sending `Forwarded` and `X-Forwarded-*` headers. The agent fixed that. All seven unit tests passed.

Separately, we replayed **1,452 requests** from our development environment against both builds. We used the same mocks for the downstream services and Redis. We filled gaps in the recording with 160 transaction replies derived from the gateway's responses and added a synthetic Redis connection handshake.

Every HTTP status matched between builds. Four requests differed from the original recording in the same way on both builds.

Then we looked at the calls to Redis.

The gateway keeps track of how many requests a user has left. Before the upgrade, looking up an account balance and listing transactions used the same allowance. After the upgrade, the gateway included the route in the Redis key. The same user now had two buckets.

| Redis key used for the limit | Before | After |
| --- | ---: | ---: |
| User alone | 1,075 | 0 |
| User and accounts route | 0 | 652 |
| User and transactions route | 0 | 423 |

Both builds made 1,075 rate limiter calls. Every one of them changed keys.

If a user has already hit the limit looking up account balances, should they still be able to list transactions? Maybe. That's a product decision. Nobody asked for it in a framework upgrade.

## Why the status codes stayed the same

The new keys missed the recorded Redis replies. When the lookup failed, the gateway let the request through. On those 1,075 responses, the `X-RateLimit-Remaining` header changed to `-1`.

That explains our replay. A live Redis server could answer the new keys. We'd need a separate test to measure how many requests a user could make across both routes. What we could show the reviewer was exactly where the gateway started keeping two counts.

The agent's own check never exercised Redis. And if we'd stopped at the mock misses and refreshed the recording, we'd have taught the test to accept the new keys without asking whether we wanted them. When we [investigate a failed replay for a team](https://speedscale.com/blog/managed-validation-ai-software-factory/), we look at what the service asked for before changing a mock.

## Who gets to change the expected answer?

Google's [study of agent-generated bug fixes](https://arxiv.org/abs/2501.07531) makes a useful distinction. For 100 machine-reported bugs, the researchers gave the agent 20 attempts per bug. For 73 bugs, at least one patch passed the tests. For 43 bugs, at least one patch was equivalent to the fix the engineers had made.

One way to keep a check independent is to put its rules outside the proposed change. Anthropic's [Code Review](https://code.claude.com/docs/en/code-review) reads `REVIEW.md` from the base or default branch. A pull request can't rewrite the rules for its own review.

That's how we think about the [validation stage of an AI Software Factory](https://speedscale.com/ai-software-factory/#validation). The agent can propose a change to the code and to the tests. The team still gets to see how the new build behaves against the requests and expectations it approved before the agent started. Here's [how that comparison fits into a pull request](https://speedscale.com/blog/ai-software-factory-validation/).

There's a limit to what replay can tell you. On the same gateway, another agent replaced a hand-written authentication filter with Spring Security. It called out two cases where it meant to change behavior. Neither case appeared in our recording. We needed separate tests for both.

## Try it on one service

Try [proxymock](https://speedscale.com/proxymock/) on one service the next time the upgrade ticket says “keep the behavior the same.” The [Spring Boot guide](https://speedscale.com/blog/spring-boot-migration-traffic-replay-validation/#using-proxymock-for-local-validation) covers local replay of inbound requests. For a check like ours, the recording also needs to include the calls the service makes to Redis.

Before you approve the change, ask what the service sent downstream. In our case, the most useful thing on the screen was the name of a Redis key.
