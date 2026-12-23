---
title: "Best Practices"
description: ""
weight: 8
aliases:
  [
    /getting-started/aws/ecs/best-practices,
    /the-things-stack/host/aws/ecs/best-practices,
  ]
---

This page describes best practices of a {{% tts %}} deployment on AWS ECS.

## Stack Naming

Templates are numbered in suggested order of deployment. This doesn't mean that numbering won't change in the future. Our suggested naming scheme is `$PREFIX-$NAME`, where `$PREFIX` is some prefix specific to your deployment.

## Staging

Performing maintenance operations requires in-depth knowledge of AWS and {{% tts %}}. It is likely that certain action might have unexpected results. For this reason, we strongly advise to maintain a staging environment, and test all updates on staging before deploying to production.

## High Availability

Most components of {{% tts %}} offer some form of high availability - multiple ECS tasks, master/replica database nodes, etc. It is vital to make use of these functionalities in case of a random failure.

## Back-ups

{{% tts %}} uses five types of storage:

1. AWS RDS Aurora database

2. AWS ElastiCache database

3. TimescaleDB

4. AWS EFS drive for monitoring

5. S3 buckets

AWS RDS Aurora and AWS ElastiCache databases keep important data. By default they have automatic backups. It is advised to periodically check that the backups are still performed correctly, and they restore successfully.

TimescaleDB keeps storage integration data. Currently there is no backup, because this data is not considered important.

AWS EFS drive for monitoring keeps historic monitoring data. This data isn't considered important.

You might want to consider turning on versioning on the S3 buckets. Currently this can't be done from our templates, but you can do it in bucket settings. Data in these buckets is not vital for functioning of {{% tts %}}, but loss might result in incovenience.

## SSH access

EC2 machines included in templates can be accessed via SSH. Our suggested access models:

1. The EC2 machines can be configured to work with AWS Session Manager. Using AWS Session Manager allows administrators to access the machines without using SSH keys, and manage rights via AWS IAM.
2. The templates offer a firewall setting restricting SSH access to a given subnet. This can be used to only allow access from internal network, or from an SSH gateway.

## Updating software

It is advised to periodically perform `sudo yum update` on the machines to update software other than {{% tts %}}.

## Alerting

{{% tts %}} supports integration with services like Opsgenie for sending alerts about basic diagnostics, like CPU/Memory usage or high number of warnings. It is crucial to make use of this alerting system.

## Multi-tenancy

When purchasing an Enterprise license, consider setting up a multi-tenant environment from the beginning if you plan to add tenants later. Switching from a single-tenant to a multi-tenant environment requires a database migration.

## RDS Auto minor version upgrade

Enabling the `Auto minor version upgrade` option on AWS RDS results in automatic upgrades of RDS instances to the latest minor version, subject to AWS marking them as auto-upgradeable. These upgrades may entail minor downtime. **For precise control over downtime, it's advisable to opt for manual upgrades and disable this option.**

## Minimum TLS Version

By default, all TLS endpoints of the deployment accept TLS 1.2 and TLS 1.3. To require TLS 1.3, the minimum TLS version has to be set in each place where TLS is terminated or initiated. The connections inside the VPC, between the Network Load Balancer, the proxy and {{% tts %}}, are not affected by these parameters.

| Connection | Template | Parameter |
| --- | --- | --- |
| Console, API and application traffic to the Network Load Balancer (ports `443`, `8883`, `8884` and `8886`) | `3-2-load-balancer-rules` | `ApplicationSSLPolicy`, or `SSLPolicy` if that is empty |
| Gateway traffic to the Network Load Balancer (ports `8881`, `8882`, `8887` and `8890`) | `3-2-load-balancer-rules` | `SSLPolicy` |
| Gateway traffic that uses mutual TLS (ports `8889` and `8987`) | `5-7-ecs-proxy` | `GatewayProxyMinimumTLSVersion` |
| Proxy to the Identity Server of another region | `5-3b-ecs-external-is-proxy` | `MinimumTLSVersion` |
| Connections that {{% tts %}} opens, such as webhooks and integrations | `4-2a-configuration` | `MinimumClientTLSVersion` |

{{< warning >}} Many gateways only support TLS 1.2. If `SSLPolicy` is set to a TLS 1.3 only policy or `GatewayProxyMinimumTLSVersion` is set to `1.3`, gateways that do not support TLS 1.3 can no longer connect. Verify that the firmware of all gateways supports TLS 1.3 before changing these parameters. Use `ApplicationSSLPolicy` to require TLS 1.3 for the Console and API without affecting gateways. {{</ warning >}}

{{< warning >}} In multi-region deployments, the regions without an Identity Server connect to port `8884` of the Identity Server region through the Identity Server proxy. Proxies of template versions before the `MinimumTLSVersion` parameter was added only support TLS 1.2 for this connection. Selecting a TLS 1.3 only policy for port `8884` in the Identity Server region before all other regions are upgraded cuts the connection between the regions. {{</ warning >}}

To require TLS 1.3 in a multi-region deployment, follow this order:

1. Upgrade `5-3b-ecs-external-is-proxy` in all regions that use the Identity Server of another region, and verify that these regions still work.
2. Optionally, set `MinimumTLSVersion` to `1.3` in `5-3b-ecs-external-is-proxy` of these regions.
3. Select a TLS 1.3 only policy for `ApplicationSSLPolicy`, or for `SSLPolicy` if that is empty, in `3-2-load-balancer-rules` of the Identity Server region.
