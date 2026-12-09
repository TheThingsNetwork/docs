---
title: LoRaWAN®
image: /lorawan/lorawan-logo-color.svg
videos:
 - https://youtu.be/ZsVhYiX4_6o
description: "Learn about LoRaWAN: the secure messaging protocol used by The Things Network"
# The page header (layouts/partials/docs/page-header.html): lede and buttons.
lead: "**Welcome to The Things Fundamentals on LoRaWAN!** This series of chapters was created to prepare you for [**The Things Fundamentals certification**](https://www.thethingsnetwork.org/achievements/a/the-things-certified-fundamentals/). You'll learn all about LoRa® and LoRaWAN and suitable use cases, and afterwards you'll be ready to start developing your own LoRaWAN applications."
actions:
 - label: Start chapter 1
   ref: what-is-lorawan
   icon: arrow-right
 - label: Watch the 60-minute video
   href: "#everything-you-need-to-know-about-lorawan-in-60-minutes"
   style: outline
   icon_before: player-play
sections:
 - The Things Fundamentals
 - Additional Information
# The numbered course (sidebar numbers, the chapter grid and chapter-to-chapter prev/next).
chapters:
 - what-is-lorawan
 - architecture
 - regional-parameters
 - message-types
 - security
 - classes
 - end-device-activation
 - spreading-factors
 - adaptive-data-rate
 - limitations
# The "Additional Information" index, grouped by topic. Pages not listed here appear under "More".
topics:
 - title: Radio & spectrum
   icon: wave-sine
   pages: [frequencies-by-country, frequency-plans, duty-cycle, modulation-data-rate, fec-and-code-rate, lora-phy-format, regional-limitations-of-rf-use]
 - title: Antennas & signal
   icon: antenna
   pages: [antenna-connectors, antenna-types, db-dbm-dbi-dbd, eirp-and-erp, rssi-and-snr]
 - title: Hardware & addressing
   icon: cpu
   pages: [concentrators, transceivers, addressing, prefix-assignments]
 - title: Certification & research
   icon: certificate
   pages: [preparing-certification, the-things-certified-security, academic, glossary]
---

## Everything you need to know about LoRaWAN in 60 minutes

The chapters are designed to be paired with the following video by Johan Stokking, which covers the Fundamentals of LoRaWAN in 60 minutes:

{{< youtube id="ZsVhYiX4_6o" title="LoRaWAN Fundamentals in 60 minutes" >}}

## Chapters

{{< chapters >}}

{{< feature title="The Things Certifications" image="certifications.png" alt="The Things Certification" href="https://www.thethingsnetwork.org/achievements/" button="Visit The Things Certification" >}}
The Things Network developed a certification program, allowing you to officially certify your skills and knowledge around LoRaWAN. Once completed the The Things Fundamentals course, you are ready to take up The Things Fundamentals Certification.

Before the exam, read [Preparing for The Things Certified Fundamentals]({{< ref "lorawan/preparing-certification" >}}): what the exam covers, how it is scored, and practice questions with their answers explained.
{{< /feature >}}

## Additional Information

Reference articles grouped by topic.

{{< topics section="Additional Information" >}}
