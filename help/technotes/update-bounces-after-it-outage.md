---
title: Aktualisierung der Bounce-Qualifizierung nach Ausfall von Italia Online
description: Erfahren Sie, wie Sie die Bounce-Qualifizierung nach einem Ausfall von Italia Online aktualisieren können
feature: Deliverability
exl-id: a11e88cf-bf37-42cc-9c09-1d58360459b7
hide: true
role: Admin
level: Beginner
TQID: 'https://experienceleague.adobe.com/hPHB9s3PH7E9L3omZMTWZA2ZB0d1JS5vEfawQOjnBLw'
product_v2:
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
feature_v2:
  - id: a075b2c1-7748-4328-b7f6-343aa314616a
    internal-label: Campaigns
  - id: b3b8a63f-51fc-40f6-a7d2-a31c5d49fb45
    internal-label: Configuration
  - id: f71e690b-4480-4b67-9ef5-88f42f9cdfdb
    internal-label: Resources
  - id: 63876777-85c3-57e1-a2da-81f02956c63c
    internal-label: Deliverability
role_v2:
  - id: c66ffd68-0f65-42bb-aa23-b4020f12e0bd
    internal-label: Admin
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
source-git-commit: e42624dbef2c89b15908bc1cf2f590b6ca347447
workflow-type: tm+mt
source-wordcount: '467'
ht-degree: 47%
---
# Aktualisierung falscher Hardbounces nach einem Ausfall von Italia Online {#update-bounce-italia}

## Kontext{#outage-context}

Seit dem 22. Januar (Ortszeit) gibt es bei Italia Online einen Ausfall, der zu mehreren Verzögerungen und zurückgewiesenen E-Mails geführt hat. Der Service wurde am 26. Januar mit begrenzter Kapazität wieder aufgenommen.

Betroffene Domains sind: **libero.it**, **virgilio.it**, **inwind.it**, **iol.it** und **blu.it**.

Dieses Problem trat vom 22.1.2023 bis zum 26.1.2023 auf, aber die meisten falschen Quarantänemaßnahmen erfolgten am 26. Januar.

Weitere Informationen finden Sie in der offiziellen Mitteilung [hier](https://tecnologia.libero.it/avviato-il-ritorno-online-di-libero-mail-e-virgilio-mail-66832){_blank}.


## Wirkung{#outage-impact}

Wie in den meisten Fällen, in denen ein Internet Service Provider (ISP) ausfällt, wurden einige über Campaign oder Journey Optimizer gesendete E-Mails fälschlicherweise als Bounces markiert. Dies hatte nicht nur Auswirkungen auf Adobe, sondern auf alle, die während des Ausfalls versuchten, E-Mails an Italia Online zu senden.

Die Symptome waren:

* **Softbounces** mit der Nachricht `452 requested action aborted: try again later` - diese wurden automatisch wiederholt, und es sind keine Aktionen erforderlich.

* **Hardbounces** mit der Nachricht `550 <email address> recipient rejected` wurden von dem ISP am 26. Januar zwischen 8:00 und 14:00 Uhr Ortszeit zurückgeschickt, um zu verhindern, dass seine Server weiter überlastet werden. Wie vom Italia Online-Postmaster bestätigt, handelt es sich hierbei nicht um echte Hardbounces. Daher empfehlen wir, die Quarantäne für alle E-Mail-Adressen aufzuheben, die am 26. Januar 2023 aufgrund dieser Nachricht ausgeschlossen wurden.

## Aktualisierungsprozess{#outage-update}

### Adobe Campaign{#ac-update}

Gemäß der Standardlogik für die Behandlung von Bounces hat Adobe Campaign diese Empfänger automatisch der Quarantäneliste mit dem **[!UICONTROL Status]** **[!UICONTROL Quarantäne]** hinzugefügt. Um dies zu korrigieren, müssen Sie Ihre Quarantänetabelle in Campaign aktualisieren, indem Sie diese Empfänger finden und entfernen oder ihren **[!UICONTROL Status]** auf **[!UICONTROL Gültig]** ändern, damit der nächtliche Bereinigungs-Workflow sie entfernt.

Um die Empfängerinnen und Empfänger zu finden, die von diesem Problem betroffen waren, oder für den Fall, dass dies bei einem anderen ISP erneut auftritt, lesen Sie bitte die folgenden Anweisungen:

* Informationen zu Campaign Classic v7 und Campaign v8 finden Sie [dieser Seite](https://experienceleague.adobe.com/docs/campaign-classic/using/sending-messages/monitoring-deliveries/understanding-quarantine-management.html?lang=en#unquarantine-bulk){_blank}.
* Informationen zu Campaign Standard finden Sie [dieser Seite](https://experienceleague.adobe.com/docs/campaign-standard/using/testing-and-sending/monitoring-messages/understanding-quarantine-management.html?lang=de#unquarantine-bulk){_blank}.

### Adobe Journey Optimizer{#ajo-update}

Gemäß der Standardlogik zur Handhabung von Bounces hat Adobe Journey Optimizer diese E-Mail-Adressen automatisch zur Unterdrückungsliste hinzugefügt, wobei die Einstellung **[!UICONTROL Grund]** auf &quot;**[!UICONTROL Empfänger“]**. Um dies zu korrigieren, müssen Sie die Unterdrückungsliste aktualisieren, indem Sie diese E-Mail-Adressen suchen und entfernen.

Nach der Identifizierung können diese Adressen manuell mithilfe der Schaltfläche **[!UICONTROL Löschen“ aus der]** entfernt werden. Diese Adressen können dann in zukünftige E-Mail-Kampagnen aufgenommen werden.

Weiterführende Informationen finden Sie in [diesem Abschnitt](https://experienceleague.adobe.com/docs/journey-optimizer/using/configuration/monitor-reputation/manage-suppression-list.html?lang=de#remove-from-suppression-list){_blank}.

