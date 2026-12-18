# Telegraf vSphere Metrics & Dashboards for KKP

The chart contains the following components:
- [influxdata/telegraf](https://github.com/influxdata/helm-charts/tree/master/charts/telegraf) helm chart (MIT license), vendored in `charts/telegraf`
- a Secret that configures Telegraf's [`inputs.vsphere`](https://github.com/influxdata/telegraf/tree/master/plugins/inputs/vsphere) plugin and the `prometheus_client` output (templates/secret.yaml)
- Grafana dashboards (templates/cm.grafana-dashboard-definitions.yaml), translated from [pryorda/vmware_exporter - dashboards](https://github.com/pryorda/vmware_exporter/tree/main/dashboards) (BSD-3-Clause license) to the Telegraf metric names

It is an alternative to the [vmware-exporter](../vmware-exporter) component, which is based on an unmaintained exporter. Both can run in parallel.
Telegraf >= 1.41.0 is required (VM properties for templates and powered-off VMs).

## Metrics

Telegraf exposes the metrics on port 9273 (`/metrics`). The pod carries the `prometheus.io/scrape` annotations, which the default KKP seed Prometheus scrapes.
Names are `vsphere_<resource>_<group>_<name>_<aggregation>`, e.g. `vsphere_vm_cpu_usage_average`, `vsphere_host_mem_usage_average`, `vsphere_datastore_disk_used_latest`.

The Prometheus output drops string and bool fields, so the chart converts a few vSphere properties into numbers (`templates/secret.yaml`, `vmPropertyInclude` / `hostPropertyInclude` in `values.yaml`):

| Metric | Values |
|---|---|
| `vsphere_vm_runtime_powerState_code` | poweredOff 0, poweredOn 1, suspended 2, other -1 |
| `vsphere_vm_summary_config_template` | 0 / 1 |
| `vsphere_host_runtime_inMaintenanceMode` | 0 / 1 |
| `vsphere_host_runtime_connectionState_code` | connected 0, disconnected 1, notResponding 2, other -1 |
| `vsphere_host_summary_overallStatus_code` | green 0, yellow 1, red 2, gray 3, other -1 |

After a vMotion a VM has two series for up to 180 s (`expiration_interval`), which differ in the `esxhostname` label.

Telegraf runs with `--watch-config poll`: changes of the Secret are loaded without restarting the pod. An invalid configuration makes the container exit (crash loop); alert `VSphereMetricsMissing` covers that.

Suggested alert rules: [capacity-monitoring/prometheus-rules/telegraf-vsphere.yaml](../capacity-monitoring/prometheus-rules/telegraf-vsphere.yaml).

## Configure KKP
Based on the documentation [Customization of the Master / Seed MLA Stack - Grafana Dashboards](https://docs.kubermatic.com/kubermatic/main/tutorials-howtos/monitoring-logging-alerting/master-seed/customization/#grafana-dashboards), KKP needs the dashboards in the `monitoring` namespace. This is already the default of the chart:
```yaml
telegraf-vsphere:
  grafana:
    configmap:
      namespace: monitoring
      name: vsphere-telegraf-dashboard
```
Configure the access to the vCenter (a read-only user is sufficient):
```yaml
# helm values.yaml of the component
telegraf-vsphere:
  vsphere:
    host: "xxx-TODO-VSPHERE-HOST-xxx"
    user: "xxx-TODO-VIEW-ONLY-USER-xxx"
    password: "xxx-TODO-PW-xxx"
    # insecureSkipVerify defaults to true
```
Further options (metric lists, concurrency, discovery interval) are documented in `values.yaml`. For more than ~1500 VMs raise `collectConcurrency` (VMs / 1500, rounded up, at most 8).

Then add the dashboards to the `grafana:` config of the KKP values.yaml:
```yaml
# KKP values.yaml
grafana:
  provisioning:
    dashboards:
      extra:
        - folder: "VMware vSphere (Telegraf)"
          name: "vsphere-telegraf-dashboard"
          options:
            path: /grafana-dashboard-definitions/vsphere-telegraf-dashboard
          org_id: 1
          type: file
  volumes:
    - name: vsphere-telegraf-dashboard
      mountPath: /grafana-dashboard-definitions/vsphere-telegraf-dashboard
      configMap: vsphere-telegraf-dashboard
```
Grafana does not reload changed ConfigMaps automatically: restart it after a dashboard change (`kubectl rollout restart deployment/grafana -n monitoring`).

## Rollout
```bash
helm --namespace monitoring upgrade --install --create-namespace --wait --values /path/to/your/helm-values.yaml telegraf-vsphere /path/to/community-components/components/telegraf-vsphere
helm --namespace monitoring upgrade --install --wait --values /path/to/your/helm-values.yaml grafana charts/monitoring/grafana/
```
Or with the deploy script: `components/component-deploy.sh /path/to/your/helm-values.yaml components telegraf-vsphere`.

## Updating the vendored Telegraf chart
```bash
helm pull influxdata/telegraf --untar --version <version> --destination charts/
```
Adjust `version` and `dependencies` in `Chart.yaml`, `appVersion` and `telegraf.image.tag` in `values.yaml`.
