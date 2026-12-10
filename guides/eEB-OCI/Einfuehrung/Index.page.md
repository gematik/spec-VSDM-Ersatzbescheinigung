---
parent:
---
# Implementierungsleitfaden elektronische Ersatzbescheinigung (eEB/GKV) und Online Check-In (OCI/PKV)

Der bisherige Implementierungleitfaden für die elektronische Ersatzbescheinigung (eEB/GKV) wird ab sofort durch die Technische Anlage zur elektronischen Ersatzbescheinigung (eEB) ersetzt.

Hier finden Sie die technische Anlage und FHIR-Profile für die elektronische Ersatzbescheinigung nach §291 Absatz 9 SGB V. 

* eEB Version 2.0.0: [Technische Anlage eEB](https://www.gkv-datenaustausch.de/leistungserbringer/elektronische_ersatzbescheinigung/elektronische_ersatzbescheinigung.jsp)
* FHIR-Profile: [Simplifier - VSDM-Ersatzbescheinigung](https://simplifier.net/VSDM-Ersatzbescheinigung/~introduction)
* Testbeispiele zur eEB Version 2.0.0: [eEB-github-Repository](https://github.com/gematik/spec-VSDM-Ersatzbescheinigung/tree/master/Resources/test)

Diese Technische Anlage zur elektronischen Ersatzbescheinigung (eEB) regelt organisatorische und technische Sachverhalte zur Durchführung der Übermittlung von Anfragen und von Bescheinigungen über die Berechtigung zur Inanspruchnahme von Leistungen im Rahmen der vertragsärztlichen Versorgung nach § 291 Abs. 9 Satz 2 bis 8 SGB V zwischen Leistungserbringern und den Trägern der gesetzlichen Krankenversicherung. Das Dokument beschreibt Use Cases und Schnittstellen an verwendeten Komponenten und Diensten der Telematikinfrastruktur. Die eEB kommt in Fällen zum Einsatz, in denen keine elektronische Gesundheitskarte (eGK) als Versicherungsnachweis und Träger digitaler Patientenstammdaten (z. B. Name, KVNR) vorgelegt werden kann.

Der Versand der eEB für gesetzlich Versicherte dient einer sicheren digitalen Übermittlung der Versichertenstammdaten von einer Krankenkasse an eine Praxis oder ein Krankenhaus via KIM. Dadurch kann eine Behandlung ermöglicht werden, wenn z.B. aufgrund von Verlust oder Beschädigung der eGK keine Daten via eGK übermittelt werden können. Die eEB ist somit ein Anspruchsnachweis zur Inanspruchnahme von Leistungen. Sie kann sowohl aus dem Praxisverwaltungssystem durch Mitarbeitende der Praxis als auch vom Versicherten via Kassen-App bei der Krankenkasse angefragt werden.

Regelungen über den Online-Check-In (PKV) sind hiervon nicht umfasst.

Die Technische Anlage wird durch den GKV-Spitzenverband gepflegt und in Ihrer aktuellen Fassung im Internet unter www.gkv-datenaustausch.de veröffentlicht.

Die eEB orientiert sich beim genutzten Datensatz am etablierten VSDM- und VSDM 2-Standard der GKV.