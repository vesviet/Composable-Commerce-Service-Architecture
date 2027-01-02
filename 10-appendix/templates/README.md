# Documentation & Contract Templates

**Last Updated**: 2027-01-02  
**Owner**: Platform Team  
**Status**: Active

Canonical templates for documenting services, APIs, Dapr events, processes, and bug reports. Flattened from the legacy nested `templates/templates/` layout, with obsolete Kafka templates removed (platform messaging uses Dapr PubSub over Redis Streams).

## Available Templates

### API & Event Contracts
- [service-openapi-template.yaml](service-openapi-template.yaml) — OpenAPI 3.0 starter specification
- [api-change-template.md](api-change-template.md) — API change proposal & compatibility checklist
- [event-contract-template.md](event-contract-template.md) — Event contract specification (target 3-segment `<domain>.<entity>.<action>`)
- [event-schema-template.json](event-schema-template.json) — JSON Schema template for Dapr PubSub events
- [event-change-template.md](event-change-template.md) — Event schema evolution checklist
- [dapr-subscription-template.yaml](dapr-subscription-template.yaml) — Dapr PubSub subscription manifest

### Service & Operational Documentation
- [service-documentation-template.md](service-documentation-template.md) — Standard service doc outline
- [service-runbook-template.md](service-runbook-template.md) — SRE runbook template
- [process-template.md](process-template.md) — Operational workflow process template
- [bug-report-template.md](bug-report-template.md) — Structured bug report template
- [feature-branch-template.md](feature-branch-template.md) — Feature branch / PR guide
- [dev-workflow-guide.md](dev-workflow-guide.md) — Developer workflow reference
- [QUICK_REFERENCE.md](QUICK_REFERENCE.md) — Template usage cheat sheet
- [TEMPLATES_SUMMARY.md](TEMPLATES_SUMMARY.md) — Template inventory summary

### Service-Specific Starters
- [catalog-service-template.md](catalog-service-template.md) · [customer-service-template.md](customer-service-template.md) · [fulfillment-service-template.md](fulfillment-service-template.md) · [order-service-template.md](order-service-template.md) · [payment-service-template.md](payment-service-template.md) · [pricing-service-template.md](pricing-service-template.md) · [shipping-service-template.md](shipping-service-template.md) · [warehouse-service-template.md](warehouse-service-template.md)

## Related Canonical References
- [OpenAPI Specifications](../../04-apis/openapi/README.md)
- [Event Schemas](../../04-apis/event-schemas/README.md)
- [Architecture Decision Records](../../08-architecture-decisions/README.md)
- [SRE Runbooks](../../06-operations/runbooks/sre-runbooks/README.md)
- [SERVICE_INDEX.md](../../SERVICE_INDEX.md)
