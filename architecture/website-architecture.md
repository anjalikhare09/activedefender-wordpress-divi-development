# Website architecture

The following is a conceptual overview based on the confirmed development scope and detected website technologies, not an audited production infrastructure diagram.

```mermaid
flowchart TD
    A[Website visitors] --> B[WordPress website]
    B --> C[Divi theme and layouts]
    B --> D[Website plugins and integrations]
    B --> E[PHP and MySQL]
    D --> F[Forms and analytics services]
```

## Presentation layer
Divi provides the theme and page-building foundation for corporate content and responsive layouts.

## Content and application layer
WordPress manages website pages and content. PHP and MySQL are the detected application and database technologies.

## Integration layer
The confirmed scope includes plugins, forms and third-party APIs. Specific endpoints, authentication methods and data flows are not disclosed.

Nginx was detected by Wappalyzer; its exact deployment topology is not verified.
