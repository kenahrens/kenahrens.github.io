---
title: "Running the family calendar on Kubernetes"
description: "I wanted a family calendar for Mother’s Day. I ended up with two Raspberry Pis, Home Assistant on Kubernetes and an SSD that wouldn’t boot."
pubDatetime: 2026-12-28T09:00:00Z
tags: ["raspberry-pi", "kubernetes", "home-assistant", "homelab"]
ogImage: "https://kahrens.com/post-images/family-calendar-on-kubernetes/raspberry-pi-5-nvme.webp"
---

I wanted something for Mother's Day so my wife could see the shared family calendar. We have a big family, some grown kids who live outside of our home, a graduating senior navigating sports and college applications, and younger kids who need an adult to drive them to every.single.activity.

I looked at Skylight. It's a really cool product, but I like the idea of self-hosting. I had also been experimenting with my homelab.

I started with Home Assistant to track the smart devices around the house like TVs, a refrigerator (yay, it tells you when the door was opened), the doorbell and Wi-Fi-enabled garage door openers. I had a dream of one day tracking when the garage door was left open too long.

I use Kubernetes and Argo CD at work so I figured why not run it at home too? The workhorse was a Raspberry Pi 5 running k3s.

I tried Home Assistant, MagicMirror, Glance, Grafana, maybe others lol. I wanted a bit of a command center to see what's going on at a glance (thus the idea of the Glance dashboard), but I also wanted something that handled the calendar really well.

I got the calendar sync working and actually settled on the [Calendar card in Home Assistant](https://www.home-assistant.io/dashboards/calendar/). I got an inexpensive monitor and used a Raspberry Pi 3 I bought back in 2017. It ran DietPi and all it did was open a browser window.

I didn't wall mount it because I was interested in my wife's feedback and she wanted a touch display. I had gotten a regular display because the touch displays are pretty expensive. I'd call it more of a calendar prototype than a finished product. Story of my life.

The Pi 5 setup cost me $219.96. The monitor and keyboard added another $122.15.

| Hardware | Price |
| --- | ---: |
| Raspberry Pi 5 with 16 GB of RAM | $139.99 |
| Raspberry Pi 256 GB SSD kit | $54.99 |
| Raspberry Pi 45 W USB-C power supply | $14.99 |
| Raspberry Pi 5 case | $9.99 |
| Amazon Basics 27-inch monitor | $97.19 |
| Logitech K400 Plus keyboard with touchpad | $24.96 |
| **New hardware** | **$342.11** |
| CanaKit Raspberry Pi 3 Complete Starter Kit, 32 GB edition (2017) | $74.99 |
| **Total including the Pi 3 kit** | **$417.10** |

Later I wanted to see about running AI agents on the Raspberry Pi and tried a few variations, but it was too underpowered to run the LLMs locally so I abandoned that as well.

![The Pi 3 kiosk and my workstation connect to the Pi 5. It runs Home Assistant, Grafana and VictoriaMetrics, and hosted the AI experiments. Argo CD deploys from GitHub. Sealed Secrets decrypts credentials in the cluster. Home Assistant uses persistent storage with backups configured for Google Drive.](/post-images/family-calendar-on-kubernetes/architecture.svg)

I had the Grafana dashboard open on my developer workstation. I noticed one day that it didn't load and I knew something was up. The Pi is on a UPS and we hadn't lost power, but I tried to power cycle it and dragged a monitor over there and realized it wouldn't boot from the SSD.

![The Raspberry Pi 5 with 16 GB of RAM next to the PCIe ribbon cable and M.2 HAT+ with the 256 GB NVMe SSD installed.](/post-images/family-calendar-on-kubernetes/raspberry-pi-5-nvme.webp)

I'd had the SSD for just under a year. I think even with Kubernetes slimmed down to k3s, Grafana, VictoriaMetrics and Home Assistant running around the clock were probably hammering that poor SSD and roasted it.

Home Assistant was set up with 10 GiB of persistent storage on the Pi and backups to Google Drive.

I used [Sealed Secrets](https://github.com/bitnami-labs/sealed-secrets) so I could put the encrypted credentials in Git. I don't think I backed up the private keys to decrypt them.

I liked the idea that I could rebuild everything from Git. Now I guess I get to find out lol.
