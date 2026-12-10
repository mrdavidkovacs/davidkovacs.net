---
layout: post
title: "The Metrics Existed. The Monitoring Could Not Read Them."
date: 2026-12-10 09:00:00 +0100
categories: systems monitoring linux prometheus operations
excerpt: "A textfile collector could not reach metrics that existed on disk. The fix was not to open a protected directory, but to give the collector its own readable path."
---

My self-hosted services sit behind an edge layer: two servers that receive incoming requests and route them to the applications. To monitor that layer, I use Grafana Alloy to collect host metrics and send them to Prometheus. Some metrics come from a small script rather than a continuously running exporter. A systemd timer writes a Prometheus textfile, and Alloy's Unix exporter reads it from a configured directory.

The new metrics were meant to show, among other things, which server held the shared virtual IP address. After deployment, the script produced a file, but Prometheus did not receive the expected series. The monitoring that was supposed to tell me about the edge could not see its own input.

The cause was not the metric format or the scrape configuration. Alloy could not reach the file.

## Problem

Alloy logged a permission error when opening the textfile collector directory. The file lived underneath a directory reserved for protected edge configuration. That parent directory was owned by root and had mode `0700`. The metrics directory below it was `0755`, and the collector ran as the dedicated `alloy` user.

The resulting layout looked roughly like this:

```text
/var/lib/edge/                 root:root  0700
/var/lib/edge/metrics/         root:root  0755
/var/lib/edge/metrics/edge.prom root:root  readable
```

The second line looks permissive enough, but it does not help the collector reach it. On Linux, a process needs search permission on each directory in a path to resolve the next component. Without that permission on the parent, it cannot get to the child directory, regardless of the child's mode.[1]

That distinction matters for monitoring. A script running as root can create the file successfully while the unprivileged process that consumes it receives `permission denied`. A test running as root missed the same boundary. A successful write is not a successful collection.

## Possible approaches

One option would have been to make the protected parent directory traversable by the collector. That would solve the immediate path problem, but it would also change the access boundary around other edge configuration. The collector did not need access to those files.

Running Alloy as root would make the permission error disappear too. It would also give a monitoring agent more privilege than it needed, and make this particular test less representative of the intended deployment.

The smaller change was to keep the protected directory private and put the metrics in a separate directory that Alloy could traverse and read.

## Solution

I moved the textfiles to a dedicated directory alongside, not beneath, the protected one. The script, Alloy configuration and deployment all had to agree on the new location:

```text
/var/lib/edge/                 root:root  0700
/var/lib/edge-metrics/         root:root  0755
/var/lib/edge-metrics/edge.prom           readable by alloy
```

The relevant part of Alloy's configuration points the Unix exporter's textfile collector at that directory:

```hcl
prometheus.exporter.unix "host" {
  enable_collectors = ["systemd", "textfile"]

  textfile {
    directory = "/var/lib/edge-metrics"
  }
}
```

The textfile collector reads `*.prom` files from the configured directory.[2] This is an excerpt from the existing exporter configuration, not a complete Alloy pipeline: the exporter also needs to be scraped and forwarded to the intended Prometheus-compatible destination.

The writer still runs with the privileges it needs. Alloy remains unprivileged. The existing protected directory stays private. No change to a firewall, application account or the protected configuration is needed to make the metrics available.

## Verify the consumer, not just the producer

For this incident, the important check was whether the **actual collector identity** could read the generated file:

```bash
sudo -u alloy test -r /var/lib/edge-metrics/edge.prom
```

A successful exit means that account can read that file at the time of the check. It does not by itself prove that Alloy parsed the contents, sent them onward, or that an alert works. Inspecting the permissions along the complete path is useful when it fails:

```bash
namei -l /var/lib/edge-metrics/edge.prom
```

After deployment, the file was readable by the `alloy` user on both edge nodes. A Prometheus query also returned the expected `edge_vip_held` series for both nodes. That checks more than file existence: at the time of the query, at least that metric had travelled through the collection path.

The verification is still bounded. A returned series is not proof that every metric is fresh or that every alert fires and delivers a notification under failure. Those are separate checks.

The automated script test was also updated to reject paths below the protected directory. That guards this particular path mistake, but a path assertion is not a substitute for testing access as the service account. The permission boundary is a property of the deployed filesystem and process identity, not just a string in a test.

## What I would keep

A file's permissions are only one part of an access decision. The process must be able to traverse the whole path, and the check must run with the identity that will actually consume the file.

In this case, giving the collector its own directory fixed the data path without weakening the protected one. More importantly, checking the result in Prometheus made the intended outcome visible: the metric was not merely written; it was collected.

## References

1. [Linux path resolution and directory search permission](https://man7.org/linux/man-pages/man7/path_resolution.7.html).
2. [Grafana Alloy: `prometheus.exporter.unix` and the textfile collector](https://grafana.com/docs/alloy/latest/reference/components/prometheus/prometheus.exporter.unix/).