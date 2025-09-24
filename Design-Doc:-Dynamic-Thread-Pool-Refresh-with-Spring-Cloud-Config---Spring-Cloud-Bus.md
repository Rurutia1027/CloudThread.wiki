# Design Doc: Dynamic Thread Pool Refresh with Spring Cloud Config & Spring Cloud Bus
## Overview 
In a microservice environment, keeping thread pool parameters dynamically configurable is crucial.
We provide two integration approaches 
- Spring Cloud Config (standalone)
- Spring Cloud Config + Spring Cloud Bus (distributed cluster)


Both approaches rely on **EnvironmentChangeEvent** as the entrypoint for refreshing configuration, but the event propagation mechanism differs. 

## Spring Cloud Config (Standalone)
**Trigger**
Manual refresh via `/actuator/refresh` endpoint, or Spring Cloud Config detects new config. 

**Event Flow**
```
/actuator/refresh -> EnvironmentChangeEvent published locally only on the trigger request spring app instance
```

**Listener**
Business code listens for `EnvironmentChangeEvent` and applies new thread pool settings. 

**Core Code**
```java
@Slf4j
public class SpringCloudConfigRefresherHandler
        extends AbstractCloudThreadPoolRefresher
        implements ApplicationListener<EnvironmentChangeEvent> {

    private final Environment environment;

    public SpringCloudConfigRefresherHandler(BootstrapConfigProperties props, Environment env) {
        super(props);
        this.environment = env;
    }

    @Override
    public void onApplicationEvent(EnvironmentChangeEvent event) {
        if (event.getKeys().stream().anyMatch(k -> k.startsWith(BootstrapConfigProperties.PREFIX))) {
            String configInfo = environment.getProperty(BootstrapConfigProperties.PREFIX);
            refreshThreadPoolProperties(configInfo);
            log.info("Thread pool refreshed via Spring Cloud Config.");
        }
    }
}
```

## Spring Cloud Config + Spring Cloud Bus 
**Trigger**:
- One instance calls `/actuator/busrefresh`

**Event Flow**

```
/actuator/busrefresh
-> RefreshremoteApplicationEvent (origin instance that the instance of spring app sends /actuator/busrefresh)
-> Propagated via Bus (Kafka/RabbitMQ)
-> Other instances receive the event 
-> Converted to EnvironmentChangeEvent locally 
```

**Listener**
Business code still listens to `EnvironmentChangeEvent`, not `RefresheRemoteApplicationEvent`

**CoreCode**
```java
@Slf4j
@Component
public class SpringCloudBusRefresherHandler
        extends AbstractCloudThreadPoolRefresher
        implements ApplicationListener<EnvironmentChangeEvent> {

    private final Environment environment;

    public SpringCloudBusRefresherHandler(BootstrapConfigProperties props, Environment env) {
        super(props);
        this.environment = env;
    }

    @Override
    public void onApplicationEvent(EnvironmentChangeEvent event) {
        log.info("⚡ Received EnvironmentChangeEvent via Spring Cloud Bus: {}", event.getKeys());
        String configInfo = environment.getProperty(BootstrapConfigProperties.PREFIX);
        refreshThreadPoolProperties(configInfo);
    }
}
```

## Design Details 
**Core Entrypoint**
Both standalone and bus-enabled modes use `EnvironmentChangeEvent` as the business entrypoint. 

**Key Difference**
- Standalone: `EnvironmentChange
- Bus-enabled: Event is first broadcast as `RefreshRemoteApplictionEvent`, then transformed into `EnvironmentChangeEvent` on each instance
**Thread Pool Integration**
By listening to `EnvironmentChangeEvent`, dynamic thread pool parameters can be refreshed consistently across both modes without business code changes. 


