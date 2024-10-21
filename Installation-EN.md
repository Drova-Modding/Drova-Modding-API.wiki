# Setup für MelonLoader-Modding mit Visual Studio 2022

In diesem Abschnitt erfährst du, wie du deine Entwicklungsumgebung für das Modding mit **MelonLoader** einrichtest, indem du **Visual Studio 2022** verwendest. Es werden alle Schritte beschrieben, die erforderlich sind, um ein Modding-Projekt zu starten.

## Voraussetzungen

### 1. Installiere Visual Studio 2022

Visual Studio 2022 ist eine moderne und weit verbreitete IDE, die dir alle Tools bietet, um .NET-Projekte zu entwickeln und MelonLoader-Mods zu erstellen.

- **Schritt 1**: Lade Visual Studio 2022 von der offiziellen Website herunter: [Download Visual Studio 2022](https://visualstudio.microsoft.com/downloads/)
- **Schritt 2**: Wähle bei der Installation die folgenden Workloads aus:
  - **.NET Desktop Development**
  - **Game Development with Unity** (optional, aber hilfreich bei Unity-Spielen)

> **Hinweis**: Achte darauf, die aktuellste Version zu installieren, um sicherzustellen, dass alle neuen Funktionen und Bugfixes enthalten sind.

### 2. Installiere MelonLoader

MelonLoader ist ein modding-Framework, das für viele Unity-basierte Spiele verwendet wird. Es dient als Basis, um Mods zu laden und auszuführen.

- **Schritt 1**: Besuche die [MelonLoader-Website](https://melonwiki.xyz/#/?id=melonloader) und lade die neueste Version von MelonLoader herunter.
- **Schritt 2**: Entpacke die MelonLoader-Dateien in das Installationsverzeichnis von Drova (z. B. `X:\SteamLibrary\steamapps\common\Drova - Forsaken Kin\`).
- **Schritt 3**: Führe die MelonLoader-Installer `.exe` aus und folge den Anweisungen.

> **Hinweis**: Stelle sicher, dass du die richtige Version von MelonLoader für dein Spiel verwendest, um Kompatibilitätsprobleme zu vermeiden.

## Projekt einrichten

### 1. Erstelle ein neues Projekt in Visual Studio

- Öffne Visual Studio 2022 und erstelle ein neues **Class Library (Klassenbibliothek)**-Projekt. (OHNE .NET Framework dahinter)
- Wähle als Zielplattform **.NET Framework 6.x.x** oder höher aus, um mit MelonLoader kompatibel zu sein.

### 2. Füge Referenzen hinzu
- Gehe nun in deinen Projekt Ordner, des gerade erstellten Projektes und öffne deine ModName.csprojekt füge dann folgendes hinzu und passe die Pfade an:
<details>
<summary>Klicke hier, um den Code anzuzeigen</summary>

```csharp
// Hier ist dein großer Codeblock
using System;

public class Example
{
    public static void Main()
    {
        Console.WriteLine("Hello, world!");
    }
}
</details> ```

> **Tipp**: Du kannst diese .dll-Dateien normalerweise im Spielverzeichnis unter `DeinSpiel_Data/Managed/` finden.

### 3. Mod schreiben und kompilieren

- Implementiere deine Mod-Logik, indem du von `MelonMod` erbst und die Hauptmethoden wie `OnInitializeMelon()` und `OnUpdate()` überschreibst.
- Kompiliere dein Projekt und platziere die resultierende `.dll` in den `Mods`-Ordner des Spiels (erstellt von MelonLoader).

---

## Zusammenfassung

Das Einrichten von Visual Studio 2022 und MelonLoader ermöglicht es dir, Mods für Unity-basierte Spiele zu erstellen. Nachdem du die IDE und MelonLoader installiert hast, kannst du direkt loslegen und dein Modding-Projekt entwickeln.

Für weitere Details und Tutorials zur Mod-Entwicklung mit MelonLoader, siehe die [offizielle Dokumentation](https://melonwiki.xyz/).

