# agentgateway

Giant Swarm packaging of the upstream agentgateway controller (kgateway-based control plane + data-plane proxy), shipping its agentgateway.dev CRDs as app-owned CRDs for the Giant Swarm Agent Platform.

**Homepage:** <https://github.com/giantswarm/agentgateway>

## Source Code

* <https://github.com/giantswarm/agentgateway>
* <https://github.com/agentgateway/agentgateway>

## Values

| Key | Type | Default | Description |
|-----|------|---------|-------------|
| imagePullSecrets | list | `[]` | Set a list of image pull secrets for Kubernetes to use when pulling container images from your own private registry instead of the default agentgateway registry. |
| commonLabels | object | `{}` | Additional labels to add to all resources created by the Helm chart. |
| nameOverride | string | `""` | Add a name to the default Helm base release, which is 'agentgateway'. If you set 'nameOverride: "foo", the name of the resources that the Helm release creates become 'agentgateway-foo', such as the deployment, service, and service account for the agentgateway control plane in the agentgateway-system namespace. |
| fullnameOverride | string | `""` | Override the full name of resources created by the Helm chart, which is 'agentgateway'. If you set 'fullnameOverride: "foo", the full name of the resources that the Helm release creates become 'foo', such as the deployment, service, and service account for the agentgateway control plane in the agentgateway-system namespace. |
| serviceAccount | object | `{"annotations":{},"create":true,"name":""}` | Configure the service account for the deployment. |
| serviceAccount.create | bool | `true` | Specify whether a service account should be created. |
| serviceAccount.annotations | object | `{}` | Add annotations to the service account. |
| serviceAccount.name | string | `""` | Set the name of the service account to use. If not set and create is true, a name is generated using the fullname template. |
| rbac | object | `{"create":true,"gatewayNamespaces":[]}` | Configure the RBAC permissions created for the controller. |
| rbac.create | bool | `true` | Create the RBAC resources for the controller. |
| rbac.gatewayNamespaces | list | `[]` | Restrict namespaced write permissions to these namespaces. The namespaces must already exist. An empty list preserves the default cluster-wide write access. Cluster-wide read permissions and writes to cluster-scoped resources are unaffected. Restricting this list means only Gateways in these namespaces can be used. |
| deploymentAnnotations | object | `{}` | Add annotations to the agentgateway deployment. |
| podAnnotations | object | `{"application.giantswarm.io/team":"bumblebee","prometheus.io/scrape":"true"}` | Add annotations to the agentgateway pods. |
| podLabels | object | `{}` | Add labels to the agentgateway pods. Useful for `NetworkPolicy` selectors (e.g. opt-in egress labels on Cilium-based clusters). |
| podSecurityContext | object | `{"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | Set the pod-level security context. For example, 'fsGroup: 2000' sets the filesystem group to 2000. |
| securityContext | object | `{"allowPrivilegeEscalation":false,"capabilities":{"drop":["ALL"]},"readOnlyRootFilesystem":true,"runAsNonRoot":true,"seccompProfile":{"type":"RuntimeDefault"}}` | Set the container-level security context, such as 'runAsNonRoot: true'. |
| resources | object | `{"limits":{"cpu":"500m","memory":"512Mi"},"requests":{"cpu":"50m","memory":"128Mi"}}` | Configure resource requests and limits for the container, such as 'limits.cpu: 100m' or 'requests.memory: 128Mi'. |
| nodeSelector | object | `{}` | Set node selector labels for pod scheduling, such as 'kubernetes.io/arch: amd64'. |
| tolerations | list | `[]` | Set tolerations for pod scheduling, such as 'key: "nvidia.com/gpu"'. |
| affinity | object | `{}` | Set affinity rules for pod scheduling, such as 'nodeAffinity:'. |
| topologySpreadConstraints | list | `[]` | Configure how controller pods are spread across topology domains, such as nodes or zones. |
| dnsConfig | object | `{}` | Set the pod DNS configuration, such as 'options: [{name: ndots, value: "3"}]'. Merged with the DNS settings the kubelet derives from the pod's dnsPolicy. |
| controller | object | see the keys below | Configure the agentgateway control plane deployment. |
| controller.replicaCount | int | `1` | Set the number of controller pod replicas. |
| controller.revisionHistoryLimit | string | `nil` | Set the number of old ReplicaSets the controller deployment retains for rollback. Leave unset to use the Kubernetes default of 10. '0' is honored and keeps no history. |
| controller.priorityClassName | string | `""` | Set the priority class name for the controller pod. |
| controller.logLevel | string | `"info"` | Set the log level for the controller. |
| controller.image | object | see the keys below | Configure the controller container image. |
| controller.image.registry | string | `"gsoci.azurecr.io"` | Set the image registry for the controller. |
| controller.image.repository | string | `"giantswarm/agentgateway-upstream/controller"` | Set the image repository for the controller: the Giant Swarm line of agentgateway (github.com/giantswarm/agentgateway-upstream) publishes under its own nested path; the flattened giantswarm/agentgateway-controller holds copies of upstream's own builds. |
| controller.image.pullPolicy | string | `""` | Set the image pull policy for the controller. |
| controller.image.tag | string | the newest release of the line, kept current by Renovate | Set the image tag for the controller. A release of the Giant Swarm line of agentgateway: the line's own semver, decoupled from the vendored chart's version (which upstream pin a release carries is documented in the line's FORK.md). Empty would fall back to .Chart.AppVersion, upstream's own build. renovate: datasource=docker depName=giantswarm/agentgateway-upstream/controller registryUrl=https://gsoci.azurecr.io |
| controller.service | object | `{"allocateLoadBalancerNodePorts":null,"annotations":{},"clusterIP":"","clusterIPs":[],"enabled":true,"externalIPs":[],"externalName":"","externalTrafficPolicy":"","extraLabels":{},"healthCheckNodePort":null,"internalTrafficPolicy":"","ipFamilies":[],"ipFamilyPolicy":"","loadBalancerClass":"","loadBalancerIP":"","loadBalancerSourceRanges":[],"ports":{"agwGrpc":9978,"health":9093,"metrics":9092},"publishNotReadyAddresses":false,"sessionAffinity":"","sessionAffinityConfig":{},"trafficDistribution":"","type":"ClusterIP"}` | Configure the controller service. |
| controller.service.enabled | bool | `true` | Create the controller Service. |
| controller.service.type | string | `"ClusterIP"` | Service type. |
| controller.service.ports | object | `{"agwGrpc":9978,"health":9093,"metrics":9092}` | Service ports. |
| controller.service.annotations | object | `{}` | Service annotations. |
| controller.service.extraLabels | object | `{}` | Extra labels for the Service. |
| controller.service.clusterIP | string | `""` | Cluster IP address. |
| controller.service.clusterIPs | list | `[]` | Cluster IPs for dual-stack. |
| controller.service.externalIPs | list | `[]` | External IP addresses. |
| controller.service.externalName | string | `""` | External name for ExternalName services. |
| controller.service.loadBalancerIP | string | `""` | Load balancer IP address. |
| controller.service.loadBalancerSourceRanges | list | `[]` | Allowed source ranges for load balancer. |
| controller.service.loadBalancerClass | string | `""` | Load balancer class. |
| controller.service.externalTrafficPolicy | string | `""` | External traffic policy. |
| controller.service.internalTrafficPolicy | string | `""` | Internal traffic policy. |
| controller.service.healthCheckNodePort | string | `nil` | Health check node port. |
| controller.service.sessionAffinity | string | `""` | Session affinity. |
| controller.service.sessionAffinityConfig | object | `{}` | Session affinity configuration. |
| controller.service.ipFamilies | list | `[]` | IP families. |
| controller.service.ipFamilyPolicy | string | `""` | IP family policy. |
| controller.service.publishNotReadyAddresses | bool | `false` | Publish not ready addresses. |
| controller.service.allocateLoadBalancerNodePorts | string | `nil` | Allocate load balancer node ports. |
| controller.service.trafficDistribution | string | `""` | Traffic distribution. |
| controller.extraEnv | object | `{}` | Add extra environment variables to the controller container. Supports either a direct scalar value: extraEnv:   LOG_FORMAT: json Or Kubernetes valueFrom sources: extraEnv:   API_TOKEN:     valueFrom:       secretKeyRef:         name: agentgateway-secrets         key: apiToken |
| controller.extraContainers | list | `[]` | Add extra sidecar containers to the controller pod. |
| controller.extraInitContainers | list | `[]` | Add extra init containers to the controller pod. |
| controller.extraVolumeMounts | list | `[]` | Add extra volume mounts to the controller container. |
| controller.extraVolumes | list | `[]` | Add extra volumes to the controller pod. |
| controller.xds | object | `{"mode":"tls"}` | Configure xDS transport mode for the gRPC servers. |
| controller.xds.mode | string | `"tls"` | One of: plaintext, tls, either. |
| controller.strategy | object | `{}` | Change the rollout strategy from the Kubernetes default of a RollingUpdate with 25% maxUnavailable, 25% maxSurge. E.g., to recreate pods, minimizing resources for the rollout but causing downtime: strategy:   type: Recreate E.g., to roll out as a RollingUpdate but with non-default parameters: strategy:   type: RollingUpdate   rollingUpdate:     maxSurge: 100% |
| controller.podDisruptionBudget | object | `{}` | Set pod disruption budget for the controller. Note that this does not    affect the data plane. E.g.:  podDisruptionBudget:   minAvailable: 100% |
| controller.horizontalPodAutoscaler | object | `{}` | Set horizontal pod autoscaler for the controller. Note that this does not    affect the data plane. The scaleTargetRef is automatically configured to    target the controller deployment. E.g.:  horizontalPodAutoscaler:   minReplicas: 1   maxReplicas: 5   metrics:     - type: Resource       resource:         name: cpu         target:           type: Utilization           averageUtilization: 80 |
| controller.verticalPodAutoscaler | object | `{}` | Set vertical pod autoscaler for the controller. Note that this does not    affect the data plane. The targetRef is automatically configured to    target the controller deployment. E.g.:  verticalPodAutoscaler:   updatePolicy:     updateMode: Auto   resourcePolicy:     containerPolicies:       - containerName: "*"         minAllowed:           cpu: 100m           memory: 128Mi |
| proxy | object | see the keys below | Configure the agentgateway data plane deployment. |
| proxy.image.registry | string | `"gsoci.azurecr.io"` | Set the default image registry. Set to override the global value. |
| proxy.image.repository | string | `"giantswarm/agentgateway-upstream/agentgateway"` | Set the default image repository: the data-plane proxy of the Giant Swarm line of agentgateway, under the line's nested path. |
| proxy.image.tag | string | the newest release of the line, kept current by Renovate | Set the default image tag: the same release of the Giant Swarm line of agentgateway as the controller. renovate: datasource=docker depName=giantswarm/agentgateway-upstream/agentgateway registryUrl=https://gsoci.azurecr.io |
| image | object | `{"pullPolicy":"IfNotPresent","registry":"gsoci.azurecr.io","tag":""}` | Configure the default container image for the components that Helm deploys. You can override these settings for each particular component in that component's section, such as 'controller.image' for the agentgateway control plane. If you use your own private registry, make sure to include the imagePullSecrets. |
| image.registry | string | `"gsoci.azurecr.io"` | Set the default image registry. |
| image.tag | string | `""` | Set the default image tag. |
| image.pullPolicy | string | `"IfNotPresent"` | Set the default image pull policy. |
| inferenceExtension | object | `{"enabled":false}` | Configure the integration with the Gateway API Inference Extension project, which lets you use agentgateway to route to AI inference workloads like LLMs that run locally in your Kubernetes cluster. Documentation for Inference Extension can be found here: https://agentgateway.dev/docs/kubernetes/latest/documentation/inference/ |
| inferenceExtension.enabled | bool | `false` | Enable Inference Extension support in the agentgateway controller. |
| agentgatewayModels | object | `{"enabled":true}` | Configure the AgentgatewayModel API. |
| agentgatewayModels.enabled | bool | `true` | Enable AgentgatewayModel support in the agentgateway controller. |
| xBackend | object | `{"enabled":false}` | Configure the experimental Gateway API XBackend resource. |
| xBackend.enabled | bool | `false` | Enable XBackend support in the agentgateway controller. |
| discoveryNamespaceSelectors | list | `[]` | List of namespace selectors (OR'ed): each entry can use 'matchLabels' or 'matchExpressions' (AND'ed within each entry if used together). Agentgateway includes the selected namespaces in config discovery. For more information, see the docs https://agentgateway.dev/docs/kubernetes/latest/documentation/install/advanced/#namespace-discovery. |
| gatewayClassParametersRefs | object | `{}` | Map of GatewayClass names to GatewayParameters references that will be set on    the default GatewayClasses managed by kgateway. Each entry must define both the    name and namespace of the GatewayParameters resource.    The default GatewayClasses managed by kgateway are:    - agentgateway    Example:    gatewayClassParametersRefs:      agentgateway:        name: shared-gwp        namespace: kgateway-system |
| gatewayClassName | string | `""` | Name of the primary GatewayClass the controller creates and manages.    Leave empty to use the built-in default ("agentgateway"). Sets AGW_AGENTGATEWAY_CLASS_NAME. |
| controllerName | string | `""` | Value written to GatewayClass.spec.controllerName that this controller reconciles.    Leave empty to use the built-in default ("agentgateway.dev/agentgateway"). Sets AGW_CONTROLLER_NAME.    Change this together with gatewayClassName when running multiple agentgateway controllers. |
| istio | object | `{"autoEnabled":false,"caAddress":"","clusterId":"","enabled":true,"namespace":"","network":"","revision":""}` | Control-plane-wide Istio mesh defaults. |
| istio.enabled | bool | `true` | Grant the controller permission to discover Istio ServiceEntry and WorkloadEntry resources.    Set to false only when the Istio CRDs are not installed. This controls RBAC generation; it    does not disable Istio integration in the controller. |
| istio.autoEnabled | bool | `false` | Enable Istio integration by default on all built-in-class gateways.    When false (default), gateways opt in via AgentgatewayParameters spec.istio;    when true, individual gateways can opt out via spec.istio.enabled=false. |
| istio.namespace | string | `""` | Namespace where the Istio control plane the controller integrates with is installed.    Defaults to "istio-system". |
| istio.revision | string | `""` | Revision of the Istio control plane the controller integrates with.   If unset, the default revision is used. |
| istio.clusterId | string | `""` | Istio cluster ID (the istiod multiCluster clusterName) for mesh-integrated gateways. |
| istio.network | string | `""` | Istio network for mesh-integrated gateways. |
| istio.caAddress | string | `""` | Istio CA address override;    Defaults to "https://istiod.istio-system.svc:15012" |
| monitoring | object | `{"enabled":false,"grafanaDashboard":{"annotations":{},"enabled":true,"labels":{"grafana_dashboard":"1"}},"proxy":{"gatewayClassNames":["agentgateway"],"namespaceSelector":{},"podMonitor":{"enabled":true,"metricRelabelings":[],"podTargetLabels":["gateway.networking.k8s.io/gateway-name"],"relabelings":[],"scrapeClassicHistograms":true,"scrapeNativeHistograms":false}},"serviceMonitor":{"enabled":true,"extraLabels":{},"interval":"15s","metricRelabelings":[],"relabelings":[],"scrapeClassicHistograms":true,"scrapeNativeHistograms":false}}` | Configure Prometheus and Grafana monitoring resources. |
| monitoring.enabled | bool | `false` | Create monitoring resources (ServiceMonitors and Grafana dashboard ConfigMap). Requires the Prometheus Operator CRDs to be installed in the cluster. |
| monitoring.serviceMonitor.enabled | bool | `true` | Create the controller ServiceMonitor. |
| monitoring.serviceMonitor.interval | string | `"15s"` | Scrape interval for the controller ServiceMonitor and the proxy PodMonitor. |
| monitoring.serviceMonitor.extraLabels | object | `{}` | Additional labels to add to the controller ServiceMonitor and the proxy PodMonitor (e.g. release: prometheus).    The Giant Swarm observability platform routes a series to a Mimir tenant    by `observability.giantswarm.io/tenant`, which belongs here. |
| monitoring.serviceMonitor.scrapeNativeHistograms | bool | `false` | Scrape native histograms. Requires Prometheus 3.8 or later. |
| monitoring.serviceMonitor.scrapeClassicHistograms | bool | `true` | Scrape classic histograms. |
| monitoring.serviceMonitor.relabelings | list | `[]` | Relabeling rules applied to scrape targets. |
| monitoring.serviceMonitor.metricRelabelings | list | `[]` | Relabeling rules applied to scraped metrics. |
| monitoring.proxy.podMonitor.enabled | bool | `true` | Create a PodMonitor that scrapes provisioned proxy pods on the pod's    metrics port (15020) directly, without requiring a metrics port on the    provisioned Service. |
| monitoring.proxy.podMonitor.podTargetLabels | list | `["gateway.networking.k8s.io/gateway-name"]` | Pod labels copied onto the scraped proxy series. The bundled Grafana    dashboard discovers and filters gateways by the gateway name, which    reaches the series only through this list. |
| monitoring.proxy.podMonitor.scrapeNativeHistograms | bool | `false` | Scrape native histograms. Requires Prometheus 3.8 or later. |
| monitoring.proxy.podMonitor.scrapeClassicHistograms | bool | `true` | Scrape classic histograms. |
| monitoring.proxy.podMonitor.relabelings | list | `[]` | Relabeling rules applied to scrape targets. |
| monitoring.proxy.podMonitor.metricRelabelings | list | `[]` | Relabeling rules applied to scraped metrics. |
| monitoring.proxy.gatewayClassNames | list | `["agentgateway"]` | GatewayClass names whose proxy pods are selected by the proxy PodMonitor. |
| monitoring.proxy.namespaceSelector | object | `{}` | Namespace selector used by the proxy PodMonitor. Defaults to the release namespace only. |
| monitoring.grafanaDashboard.enabled | bool | `true` | Create the Grafana dashboard ConfigMap. |
| monitoring.grafanaDashboard.labels | object | `{"grafana_dashboard":"1"}` | Labels that the Grafana sidecar uses to discover dashboards. The Giant    Swarm observability platform discovers a dashboard ConfigMap by    `app.giantswarm.io/kind: dashboard`, which belongs here. |
| monitoring.grafanaDashboard.annotations | object | `{}` | Annotations on the dashboard ConfigMap. The Grafana organization and    folder the Giant Swarm observability platform loads the board into are    display names that contain a space, and no label value admits one, so    `observability.giantswarm.io/organization` and `.../folder` belong here. |
