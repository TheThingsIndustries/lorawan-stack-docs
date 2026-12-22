---
title: "Lierda IG41 Indoor LoRaWAN Gateway"
vendor: "Lierda"
description: "The Lierda IG41 is a compact indoor LoRaWAN® gateway built around a Semtech SX1302 8-channel concentrator with Ethernet and 4G backhaul."
ip_rating: "IP30"
backhaul: [Ethernet, Cellular]
image: [ig41.png]
---

{{< figure src="ig41.png" alt="Lierda IG41 Indoor LoRaWAN Gateway" class="plain float" >}}

The **Lierda IG41** is a compact indoor LoRaWAN® gateway built around a Semtech SX1302 8-channel concentrator. It offers Ethernet and 4G cellular backhaul together with a built-in network server, making it suitable for small indoor coverage and blind-spot fill-in. This page explains how to connect the Lierda IG41 Indoor LoRaWAN Gateway to {{% tts %}}.

<!--more-->

The Lierda IG41 supports two ways of connecting to {{% tts %}}: using the {{% udp-pf %}} or {{% lbs %}}.

## Requirements

1. User account on {{% tts %}} with rights to create gateways.
2. Lierda IG41 Indoor LoRaWAN Gateway connected to the Internet via Ethernet or Cellular backhaul.
3. CA certificate and credentials for {{% lbs %}} (if using {{% lbs %}}).

## Registration

Create a gateway on {{% tts %}} by following the [Adding Gateways]({{< ref "/hardware/gateways/concepts/adding-gateways" >}}) instructions.

The **EUI** of the gateway can be found on the gateway configuration web page under **Packet Forward** and the **General** tab. See the [Configuration via Browser]({{< ref "#configuration-via-browser" >}}) section below for instructions on accessing the web interface.

{{< figure src="eui.png" alt="Lierda IG41 Gateway EUI under Packet Forward" >}}

## Configuration via Browser

Access the gateway configuration web page using one of the following methods:

1. Connect your computer to the gateway's Wi-Fi hotspot `Gateway_XXXXXX`, where `XXXXXX` is the last six characters of the MAC address printed on the device label. No Wi-Fi password is required. Open `https://192.168.1.1` in a web browser.
2. Connect the gateway via Ethernet to the same router as your computer, look up the IP address assigned to the gateway by DHCP, and open `https://<gateway-ip>` in a web browser.

On the login screen, enter the default username `admin` and default password `password`, then click **Login**. It is recommended to change the default password after the first login.

{{< figure src="login.png" alt="Lierda IG41 web interface login page" >}}

### Disable Default Server

Before connecting the gateway to {{% tts %}}, disable the built-in network server.

In the left menu, choose **Packet Forward** and select the **General** tab. Under **Destination**, uncheck **Enable** to disable **Embedded NS**, then click **Save & Apply**.

{{< figure src="disable.png" alt="Disable default Embedded NS server on Lierda IG41" >}}

## Connect to {{% tts %}}

After completing the basic configuration, follow the instructions to [Connect Lierda IG41 with {{% lbs %}}]({{< relref "lbs" >}}) or [Connect Lierda IG41 with {{% udp-pf %}}]({{< relref "packet-forwarder" >}}).
