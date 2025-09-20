## Overview 
In a cloud-native environment, managing application-level configurations dynamically is crucial, especially for parameters like thread pool size, feature toggles, and other runtime properties. Traditional approaches using Kubernetes ConfigMaps are practical for cluster-level configurations, but they have limitations when applied to dynamic application-level adjustments.

### Limitations of ConfigMaps for Application-Level Thread Pool 
- ConfigMaps are cluster-scoped: They are great for managing environment-level settings (e.g., database URLs, service endpoints) but not ideal for per-application dynamic updates. 
- Application reload required: When using ConfigMaps to change a Spring Boot property like a thread pool size, the application usually needs a restart to pick up the change unless additional refresh mechanisms are implemented. 
- Granularity: ConfigMaps cannot easily target specific beans or thread pools within a microservice without introducing custom logic.

**Conclusion**: For dynamic thread pool adjustment at runtime, ConfigMaps alone are insufficient. 

## Recommended Approach: GitOps + FluxCD + Consul 
To achieve true cloud-native dynamic configuration, we propose the following stack: 

### GitOps 
- All configuration resides in a Git repository, version-controlled and auditable.
- Changes are automatically detected and propagated using FluxCD.

### FluxCD
- Monitors the Git repository and applies changes to the cluster automatically.
- Ensures that the desired configuraiton state is always sync with Git.

### Consul KV Store 
- Serves as a dynamic configuration center for Spring Boot applications.
- Stores per-application configuration (e.g., thread pool size, feature flags)
- Supports change notificaitons mechanism so that applicaitons can react to updates in real-time. 


### Spring Boot Integration 
- Applications use `@RefreshScope` and Consul listeners to reload configuration dynamically.
- Thread pool benas can be updated without restarting the application, enbling real-time scaling and turning. 


### Flow Explanation 
- Update configuration in Git (e.g., threadPool.size=20).
- FluxCD detects the change and triggers the sync to Consul KV.
- CronJob or watch mechanism pushes the updated values to the Spring Boot application.
- Application refreshes the beans annotated with @RefreshScope to pick up the new configuration.

**Outcome**: Dynamic thread pool adjustments occur in real-time, fully integrated into the cloud-native environment.

## Key Takeaway 
Only when we integrate dynamically configurable thread pools with cloud-native environments--enabling real-time adjustments and monitoring--can it be considered a proper cloud thread pool. Using ConfigMap alone is insufficient for per application adjustments; a combination of GitOps, FluxCD, and Consul is required to achieve this goal. 
