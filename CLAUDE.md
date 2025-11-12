# Python Claude Code Projekt

## Projektübersicht

Dieses Projekt demonstriert die Verwendung von Claude mit Python. Es enthält Beispiele und erste Schritte zur Integration der Anthropic API.

## Abhängigkeiten

Das Projekt verwendet:

- **anthropic**: Offizielle Python-Bibliothek für die Anthropic Claude API
- **python-dotenv**: Verwaltung von Umgebungsvariablen aus `.env`-Dateien

## Struktur

- `01-erste-schritte.ipynb`: Jupyter Notebook mit ersten Beispielen
- `main.py`: Hauptskript für Python-Anwendungen
- `pyproject.toml`: Projekt-Konfiguration und Abhängigkeiten (uv)
- `uv.lock`: Lock-Datei für reproduzierbare Builds

## Einrichtung

1. Installiere die Abhängigkeiten:
   ```bash
   uv sync
   ```

2. Erstelle eine `.env`-Datei mit deinem API-Schlüssel:
   ```
   ANTHROPIC_API_KEY=your_api_key_here
   ```

3. Starte das Jupyter Notebook oder führe `main.py` aus

## Verwendung

Das Projekt nutzt die Anthropic Python-Bibliothek zur Kommunikation mit Claude. Weitere Beispiele findest du im Notebook `01-erste-schritte.ipynb`.

## Entwicklung

Das Projekt verwendet `uv` als Paketmanager für schnelle und zuverlässige Dependency-Verwaltung.

Branch: `develop`
