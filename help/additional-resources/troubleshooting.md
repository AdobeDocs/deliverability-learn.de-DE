---
title: Behebung von Problemen bei der Zustellbarkeit
description: Erfahren Sie, wie Sie Zustellbarkeitsprobleme identifizieren und beheben können.
topics: Deliverability
doc-type: article
activity: understand
team: ACS
exl-id: 4cc85124-e7e4-4cd5-99a9-23d2d8cf08fe
TQID: https://experienceleague.adobe.com/EDzTRrQeFbp-5GFRMxRDqwoMx37ykI2auNz6ZH9EmF8
product_v2:
  - id: b27e5950-9033-45ac-9f86-eb22e567f615
    internal-label: Marketo Engage
  - id: d0a3eab4-7b10-4d96-a71e-6c0f8e7b7c87
    internal-label: CX Enterprise
  - id: dfc56824-e8b9-499e-85d4-21aedb507314
    internal-label: Campaign
feature_v2:
  - id: c5f60233-d5ea-4453-a799-0ad258b4d399
    internal-label: Database
  - id: f71e690b-4480-4b67-9ef5-88f42f9cdfdb
    internal-label: Resources
role_v2:
  - id: b69b2659-1057-424e-8fc5-ed9e016dc554
    internal-label: User
  - id: f8a45b24-4be7-4f1b-909b-60d06b483a20
    internal-label: Leader
level_v2:
  - id: e8ccd51f-da0d-4e3b-939b-e30d5ebb1ea5
    internal-label: Beginner
topic_v2:
  - id: c1579802-ddd4-4214-8a91-97b2066abe11
    internal-label: Troubleshooting
source-git-commit: 75df8537199680e5f1fc4b98cefdb05220fee7bf
workflow-type: tm+mt
source-wordcount: 688
ht-degree: 87%

---

# Behebung von Problemen bei der Zustellbarkeit {#troubleshooting}

Nachstehend finden Sie einige Best Practices, die Ihnen helfen können, Probleme mit der Zustellbarkeit zu erkennen und zu beheben.

## Ermitteln eines Zustellbarkeitsproblems {#identify-deliverability-issue}

Um ein mögliches Problem zu identifizieren, können die auf [&#x200B; Seite aufgelisteten Elemente &#x200B;](/help/ongoing-monitoring.md) Aufmerksamkeit erregen.

<!--
Mailing or campaign metrics: unsubscribe, abuse complaint and/or bounce rates are higher than usual.
Subscriber activity: opens, clicks and/or transactions are lower than usual.
Seed accounts show filtered or non-delivered mailings.
-->

## Hypothese potenzieller Ursachen {#potential-causes}

Stellen Sie sich folgende Fragen, um die möglichen Ursachen für Ihr Zustellbarkeitsproblem zu ermitteln:

* Wurde die Listensegmentierung in letzter Zeit geändert?
* Sind neue Datenquellen dazugekommen?
* Habe ich versehentlich eine Datei, die in Quarantäne war, versendet?
* Hängt das Problem eventuell mit meinen Nachrichteninhalten zusammen?
* Sende ich oft genug, um Warming-IPs zu erhalten?
* Segmentiere ich meine Mailings nach Aktivität/Interaktion oder sende ich ganze Dateien?
* Was ist das &quot;sichere&quot; Segment in meiner Datei in Bezug auf Aktualität?
* Verfüge ich über Reaktivierungs- und Wiederbestätigungsstrategien für Segmente, die nicht als sicher definiert sind?

## Beheben des Problems {#address-issue}

### Beschwerden

[Beschwerden](/help/metrics/complaints.md) werden von Abonnentinnen und Abonnenten definiert, die E-Mails als Spam melden, indem sie auf die entsprechende Schaltfläche in ihrem Posteingang klicken.

Wenn Ihr Versandproblem durch Beschwerden verursacht wurde:
* Sie müssen ermitteln, warum sich Empfänger beschweren.
* Sie können auch überlegen, den Link zum Abmelden an den Anfang Ihrer E-Mail zu verschieben. So werden Abonnenten dazu ermutigt, sich abzumelden, anstatt sich über die Spam-Schaltfläche zu beschweren.

Absender können aus ihren [Feedback Loop](/help/transition-process/infrastructure.md#feedback-loops) -Beschwerden eine Vielzahl von Daten sammeln:
* Diese Daten sollten erfasst und mit Blick auf Opt-in-Quelle, Länge des Abonnements der Adresse oder auch bestimmte Verhaltensdemografien nach Mustern durchsucht werden.
* Beschwerden weisen vielfach auf eine riskante Datenquelle oder ein riskantes Segment in der Datei hin. &quot;Riskant&quot; wird definiert als die höchste Beschwerdewahrscheinlichkeit, da Beschwerden den Ruf schädigen und so Posteingangsraten beeinträchtigen können.

Beschwerden stammen zum Teil auch von Abonnenten, die einfach keine E-Mails mehr erhalten möchten:
* Das kann an einer zu großen Anzahl von Nachrichten, der Wahrnehmung einer Nachricht durch Ihre Abonnenten oder daran liegen, dass sie die Nachricht nicht erwartet haben bzw. sich nicht mehr an die Anmeldung erinnern können.
* Außerdem sollten Sie eine Prüfung durchführen, um sicherzustellen, dass alle Sammlungspunkte klar und bei Ihren Akquisepunkten keine Kontrollkästchen aktiviert sind.
* Sie sollten auch eine Begrüßungs-E-Mail senden, wenn Abonnenten sich anmelden, um eine Einführung zu bieten und zu erklären, wie oft sie E-Mails von Ihnen erwarten können.

### Datengültigkeit

**Hardbounces** treten auf, wenn Sie bei einem ISP an eine **nicht zustellbare Adresse** senden. Eine Adresse kann aus zahlreichen Gründen unzustellbar sein, z. B.:
* Falsch geschriebene Adresse. Das kann mit einem echtzeitbasierten Datenvalidierungsdienst oder durch Vorschreiben eines Opt-in mit Bestätigung behoben werden, bevor Marketing-E-Mails an diese Adresse gesendet werden.
* Fehlerhafte Liste oder Datenquelle. Wenn die Adresse aus einer neuen Quelle stammt, überprüfen Sie, wie sie erfasst wurde, und stellen Sie sicher, dass die entsprechende Berechtigung erteilt wurde.
* Senden an eine Adresse, die einmal aktiv war, aber nach einer gewissen Phase der Inaktivität geschlossen oder beendet wurde.

### Interaktion

Neben Beschwerden und Datenvalidität konzentrieren sich ISPs bei Versandentscheidungen mehr denn je auf **positive Interaktion**. Sie versuchen herauszufinden, ob Abonnenten Ihre E-Mails öffnen oder aber löschen, ohne sie gelesen zu haben. Da diese Daten nicht an Absender weitergegeben werden, müssen wir die uns zur Verfügung stehenden Informationen verwenden und Öffnungen/Klicks/Transaktionen als Interaktion übersetzen.

Im Rahmen der laufenden Reputationssicherung ist es wichtig, zu verstehen, wie engagiert Abonnenten auf Ihrer Liste sind, und eine **Aktualitäts-Risikohierarchie** für die Abonnenten in jeder Datei zu erstellen. Neuigkeit wird als letztes Öffnungs-, Klick-, Transaktions- oder Anmeldedatum definiert. Dieser Zeitrahmen kann sich je nach Vertikale unterscheiden. Gehen Sie dazu folgendermaßen vor:

1. Bestimmen Sie für jede Vertikale aktive (&quot;sichere&quot;) Segmente. Das sind typischerweise Abonnenten, die in den letzten drei bis sechs Monaten aktiv waren.
1. Verringern Sie die Häufigkeit bei Inaktiven.
1. Erstellen Sie eine Serie zur [Rückgewinnung](/help/additional-resources/re-engagement.md) für Inaktive mit mittlerem Risiko. In der Regel sind dies Benutzer, die sechs bis neun Monate keine Interaktion gezeigt haben.
1. Entwickeln Sie eine Kampagne zur Wiederbestätigung für Inaktive mit höherem Risiko. Dies sind typischerweise Abonnenten, die seit neun bis zwölf Monaten nicht mehr mit einer E-Mail interagiert haben.
1. Legen Sie abschließend eine Ausschlussregel fest und entfernen Sie alle Abonnenten, die Ihre E-Mails seit &quot;x&quot; Monaten nicht mehr geöffnet haben. Normalerweise empfehlen wir zwölf Monate oder mehr, je nach Umsatz und Kaufzyklus können Sie jedoch einen anderen Wert wählen.
