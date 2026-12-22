---
title: "Connect Lierda IG41 with UDP Packet Forwarder"
description: ""
---

This section contains instructions for connecting the Lierda IG41 Indoor LoRaWAN® Gateway to {{% tts %}} using the [{{% udp-pf %}}]({{< ref "/hardware/gateways/concepts/udp" >}}).

<!--more-->

## Configure the UDP Packet Forwarder

1. In the left menu, choose **Packet Forward** and select the **General** tab.
2. Under **Destination**, check **Enable**.
3. Choose **Semtech** as the **Type**.
4. In **Server Address**, enter the address of the {{% tts %}} deployment you are using, such as `eu1.cloud.thethings.network`. See the [Server Addresses]({{< ref "/concepts/server-addresses" >}}) section for help.
5. Enter `1700` for both **Port Up** and **Port Down**, which are the default ports in {{% tts %}}.
6. Click **Save & Apply** to apply the configuration.

{{< figure src="../semtech.png" alt="Lierda IG41 Semtech UDP Packet Forwarder configuration" >}}

7. Select the **Radios** tab and verify that the gateway frequency plan matches the frequency plan configured for the gateway in {{% tts %}}.

If your configuration is successful, your gateway will connect to {{% tts %}} within a few seconds. You can verify the connection status and incoming traffic under the gateway **Live data** tab in the {{% tts %}} Console.
