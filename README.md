# Meeting 14 · Scheduling and autoscaling

The [scaling workflow](.github/workflows/scaling.yml) creates a disposable kind cluster with one control plane and two workers. It uses the course template's two Flask services, a runtime Secret and Metrics Server.

[Verified workflow run](https://github.com/dansak19/tasks-app-m14-Danylo-Sakovskyi/actions/runs/49902013329) · [All workshop results](https://github.com/dansak19/task-app-Danylo-Sakovskyi/blob/main/DEMO.md)

## Results

| Experiment | Observation | Restored configuration |
| --- | --- | --- |
| CPU scheduling | A Pod requesting and limited to 100 CPUs stayed Pending. Both workers reported insufficient CPU. The control plane had an untolerated taint. | The API returned to a 50m CPU request and a 200m limit. |
| Manual scaling | Six ready normalizer Pods ran across two workers, three per worker in this run. | The deployment returned to three replicas. |
| Automatic scaling | The API scaled from three to five replicas under load. CPU utilization reached 200% of its request. | The API returned to three replicas after the load stopped. |

## Configuration

- [API Deployment](kubernetes/tasks-api-deployment.yaml) and [normalizer Deployment](kubernetes/title-normalizer-deployment.yaml) define CPU and memory requests and limits.
- The [HorizontalPodAutoscaler](kubernetes/tasks-api-hpa.yaml) targets 50% average CPU utilization with a 30-second scale-down stabilization window.
- The [kind configuration](kubernetes/kind-config.yaml) defines the three nodes. The workflow removes its own cluster on exit.

The starting manifests and setup instructions come from the [course template](https://github.com/kubino148/tasks-app-reference). The [original setup guide](https://github.com/dansak19/tasks-app-m14-Danylo-Sakovskyi/blob/main/README.md) is available on main.
