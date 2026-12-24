- tollbooth-dpyc 0.140.0 → 0.141.0, with the `telemetry` extra enabled.
  `service_status` publishes `telemetry_version` 1 and a compact OpenTelemetry
  snapshot: paid-tool calls, duration, sats debited and debit denials; demand;
  upstream HTTP duration by host; Neon query duration; and process CPU, RSS,
  and start time. Hooks no-op when the extra is absent. An OTLP push runs only
  when `OTEL_EXPORTER_OTLP_ENDPOINT` is set, and only on that same
  request-driven collect.
