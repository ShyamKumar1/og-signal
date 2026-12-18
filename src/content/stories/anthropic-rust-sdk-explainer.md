---
title: "How to install and use Anthropic's official Rust SDK in public beta"
dek: "The anthropic crate reached v0.2.0 on 16 December 2026 under Apache 2.0, but minor releases before 1.0 can still break code."
channel: "open-source"
research: false
publishedAt: "2026-12-18T06:00:00+05:30"
readingTime: 5
tags: ["anthropic", "rust", "sdk", "open-source"]
sources:
  - title: "GitHub - anthropics/anthropic-sdk-rust"
    url: "https://github.com/anthropics/anthropic-sdk-rust"
    publisher: "GitHub"
    published: "2026-12-16"
  - title: "Rust SDK — Claude API docs"
    url: "https://platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust"
    publisher: "Anthropic"
    published: "2026-12-16"
  - title: "anthropic — Rust crate"
    url: "https://crates.io/crates/anthropic"
    publisher: "crates.io"
    published: "2026-12-16"
  - title: "GitHub API — repository metadata for anthropics/anthropic-sdk-rust"
    url: "https://api.github.com/repos/anthropics/anthropic-sdk-rust"
    publisher: "GitHub"
    published: "2026-12-18"
  - title: "GitHub API — releases for anthropics/anthropic-sdk-rust"
    url: "https://api.github.com/repos/anthropics/anthropic-sdk-rust/releases"
    publisher: "GitHub"
    published: "2026-12-16"
timeline: []
claimsChecked: 0
lead: false
draft: false
---

## An official client for calling Claude from Rust

The Anthropic SDK for Rust is Anthropic's official client library for calling the Claude API from Rust applications. It was released in public beta, and the repository, github.com/anthropics/anthropic-sdk-rust, is public and maintained by Anthropic. The SDK is licensed under the Apache License 2.0.

A client library, or SDK, packages the HTTP calls, request types and error handling needed to talk to an API. Rust is a compiled programming language, and this crate, as Rust packages are called, is published on crates.io under the name anthropic.

## Why Anthropic wrote it

The repository has two tagged releases, v0.1.0, described as the first public beta release, and v0.2.0, both published on 16 December 2026. The README says that as of version 0.1.0 the anthropic crate is developed and maintained by Anthropic with a different API from 0.0.x.

Versions 0.0.9 and below were a community-built SDK by Abdelhamid Bakhta (@AbdelStark), who passed on the name. That community SDK is now archived, and the README says it can still be used with anthropic = "0.0.9". A GitHub API reading on 18 December 2026 shows the repository was created on 28 November 2026 and has 156 stars, 16 forks and 21 open issues.

## How the SDK works

The SDK sends requests to the Claude API and returns typed Rust structures for messages, errors and streaming events. It requires Rust 1.94.1 or later, a C compiler for the default TLS library, and a tokio runtime for the default HTTP client. TLS is the encryption layer used for HTTPS connections, and tokio is the asynchronous runtime the default HTTP client runs on.

Authentication can use an API key, Workload Identity Federation, or an ant CLI profile. The SDK also works with Amazon Bedrock, Claude Platform on AWS, Claude Models on Google Cloud, both Anthropic managed and Google managed, and Microsoft Foundry.

## How to install it

Install the crate from crates.io. The docs give the install commands as:

```bash
cargo add anthropic
cargo add tokio --features macros,rt-multi-thread
```

Cargo is Rust's package manager and build tool, so cargo add writes the dependency into your project. The README's requirements apply here: use Rust 1.94.1 or later and have a C compiler available. Optional Cargo features listed in the docs include admin, schemars, bedrock, aws, vertex, google-cloud, foundry, opentelemetry-0_33, test-util and native-tls. They are enabled with:

```bash
cargo add anthropic --features <feature>
```

The docs state that Rust 1.94.1 or later is required but give no instructions for installing a Rust toolchain. They also do not describe a first-run login or setup command.

## A first request

The getting-started example reads the API key from the ANTHROPIC_API_KEY environment variable through Client::from_env(). It builds MessageCreateParams::new(Model::ClaudeOpus5_5, [MessageParam::user("Hello, Claude")], 1024), calls client.messages().create(params).await? and prints message.text(). The docs example passes the model as the string "claude-opus-5-5" and comments the 1024 argument as max_tokens.

The documented pieces look like this:

```rust
use anthropic::{Client, types::messages::{MessageCreateParams, MessageParam, Model}};
#[tokio::main] async fn main()
Client::from_env()
MessageCreateParams::new(Model::ClaudeOpus5_5, [MessageParam::user("Hello, Claude")], 1024)
client.messages().create(params).await?
message.text()
```

To configure the client in code, the docs show ClientBuilder::from_env().api_key("my-anthropic-api-key").build()?. For Google Cloud's Vertex integration, the documented client uses vertex::ClientBuilder::from_env().region("global").project("my-project").build()?.

## Streaming, tools and other features

Streaming uses create_stream(params).accumulate().await?. The loop calls stream.try_next().await? and reads event.text_delta(), then stream.final_message().await? returns the finished message. The docs say the SDK returns an error if a response with a large max_tokens value is not streamed.

Tool use can derive serde::Deserialize and schemars::JsonSchema on a Rust struct, build a ToolInputSchema from the struct, loop while reply.stop_reason == Some(StopReason::ToolUse), and call parse_input::<GetWeather>() on each tool call. With the schemars feature, client.messages().parse::<Order>(params).await? returns a reply whose parsed_output is a typed Rust value. Serde is the Rust serialisation framework, and JsonSchema describes a type's JSON shape.

By default the SDK retries certain errors up to two times, three attempts in all: connection errors, timeouts, 408 Request Timeout, 409 Conflict, 429 Too Many Requests and 5xx server errors. It follows an x-should-retry header when present and waits as long as retry-after says, or uses a short exponential backoff. max_retries() changes or disables retries. The default request timeout is 10 minutes, and timeout() changes it for the client or one request.

List methods return one page at a time, and auto_pager() reads every item, fetching more pages as needed. A failed call returns CallError. CallError::Api can match ApiErrorKind::RateLimit, and CallError::Decode offers unvalidated::<Message>() to read a response field by field. Middleware runs code around each request; the docs show middleware::from_fn(|request, next| async move { let response = next.run(request).await?; Ok(response) }).

For forward compatibility, extra_field("new_parameter", true) sends a field the SDK has no type for, field("new_field") reads an unknown response field, and client.post("/v1/widgets").json_body(&body).await? calls an endpoint the SDK has no method for. The SDK sends the Claude API version 2026-10-21 with every request and follows SemVer as Cargo defines it.

## What changes for a Rust team

The SDK moves Claude API calls into typed Rust code maintained by Anthropic, with retries, streaming, pagination, tool schemas and escape hatches for fields and endpoints the SDK does not yet type. Teams already on Rust can keep authentication, error matching and retry policy in the same crate rather than wrapping HTTP calls themselves.

The README is clear that the SDK is pre-release public beta software and that minor releases before version 1.0 can include breaking changes requiring code updates. The v0.2.0 release notes list breaking changes, including removing deprecated fields from beta telemetry destinations and removing deprecated beta header values.

## Where it stops helping

The release is still a public beta, not version 1.0, and the README warns about breaking changes in minor releases. The docs do not explain how to install a Rust toolchain or describe a first-run login command, so setup beyond installing the crate is left to the reader. The SDK also follows a versioned API, sending Claude API version 2026-10-21 with every request.

Full documentation is at platform.claude.com/docs/en/cli-sdks-libraries/sdks/rust and the API reference is at docs.rs/anthropic. The next release to watch is whichever minor version brings the crate closer to 1.0, given the README's warning that minor releases before then can include breaking changes.
