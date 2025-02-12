# Common

## Metrics

Common tags used by all statistics meters:
* `Name` - Full name of subscription or publication
* `Type` - Subscription or Publication


### Epam.Kafka.PubSub.Status

Instruments:

* `epam_kafka_pubsub_status_pipeline`- Pipeline status **GAUGE** (https://github.com/epam/epam-kafka/blob/main/src/Epam.Kafka.PubSub/Common/Pipeline/PipelineStatus.cs).
* `epam_kafka_pubsub_status_batch` - Batch status **GAUGE** (https://github.com/epam/epam-kafka/blob/main/src/Epam.Kafka.PubSub/Common/Pipeline/BatchStatus.cs).
* `epam_kafka_pubsub_status_age_batch` - **GAUGE** Time since last batch status update (seconds).
* `epam_kafka_pubsub_status_result` - Last batch result **GAUGE**.

### Epam.Kafka.PubSub.Health

Instruments:

* `epam_kafka_pubsub_health`- Health check status **GAUGE** (Unhealthy = 0, Degraded = 1, Healthy = 2).

### Epam.Kafka.PubSub.Timing

Instruments:

* `epam_kafka_pubsub_timing_batch`- Batch status timing **HISTOGRAM**. Additional tag `Status` from string enum representation  (https://github.com/epam/epam-kafka/blob/main/src/Epam.Kafka.PubSub/Common/Pipeline/BatchStatus.cs).