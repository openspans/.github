<p align="center">
  <a href="https://openspans.com">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/openspans/openspans/main/docs/brand/openspans-lockup.svg">
      <img src="https://raw.githubusercontent.com/openspans/openspans/main/docs/brand/openspans-lockup-light.svg" alt="OpenSpans" width="260">
    </picture>
  </a>
</p>

<h3 align="center">The open-source router for AI agent traces</h3>

<p align="center">
  Instrument your agents once with OpenTelemetry.<br>
  OpenSpans sends each span to every tool that should see it, in the form that tool reads.
</p>

<p align="center">
  <a href="https://openspans.com"><b>Website</b></a> ·
  <a href="https://openspans.github.io/openspans/docs/"><b>Docs</b></a> ·
  <a href="https://github.com/openspans/openspans#quick-start"><b>Quick start</b></a> ·
  <a href="https://github.com/openspans/openspans/releases"><b>Releases</b></a> ·
  <a href="https://x.com/openspans"><b>X</b></a>
</p>

<br>

<p align="center">
  <picture>
    <source media="(prefers-color-scheme: dark)" srcset="https://raw.githubusercontent.com/openspans/openspans/main/docs/brand/routing.svg">
    <img src="https://raw.githubusercontent.com/openspans/openspans/main/docs/brand/routing-light.svg" alt="Agents, SDKs and gateways send traces to OpenSpans, which routes all spans to Langfuse, production spans with PII hashed to Datadog, a 10% sample to Braintrust, errors to Slack, and prompt-free copies to S3 or Kafka" width="820">
  </picture>
</p>

## Why it exists

Several teams want the same agent traces. Engineering reads them in its APM. The ML team scores
them in an eval tool. Security keeps an archive without the prompts, and on-call wants the errors
in Slack. Wiring a separate exporter for each tool means changing agent code every time one
comes or goes.

OpenSpans sits between your agents and those tools. You point one OTLP exporter at it. Each
destination then gets its own copy of the spans its routes select, with PII hashed or prompts
dropped where you say, mapped to the convention that tool reads. Trying a new tool, or leaving
one, is an edit to a YAML file.

## Projects

**[openspans/openspans](https://github.com/openspans/openspans)**: the router. A single Rust binary
with no database and nothing written to disk. It takes OTLP over HTTP and gRPC, and sends to 40+
destinations: Langfuse, Braintrust, LangSmith, Datadog, Honeycomb, Grafana, S3, Kafka, ClickHouse,
Slack and any OTLP endpoint. Apache-2.0.

## Try it

```bash
git clone https://github.com/openspans/openspans && cd openspans/deploy/compose/demo
docker compose up --build
```

That starts the router with Jaeger, Arize Phoenix and an OpenTelemetry Collector as destinations,
and a load generator sending it traces. To put it in front of your own backend, follow the
[quick start](https://github.com/openspans/openspans#quick-start). It ships as a container image
(`ghcr.io/openspans/openspans`), a Helm chart and static Linux binaries.

## What the router promises

Each of these has an acceptance test that starts the real binary and fails if the promise breaks.

- **Nothing touches disk.** No span, header or secret is written anywhere. The one exception is
  the `file` destination, which writes where you tell it to.
- **One slow destination cannot stall the rest.** Each destination has its own bounded queue.
  Ingest and the other destinations carry on.
- **Every drop is counted.** A span that does not reach a destination its routes name lands in
  exactly one Prometheus outcome.
- **Redaction is total.** A redacted value appears in no field the destination receives.
- **Memory is bounded.** Past its caps the router answers 429 instead of growing.

## Contributing

Issues and pull requests are welcome. Good places to start:

- **Add a destination.** Most are a preset of a few lines.
  [Open an issue](https://github.com/openspans/openspans/issues/new) naming the tool, or send the
  preset with its tests.
- **Document a source.** If your framework, gateway or coding agent exports OTLP and is missing
  from [the source guides](https://github.com/openspans/openspans/blob/main/docs/sources.md),
  write up how you wired it.
- **Report a bug.** A config and a span that reproduce it get it fixed fastest.

Changes are test first: write the test, watch it fail, then change the code.
[CONTRIBUTING.md](https://github.com/openspans/openspans/blob/main/CONTRIBUTING.md) lists the
commands CI runs, and [AGENTS.md](https://github.com/openspans/openspans/blob/main/AGENTS.md) has
the full rules, for people and coding agents alike.

Found a vulnerability? Report it privately through
[GitHub's advisory form](https://github.com/openspans/openspans/security/advisories/new), not in
a public issue ([SECURITY.md](https://github.com/openspans/openspans/blob/main/SECURITY.md)).

## Managed OpenSpans

If you would rather not run the router yourself, [OpenSpans Cloud](https://openspans.com/cloud)
runs it for you, in the EU or in your own cloud account, and adds a durable trace archive you
can replay into a new tool. It is in early access.

<br>

<p align="center">
  <sub>OpenSpans is built and maintained by <a href="https://aperiodic.io">Aperiodic</a> and licensed under Apache-2.0.</sub>
</p>
