---
title: "Lierda OG45 Outdoor LoRaWAN Gateway"
vendor: "Lierda"
description: "The Lierda OG45 is an IP67 outdoor LoRaWAN® gateway built on a Semtech SX1302 8-channel full-duplex concentrator, supporting Ethernet, Wi-Fi, and 4G backhaul."
ip_rating: "IP67"
backhaul: [Ethernet, Wi-Fi, Cellular]
image: [og45.png]
---

{{< figure src="og45.png" alt="Lierda OG45 Outdoor LoRaWAN Gateway" class="plain float" width="45%" >}}

The **Lierda OG45** is an IP67 outdoor LoRaWAN® gateway built on a Semtech SX1302 8-channel full-duplex concentrator, supporting Ethernet, Wi-Fi, and 4G cellular backhaul. It is designed for large outdoor deployments of over 2000 nodes and includes a built-in network server. This page explains how to connect the Lierda OG45 Outdoor LoRaWAN Gateway to {{% tts %}}.

<!--more-->

The Lierda OG45 supports two ways of connecting to {{% tts %}}: using the {{% udp-pf %}} or {{% lbs %}}.

## Requirements

1. User account on {{% tts %}} with rights to create gateways.
2. Lierda OG45 Outdoor LoRaWAN Gateway connected to the Internet via Ethernet, Wi-Fi, or Cellular backhaul.
3. CA certificate and credentials for {{% lbs %}} (if using {{% lbs %}}).

## Registration

Create a gateway on {{% tts %}} by following the [Adding Gateways]({{< ref "/hardware/gateways/concepts/adding-gateways" >}}) instructions.

The **Gateway EUI** can be found on the gateway configuration web page under **Packet Forwarder**, the **General** tab, and the **General Setting** section. See the [Configuration via Browser]({{< ref "#configuration-via-browser" >}}) section below for instructions on accessing the web interface.

{{< figure src="eui.png" alt="Lierda OG45 Gateway EUI under Packet Forwarder" >}}

## Configuration via Browser

Access the gateway configuration web page using one of the following methods:

1. Connect your computer to the gateway Wi-Fi hotspot `Gateway_XXXXXX` (where `XXXXXX` is the last 6 characters of the MAC address) using the default Wi-Fi password `iotpassword`, and open `https://192.168.1.1` in a web browser.
2. Connect the gateway via Ethernet to the same router as your computer, look up the IP address assigned to the gateway by DHCP using its MAC address, and open `https://<gateway-ip>` in a web browser.

On the login screen, enter the default username `admin` and default password `password`, then click **Login**. It is recommended to change the default password after the first login.

{{< figure src="login.png" alt="Lierda OG45 web interface login page" >}}

### Disable Default Server

Before connecting the gateway to {{% tts %}}, disable the built-in network server.

In the left menu, choose **Packet Forwarder** and select the **General** tab. Under **Multi-Destination**, click the edit icon next to the `localhost` (**Embedded NS**) entry, uncheck **Enable**, and click **Save**.

{{< figure src="disable.png" alt="Disable default Embedded NS server on Lierda OG45" >}}

Click **Save & Apply** at the bottom of the page to apply the change.

{{< figure src="disable-apply.png" alt="Save and apply disabled Embedded NS server on Lierda OG45" >}}

## Connect to {{% tts %}}

After completing the basic configuration, follow the instructions to [Connect Lierda OG45 with {{% lbs %}}]({{< relref "lbs" >}}) or [Connect Lierda OG45 with {{% udp-pf %}}]({{< relref "packet-forwarder" >}}).
