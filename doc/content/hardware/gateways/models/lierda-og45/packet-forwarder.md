---
title: "Connect Lierda OG45 with UDP Packet Forwarder"
description: ""
---

This section contains instructions for connecting the Lierda OG45 Outdoor LoRaWAN® Gateway to {{% tts %}} using the [{{% udp-pf %}}]({{< ref "/hardware/gateways/concepts/udp" >}}).

<!--more-->

## Configure the UDP Packet Forwarder

1. In the left menu, choose **Packet Forwarder** and select the **General** tab.
2. Under **Multi-Destination**, click the **+** button to create a new server destination.

{{< figure src="../disable-apply.png" alt="Add new server destination under Multi-Destination on Lierda OG45" >}}

3. In the configuration dialog, check **Enable** and choose **Semtech** as the **Type**.
4. For **Server Address**, select **custom** and enter the address of the {{% tts %}} deployment you are using, such as `eu1.cloud.thethings.network`. See the [Server Addresses]({{< ref "/concepts/server-addresses" >}}) section for help.
5. Enter `1700` for both **Port Up** and **Port Down**, which are the default ports in {{% tts %}}.
6. Click **Save** to add the destination.

{{< figure src="../semtech.png" alt="Lierda OG45 Semtech UDP Packet Forwarder configuration dialog" >}}

7. Click **Save & Apply** at the bottom of the page to apply the configuration.

{{< figure src="../semtech-saved.png" alt="Lierda OG45 Multi-Destination list with Semtech server configured" >}}

8. Select the **Radios** tab and verify that the gateway frequency plan matches the frequency plan configured for the gateway in {{% tts %}}.

If your configuration is successful, your gateway will connect to {{% tts %}} within a few seconds. You can verify the connection status and incoming traffic under the gateway **Live data** tab in the {{% tts %}} Console.
