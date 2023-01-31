# Technologies used
* Logback
* [Micrometer tracing](https://micrometer.io/docs/tracing)

# Logging configuration files
* [Backend](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/backend/src/main/resources/logback-spring.xml)
* [Spring Boot Admin](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/monitoring/src/main/resources/logback-spring.xml)
* [Eureka Server](https://github.com/Shaderock/business-lunch-provider/blob/master/backend-apps/discovery/src/main/resources/logback-spring.xml)

There are 2 spring profiles configured for all modules: prod and dev.
* prod profile logs only to D:/business-lunch-provider/backend/{yyyy-MM-dd}/_module_name_.log. There is history and max size cap configured.
* dev profile logs as prod, yet duplicates logs into console.

For backend [Micrometer tracing](https://micrometer.io/docs/tracing) library is being used which sets _traceId_ and _spanId_ for each request.
* **TraceId** – This is an id that is assigned to a single request, job, or action. Something like each unique user initiated web request will have its own traceId.
* **SpanId** – Tracks a unit of work. Think of a request that consists of multiple steps. Each step could have its own spanId and be tracked individually. By default, any application flow will start with same TraceId and SpanId.