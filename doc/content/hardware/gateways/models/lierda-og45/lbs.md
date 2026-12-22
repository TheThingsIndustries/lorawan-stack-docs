---
title: "Connect Lierda OG45 with LoRa Basics™ Station"
description: ""
---

This section contains instructions for connecting the Lierda OG45 Outdoor LoRaWAN® Gateway to {{% tts %}} using [{{% lbs %}}]({{< ref "/hardware/gateways/concepts/lora-basics-station" >}}).

<!--more-->

{{< note "You only need to configure either LNS or CUPS. Configuring CUPS automatically retrieves LNS credentials and configures LNS on the gateway, so there is no need to configure both." />}}

## Open the Basics Station Configuration

1. In the left menu, choose **Packet Forwarder** and select the **General** tab.
2. Under **Multi-Destination**, click the **+** button to create a new server destination.

{{< figure src="../disable-apply.png" alt="Add new server destination under Multi-Destination on Lierda OG45" >}}

3. In the configuration dialog, check **Enable** and choose **Basics Station** as the **Type**.

{{< figure src="../basic-station.png" alt="Lierda OG45 LoRa Basics Station configuration dialog" >}}

## Connecting via LNS

Follow the [Connecting LNS]({{< ref "/hardware/gateways/concepts/lora-basics-station/lns" >}}) guide to create a gateway LNS API key, download the root CA certificate from the [Root Certificates Reference]({{< ref "/concepts/advanced/root-certificates" >}}), and create your `lns.key` file containing `Authorization: Bearer <your-lns-api-key>`.

In the **Connecting to an LNS** section:

1. Enter `wss://<server-address>:8887` in **URI**, replacing `<server-address>` with the address of your {{% tts %}} deployment. See [Server Addresses]({{< ref "/concepts/server-addresses" >}}) for details.
2. Use **Browse** and **Import** next to **CA File(\*.trust)** to upload the root CA certificate.
3. Leave **Client Certificate File(\*.crt)** empty when using standard API key token authentication.
4. Use **Browse** and **Import** next to **Client Key File(\*.key)** to upload your `lns.key` file.
5. Click **Save** in the dialog, then click **Save & Apply** at the bottom of the page.

## Connecting via CUPS

Follow the [Connecting CUPS]({{< ref "/hardware/gateways/concepts/lora-basics-station/cups" >}}) guide to create separate CUPS and LNS API keys, store the LNS API key in {{% tts %}}, download the root CA certificate, and create your `cups.key` file containing `Authorization: Bearer <your-cups-api-key>`.

In the **Connecting to an CUPS** section:

1. Enter `https://<server-address>:443` in **URI**, replacing `<server-address>` with the address of your {{% tts %}} deployment. See [Server Addresses]({{< ref "/concepts/server-addresses" >}}) for details.
2. Use **Browse** and **Import** next to **CA File(\*.trust)** to upload the root CA certificate.
3. Leave **Client Certificate File(\*.crt)** empty when using standard API key token authentication.
4. Use **Browse** and **Import** next to **Client Key File(\*.key)** to upload your `cups.key` file.
5. Click **Save** in the dialog, then click **Save & Apply** at the bottom of the page.

If your configuration is successful, your gateway will connect to {{% tts %}} within a few seconds. You can verify the connection status and incoming traffic under the gateway **Live data** tab in the {{% tts %}} Console.
